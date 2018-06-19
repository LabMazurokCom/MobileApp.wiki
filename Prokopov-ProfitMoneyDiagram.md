# 1. The task

In economics and finance, _arbitrage_ is the practice of taking advantage of a price difference between two or more markets: striking a combination of matching deals that capitalize upon the imbalance, the profit being the difference between the market prices.

The task is to create a mobile application that:
1. Applies for data to external API
2. Parses the answer
3. Displays optimal profit that we can get from arbitrage
4. Builds diagram of amount-profit points
5. Does this in cycle

The diagram should look like this:

![<Image>](https://raw.githubusercontent.com/LabMazurokCom/Blockchain/master/Arbitrage/Pictures/OnLine_Profit_Amount.png)

### About choosing _optimal_ point

Here _"amount"_ means amount of money we use to make the necessary deals.

 With the growth of amount, the percentage of income decreases as we conclude transactions at a higher ask price and lower bid-price. The volume of ask and bid orders changes with time, so it makes sense not to invest the maximum possible amount of money to obtain the maximum benefit at the current time, and choose some _"optimal"_ value. This approach will reduce the risk and at the same time decrease of profit will be insignificant. In addition, it saves funds for possible transactions at a more favorable price in future. To implement this approach, we choose a "stop-point" when the slope (or angle) of the slope of the curve is k = 10 times smaller than at the beginning.

# 2. How to use the application

Application starts getting data when it is started so user doesn't have to do anything. User can only change settings.
The application can work in two modes:
- Getting data about profit points and optimal point from logger (logger-mongo.azurewebsites.net)
- Getting data about bids and asks directly from markets and calculating profit points and optimal point on the user's device

The application contains 2 activities: main activity and settings activity.

Interface of main activity contains:
- text field with currency pair (1)
- text field that shows optimal profit (2)
- text field that shows optimal amount (3)
- diagram with profit-amount points (purple) and optimal point (red) (4)
- list of deals that should be made to get optimal profit (5)
- button with image of gear. When it is pressed, the settings activity is opened (6)
- an indicator that shows that data updating is in progress (7)
- a button to pause or resume data updating (8)

Interface of settings activity contains an arrow button to close settings screen and various settings:
- update rate in seconds (entered by user)
- currency pair to trade. (We buy and sell first currency to get more second currency)
- mode to use(getting data from logger or getting data directly from markets).

If chosen mode is getting data directly from markets, user also can choose how many top orders to take from each market and from which markets to take them.

![<Image>](https://raw.githubusercontent.com/EmilProkopov/ProfitMoneyDiagram/master/screenshots/explain.png)

Screenshots

![<Image>](https://raw.githubusercontent.com/EmilProkopov/ProfitMoneyDiagram/master/screenshots/screens.png)

# How it works

The code is splitted into five packages.

## ui package

It contains four classes to work with UI:

**MainActivity** - it's method `onCreate` is called when the application is opened. It checks settings and starts new AsyncTask (thread) that gets data from internet and displays it. Depending on settings it may be `SoloAsyncTask` or `LoggerAsyncTask`. When application is closed, method `onStop` is called and all AsyncTasks are cancelled and stop executing. Also it has method `onClick2` that is called when settings button is pressed. It opens the settings activity.

**SettingsActivity** - draws the settings screen with toolbar and SettingsFragment. Has method `onClick3` for button in the tpplbar which closes the settings activity.

**SettingsFragment** - contains various settings. All changes made in this fragment are saved automatically.

**DealListAdapter** - an adapter for the list of deals. It's constructor gets `DealListData` object, and then the adapter fills list with data from that object:
``` java
public static class DealViewHolder extends RecyclerView.ViewHolder {

        public TextView dealTextView;
        public DealViewHolder(View itemView) {
            super(itemView);
            dealTextView = itemView.findViewById(R.id.temp);
        }
}

public void onBindViewHolder(@NonNull DealViewHolder holder, int position) {

        DecimalFormat df = new DecimalFormat("0",
                DecimalFormatSymbols.getInstance(Locale.ENGLISH));

        df.setMaximumFractionDigits(9);
        String text = data.getTypes().get(position)+" "+df.format(data.getAmounts().get(position))
                +" at "+data.getNames().get(position)
                +"\nfor price of "+df.format(data.getPrices().get(position));

        holder.dealTextView.setText(text);
}
```

## network package

Contains classes for objects that are received from logger and markets in JSON format.

## api package

All requests to markets and logger are made using [Retrofit](http://square.github.io/retrofit/) - a type-safe HTTP client for Android and Java.

Package contains single interface MarketApi with methods for making requests to different markets and logger which is used by Retrofit.

Example:

``` java
@GET("/")
Call <LabResponse> getLoggerResponse(@Query("pair") String pair);
```
(`LabResponce` is an object parsed from JSON obtained from Logger)

## asynctasks package

Contains two classes that extend AsyncTask.

AsyncTask is designed to be a helper class around Thread and Handler. It enables proper and easy use of the UI thread. This class allows you to perform background operations and publish results on the UI thread without having to manipulate threads and/or handlers.

Two private methods of this class are overrided:
- doInBackground - used to perform operations in worker thread
- onProgressUpdate - used to update UI (show optimal profit, draw diagram, etc.)

**LoggerAsyncTask** - gets data from logger and displays it.

#### doInBackground

First, a Retrofit object is created

``` java
        Retrofit retrofit = new Retrofit.Builder()
                .baseUrl("https://logger-mongo.azurewebsites.net") //Base url part.
                .addConverterFactory(GsonConverterFactory.create())
                //Converter for converting JSON's to objects.
                .build();

        MarketApi api = retrofit.create(MarketApi.class);
        Call<LabResponse> responseCall = null;
        Response<LabResponse> res;
        LabResponse labResponse = null;
```

And then goes the main loop

``` java
        while (!isCancelled()) {
            //Check if settings were changed.
            updateUpdateRateSeconds();
            updateCurrencyPair();

            //Try to get data from Internet.
            try {
                labResponse = null; //Delete previous response.
                if (currencyPair.equals("BTC/USD")) {
                    responseCall = api.getLoggerResponse("btc_usd");
                } else if (currencyPair.equals("ETH/USD")) {
                    responseCall = api.getLoggerResponse("eth_usd");
                }
                res = responseCall.execute();
                labResponse = res.body().get(0);
            } catch (IOException e) {
                Log.e(LOGTAG, e.toString());
            }

            //Display data.
            publishProgress(labResponse);

            //Wait before next data updating.
            newDataReadyToPublish = false;

            progress = 0;
            publishProgress(labResponse); //drop the progress bar to zero.


            for (int i = 1; i <= updateRateSeconds + 1; ++i) {

                try {
                    TimeUnit.SECONDS.sleep(1);
                } catch (InterruptedException e) {
                    Log.e(LOGTAG, e.getMessage());
                }

                progress = Math.round(100*i/updateRateSeconds);

                publishProgress(labResponse);
            }
            newDataReadyToPublish = true;
        }
```

#### onProgressUpdate (LabResponse... params)

First the diagram is drawn using [MPAndroidChart library.](https://github.com/PhilJay/MPAndroidChart)

``` java
        LabResponse response = params[0];
        LineChart chart = (LineChart) activityReference.get().findViewById(R.id.diagram);

        //List of points of the chart.
        List chartEntries = new ArrayList<>();

        //Put all points in the list.
        for (int i = 0; i < response.getAmountPoints().size(); ++i) {
            chartEntries.add(new Entry(response.getAmountPoints().get(i).floatValue()
                    , response.getProfitPoints().get(i).floatValue()));
        }

        //Make a DataSet with ordinary points.
        LineDataSet ds = new LineDataSet(chartEntries, "Profit/Money Diagram");
        ds.setColor(R.color.colorPrimaryDark);
        ds.setCircleColors(activityReference.get()
                .getResources().getColor(R.color.diagramCircleOrdinary));

        //Make DataSet with optimal point.
        Float optimalAmount = response.getOptimalPoint().getAmount().floatValue();
        Float optimalProfit = response.getOptimalPoint().getProfit().floatValue();

        List optimalChartEntries = new ArrayList<>();
        optimalChartEntries.add(new Entry(optimalAmount,optimalProfit));
        LineDataSet ds2 = new LineDataSet(optimalChartEntries, "");
        ds2.setColor(R.color.colorPrimaryDark);
        ds2.setCircleColors(activityReference.get()
                .getResources().getColor(R.color.diagramCircleOptimal));

        LineDataSet[] lineDataSets = new LineDataSet[2];
        lineDataSets[0] = ds;
        lineDataSets[1] = ds2;
        LineData ld = new LineData(lineDataSets);

        chart.setData(ld);
        chart.getDescription().setText("Horizontal: amount; Vertical: profit");
        chart.getLegend().setEnabled(false);
        chart.invalidate();
```

Text fields are updated and list of deals is created again

``` java
        DealListData dldata = new DealListData(response.getOrders());
        RecyclerView list = activityReference.get().findViewById(R.id.iknowdaway);
        LinearLayoutManager llm = new LinearLayoutManager(activityReference.get());
        llm.setOrientation(LinearLayoutManager.VERTICAL);
        list.setLayoutManager(llm);
        list.setAdapter(new DealListAdapter(dldata));
```

**SoloAsyncTask** - gets data directly from markets and computes amount-profit points and list of deals on user's device.
`onProgressUpdate` is quite similar with LoggerAsyncTask, but doInBackground is much more complex:

First, order books from all markets are compiled into one and sorted (Bids sorted in descending order by price, asks - in ascending). Then we iterate through arrays of bids and asks and while it's possible to make an arbitrage deal we "make" it, store current profit and amount and add the deal to the list. When the optimal point is reached, we save information about it.

Body of the main loop:

``` java
            //Check if settings were changed.
            updateUpdateRateSeconds();
            updateCurrencyPair();

            //Get order books directly from markets.
            //Get at most <limit> top asks and bids from each market.
            int limit = Integer.parseInt(sp.getString("depth_limit", "50"));

            //Currency pair to trade.
            String currencyPair = sp.getString("currency_pares", "BTC/USD");

            //Get orderBook with top orders from all markets.
            CompiledOrderBook orderBook = getter.getCompiledOrderBook(limit,
                                                                        activityReference,
                                                                        currencyPair);

            Double profit = 0.0; //Profit that we can get.
            Double amount = 0.0; //Amount of money necessary to do it.

            //Points of the plot.
            ArrayList profitPoints = new ArrayList<>();
            ArrayList amountPoints = new ArrayList<>();

            //List of deals to make.
            ArrayList deals = new ArrayList<>(); //List of deals that should be made.
            final Double alpha = 0.1;
            Double optimalAmount = 0.0;
            Double optimalProfit = 0.0;
            Integer num = -1;   //Number of deals to make.
            Double curK = -1.0; //Current K.
            Double prevAmount = 0.0;
            Double prevProfit = 0.0;
            Double firstK = -1.0; //First value of K.
            //iterators.
            int bx = 0, ax = 0;

            OutputDataSet outputDataSet = new OutputDataSet();

            while ((ax < orderBook.getAsks().size())
                    && (bx < orderBook.getBids().size())
                    //While we can make profit from the deal.
                    && (orderBook.getBids().get(bx).getPrice() > orderBook.getAsks().get(ax).getPrice())) {

                num += 1;

                Double bidAmount = orderBook.getBids().get(bx).getAmount(); //Amount of top bid.
                Double askAmount = orderBook.getAsks().get(ax).getAmount(); //Amount of top ask.

                if (bidAmount.equals(0.0)) {
                    bx += 1;
                    continue;
                }
                if (askAmount.equals(0.0)) {
                    ax += 1;
                    continue;
                }
                //Amount of currency to buy (sell).
                Double m = Math.min(bidAmount, askAmount);



                Double currentProfit = (orderBook.getBids().get(bx).getPrice()
                        - orderBook.getAsks().get(ax).getPrice()) * m;

                profit += currentProfit;
                amount += orderBook.getAsks().get(ax).getPrice() * m;
                profitPoints.add(profit);
                amountPoints.add(amount);
                deals.add(new Deal("Buy", orderBook.getAsks().get(ax).getMarketName()
                        , m, orderBook.getAsks().get(ax).getPrice()));

                deals.add(new Deal("Sell", orderBook.getBids().get(bx).getMarketName()
                        , m, orderBook.getBids().get(bx).getPrice()));

                //Take into account that we have made a deal and top bid and ask are changed.
                Double oldBidAmount = orderBook.getBids().get(bx).getAmount();
                Double oldAskAmount = orderBook.getAsks().get(ax).getAmount();
                orderBook.getBids().get(bx).setAmount(oldBidAmount - m);
                orderBook.getAsks().get(ax).setAmount(oldAskAmount - m);

                //Check if we have achieved the optimal point.
                if (num.equals(2)) {
                    firstK = (profit - prevProfit) / (amount - prevAmount);
                }
                else if (num > 1) {
                    curK = (profit - prevProfit) / (amount - prevAmount);
                    if (curK / firstK >= alpha) {
                        optimalAmount = amount;
                        optimalProfit = profit;
                    }
                }
                prevAmount = amount;
                prevProfit = profit;
            }

            //Put data into the resulting data set.
            outputDataSet.setProfit(profit);
            outputDataSet.setAmount(amount);
            outputDataSet.setOptimalAmount(optimalAmount);
            outputDataSet.setOptimalProfit(optimalProfit);
            outputDataSet.setAmountPoints(amountPoints);
            outputDataSet.setProfitPoints(profitPoints);
            outputDataSet.setDeals(deals);

            //Unite buy and sell deals made on same market into one deal.
            outputDataSet.uniteDealsMadeOnSameMarkets();

            //Display data.
            publishProgress(outputDataSet);

            //Wait before next data updating.
            try {
                TimeUnit.SECONDS.sleep(updateRateSeconds);
            } catch (InterruptedException e) {
                Log.d(LOGTAG, e.getMessage());
            }
```

### model package

Contains classes mostly used to store data or work with it while SoloAsyncTask is executing.

#### PriceAmountPair

Class that represents a single order. Used in CompiledOrderBook. Has three fields:
-Double price
-Double amount
-String marketName (name of market this order was taken from)

#### Deal

Class that represents a single deal. Has four fields:
-Double price
-Double amount
-String marketName (name of market this order was taken from)
-String type ("Buy" or "Sell")

#### CompiledOrderBook

Created by OrderBookGetter and used in doInVackground of SoloAsyncTask. Contains two ArrayLists: bids and asks from all markets. Has methods:
- `addAll` - add all orders from other CompiledOrderBook
- `sort` - sort bids in descending order and asks in ascending

#### DealListData

Contains data for DealListAdapter. Contains four lists with information about deals:
- List<Double> prices
- List<Double> amounts
- List<String> names
- List<String> types

#### OutputDataSet

Contains all data collected and generated in doInBackground of SoloAsyncTask and is given as an argument to onProgressUpdate.

Has next fields:
- List amountPoints;
- List profitPoints;
- List<Deal> deals;
- Double profit;
- Double amount;
- Double optimalAmount;
- Double optimalProfit;

#### OrderBookGetter

Gets order books from all markets and compiles them into one CompiledOrderBook.

# 4. Building application from source code

To build application from source code you'll need a JDK and Android SDK installed.
In terminal change directory to the application's directory and execute the following command:
- gradlew assembleDebug (Windows)
- ./gradlew assembleDebug (Mac or Linux)

The apk file can be found in /app/build/outputs/apk/debug

Or you can use the prepared apk file from this repository (app-debug.apk).

Or you can install Android Studio, connect your phone to computer and press button "Run selected configuration".