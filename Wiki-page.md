### Добро пожаловать в описание работы CashYou!


# 1. Получение API
Для подключения к онлайн-биржам используется библиотека [Retrofit](http://square.github.io/retrofit/). Разобраться в её работе можно на примере кода: 
``` 
retrofit = new Retrofit.Builder()
                                .baseUrl("https://bittrex.com") //Базовая часть адреса
                                .addConverterFactory(GsonConverterFactory.create()) //Конвертер, необходимый для преобразования JSON'а в объекты
                                .build();
                        getInterface = retrofit.create(GETinterface.class); //Создаем объект, при помощи которого будем выполнять запросы
                        bittrexAPI = new BittrexAPI();
                        bittrexAPI.execute();
```
Также используется интерфейс для выбора конкретной биржи и получаемых от нее данных.
Для корректной работы приложения все действия происходят в [Асинхронных потоках](https://habr.com/post/124484/).

# 2. График
Для построения графиков была использована библиотека [MPAndroidChart](https://github.com/PhilJay/MPAndroidChart). Для корректной работы мы сортируем полученные данные и конвертируем их в объекты типа BarEntry (всего 2 контейнера данных: для asks и bids), передаем графикам и настраиваем их внешний вид. 
```
            List<Buy> buyList = data.getResult().getBuy(); // Creating of bids' container
            Collections.sort(buyList); //sorting to avoid rendering crashes
            Collections.max(buyList);
            List<Sell> sellList = data.getResult().getSell(); 
            List<BarEntry> entries = new ArrayList<>();
            int c = 0;
            for (Buy i : buyList) {  //adding data to BarEntry ArrayList
                Float quan = i.getQuantity().floatValue();
                Float rate = i.getRate().floatValue();
                if (quan > maxQuan) {
                    maxQuan = quan;
                }
                if (rate > maxBuy) {
                    maxBuy = rate;
                }
                entries.add(new BarEntry(rate, quan));
            }
```
# 3. UI и дизайн
![](https://image.ibb.co/kJ14Ko/Screenshot_2018_06_21_04_46_16_472_com_example_user_kursach.png)

Можем наблюдать, два выпадающих окна выбора валюты и биржи соответственно, так называемый "[Биржевой стакан](https://ru.wikipedia.org/wiki/%D0%91%D0%B8%D1%80%D0%B6%D0%B5%D0%B2%D0%BE%D0%B9_%D1%81%D1%82%D0%B0%D0%BA%D0%B0%D0%BD)", SeekBar для настройки частоты обновления, ProgressBar, который показывает, сколько времени осталось до следующего обновления, а также небольшое текстовое поле для отображения самых необходимых данных.

В ландшафтном положении телефона мы убрали ненужные элементы UI, чтобы предоставить больше пространства графикам. Выглядит оно так: 

![](https://image.ibb.co/mwrRX8/image.png)

Как это работает можно понять отсюда:
```
        if (getResources().getConfiguration().orientation == Configuration.ORIENTATION_PORTRAIT) {
            LinearLayout linearLayout = findViewById(R.id.spinners);
            LinearLayout.LayoutParams lp = (LinearLayout.LayoutParams) linearLayout.getLayoutParams();
            lp.height = 100;
            linearLayout.setLayoutParams(lp);
            LinearLayout lLOr = findViewById(R.id.lLOrient);
            lLOr.setOrientation(LinearLayout.VERTICAL);
        } else if (getResources().getConfiguration().orientation == Configuration.ORIENTATION_LANDSCAPE) {
            LinearLayout linearLayout = findViewById(R.id.spinners);
            LinearLayout.LayoutParams lp = (LinearLayout.LayoutParams) linearLayout.getLayoutParams();
            lp.height = 0;
            linearLayout.setLayoutParams(lp);
            LinearLayout lLOr = findViewById(R.id.lLOrient);
            lLOr.setOrientation(LinearLayout.HORIZONTAL);
        }
```
# 4. Ссылки

[APK-file ](https://drive.google.com/open?id=16Jvmju37bp3Z7388VLGdyWWK4TC_naaz)

[Me on GitHub](https://github.com/DanSytnikov)