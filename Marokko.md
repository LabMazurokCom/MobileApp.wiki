## Введение
Четвёртый семестр, курсовая работа, 

И все предметы сложны, и этот же такой.

Хотя бы не заставили писать крипто-бота,

Который сам на бирже меняется валютой.

Но стоит поговорить о самой курсовой.

Какая же работа нашему курсу предстояла:

Должны были мы построить график такой,

Чтобы криптовалюта нам показала,

Что, где и когда людям надо продавать.

И это должно быть на телефоне приложение.

Как у нас вышло сделать, преподавателю решать,

Но не снижать оценку за это стихотворение.
## API

``` swift
struct API {
    static func Bitfinex_BTC_USD() -> DataRequest {
        return Alamofire.request(BitfinexRouter.btcusd)
    }
    static func Bitstamp_BTC_USD() -> DataRequest {
        return Alamofire.request(BitstampRouter.btcusd)
    }
    static func CEX_BTC_USD() -> DataRequest {
        return Alamofire.request(CEXRouter.btcusd)
    }
}
```
## График и скриншот
![](https://github.com/LabMazurokCom/MobileApp/blob/master/Marokko/Simulator_Screen_Shot_iPhone_8_Plus.png)

### Код для графика:
```swift
func updateGraph() {
        var barChartEntry = [BarChartDataEntry]()
        let value1 = BarChartDataEntry(x: 1.0, y: askBitfinex)
        barChartEntry.append(value1)
        let value2 = BarChartDataEntry(x: 2.0, y: askBitstamp)
        barChartEntry.append(value2)
        let value3 = BarChartDataEntry(x: 3.0, y: askCEX)
        barChartEntry.append(value3)
        
        var barChartEntry1 = [BarChartDataEntry]()
        let value4 = BarChartDataEntry(x: 4.0, y: bidBitfinex)
        barChartEntry1.append(value4)
        let value5 = BarChartDataEntry(x: 5.0, y: bidBitstamp)
        barChartEntry1.append(value5)
        let value6 = BarChartDataEntry(x: 6.0, y: bidCEX)
        barChartEntry1.append(value6)
        
        var barChartEntry2 = [BarChartDataEntry]()
        let value7 = BarChartDataEntry(x: 7.0, y: priceBitfinex)
        barChartEntry2.append(value7)
        let value8 = BarChartDataEntry(x: 8.0, y: priceBitstamp)
        barChartEntry2.append(value8)
        let value9 = BarChartDataEntry(x: 9.0, y: priceCEX)
        barChartEntry2.append(value9)
        
        let bar1 = BarChartDataSet(values: barChartEntry, label: "Ask")
        bar1.setColor(NSUIColor.red)
        
        let bar2 = BarChartDataSet(values: barChartEntry1, label : "Bid")
        bar2.setColor(NSUIColor.green)
        
        let bar3 = BarChartDataSet(values: barChartEntry2, label : "Last Price")
        bar3.setColor(NSUIColor.black)
        
        let xAxis = graph.xAxis
        xAxis.drawLabelsEnabled = false
        xAxis.drawGridLinesEnabled = false
        
        
        let yAxis = graph.rightAxis
        yAxis.drawLabelsEnabled = false
        yAxis.drawGridLinesEnabled = false
        
        let yAxis1 = graph.leftAxis
        yAxis1.drawGridLinesEnabled = false
        yAxis1.drawLabelsEnabled = false
        
        let data = BarChartData(dataSets: [bar1,bar2,bar3])
        data.barWidth = 0.5
        data.groupBars(fromX: 1.0, groupSpace: 1.0, barSpace: 0.03)
        
        let l = graph.legend
        l.horizontalAlignment = .right
        l.verticalAlignment = .top
        l.orientation = .vertical
        
        graph.isUserInteractionEnabled = false
        graph.data = data
        graph.chartDescription?.text = ""
        
    }
```