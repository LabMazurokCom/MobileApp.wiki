Для подключения к онлайн-биржам используется библиотека [Retrofit](http://square.github.io/retrofit/). 
``` 
Retrofit retrofit = new Retrofit.Builder()
                .baseUrl("https://cex.io")
                .addConverterFactory(GsonConverterFactory.create())
                .build();
getInterface = retrofit.create(GetInterfaceExchanges.class);
```
Для построения графиков была использована библиотека [MPAndroidChart](https://github.com/PhilJay/MPAndroidChart). Для корректной работы мы сортируем полученные данные и конвертируем их в объекты типа BarEntry (всего 2 контейнера данных: для asks и bids), передаем графикам и настраиваем их внешний вид. 
```
          String listStr;
            List<BarEntry> bidEntries = new ArrayList<>();
            List<BarEntry> askEntries = new ArrayList<>();
            List<List<Float>> buyList = data.getBids();
            List<List<Float>> sellList = data.getAsks();

            float maxQuan = 0;
            float minSell = 999999999;
            float maxBuy = 0;
            float percentageChange;

            for (List<Float> i : buyList) {
                Float quan = i.get(1);
                Float rate = i.get(0);
                if (quan > maxQuan) {
                    maxQuan = quan;
                }
                if (rate > maxBuy) {
                    maxBuy = rate;
                }
                bidEntries.add(new BarEntry(rate, quan));
            }
            listStr = ("\nMaxBuy:" + maxBuy + "  MaxQuan:" + maxQuan);
            maxQuan = 0;
            for (List<Float> i : sellList) {
                Float quan = i.get(1);
                Float rate = i.get(0);
                if (quan > maxQuan) {
                    maxQuan = quan;
                }
                if (rate < minSell) {
                    minSell = rate;
                }
                askEntries.add(new BarEntry(rate, quan));
            }
            percentageChange = (maxBuy-minSell)/minSell;
            listStr = listStr + ( "\nMinSell:" + minSell + "  MaxQuan:" + maxQuan
                    + "\nPercentage Change:" + percentageChange + "%");
            tv.setText(listStr);

            BarDataSet bidChart = new BarDataSet(bidEntries, "Bid");
            bidChart.setColor(Color.parseColor("#b60f13"));

            BarDataSet askChart = new  BarDataSet(askEntries, "Ask");
            askChart.setColor(Color.parseColor("#0523c1"));

            BarChart chart = findViewById(R.id.barChart_cex);

            BarData chartData = new BarData();

            chartData.setBarWidth(0.5f);
            chartData.addDataSet(bidChart);
            chartData.addDataSet(askChart);
            chartData.setValueTextColor(Color.TRANSPARENT);
            chartData.setValueTextSize(10);
            chart.setData(chartData);
            chart.setDescription(null);
            chart.getLegend().setTextSize(12);

            chart.invalidate();
```

# График для биржи `EXMO`
![](https://image.ibb.co/n6ZW9z/device_2018_09_19_202144.png)

Для создания графика `Profit` был создан класс `MainOrderBook` в котором были сделаны два массивы `bids` и `asks`. В этих массивах хранятся отсортированные биды и аски из пяти бирж.

```
 
   public List<List<Float>> getBids() {
        CEX_API cexAPI = getCexResponse();
        Bitstamp_API bitstamp = getBitstampResponse();
        CoinsBank_API coinsBank = getCoinsBankResponse();
        EXMO_API exmoAPI = getExmoResponse();
        GDAX_API gdaxAPI = getGdaxResponse();
        addAllIfNotNull(bids, cexAPI.getBids());
        addAllIfNotNull(bids, bitstamp.getBids());
        addAllIfNotNull(bids, coinsBank.getBids());
        addAllIfNotNull(bids, exmoAPI.getBTCUSD().getBid());
        addAllIfNotNull(bids, gdaxAPI.getBids());

        Collections.sort(bids, new ListFloatReverseComparator());
        bids.subList(100, bids.size()).clear();
        return bids;
    }

    public List<List<Float>> getAsks() {
        CEX_API cexAPI = getCexResponse();
        Bitstamp_API bitstamp = getBitstampResponse();
        CoinsBank_API coinsBank = getCoinsBankResponse();
        EXMO_API exmoAPI = getExmoResponse();
        GDAX_API gdaxAPI = getGdaxResponse();
        addAllIfNotNull(asks, cexAPI.getAsks());
        addAllIfNotNull(asks, bitstamp.getAsks());
        addAllIfNotNull(asks, coinsBank.getAsks());
        addAllIfNotNull(asks, exmoAPI.getBTCUSD().getAsk());
        addAllIfNotNull(asks, gdaxAPI.getAsks());

        Collections.sort(asks, new ListFloatComparator());
        asks.subList(100, asks.size()).clear();
        return asks;
    }
```
# График Profit
![](https://image.ibb.co/kY9TNK/device_2018_09_19_202222.png)