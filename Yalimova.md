### **ApplicationForCryptocurrency**

***

In this application, we only read data from the _Bitfinex_ exchange.
Getting the API in the file _BitfinexRouter.swift_. We set our URL address. In function, _asURLRequest()_, we call the method using the URL and path of the variable that contains the ending of the URL. Then we create a structure that will contain the answer to our query.

```swift
import Foundation
import Alamofire

enum BitfinexRouter: URLRequestConvertible {
    static var baseURL: String = "https://api.bitfinex.com/v1/book/"
    
    case btcusd
    
    var method: Alamofire.HTTPMethod {
        return .get
    }
    
    var path: String {
        switch self {
        case .btcusd:
            return "btcusd/"
        }
    }
    
    func asURLRequest() throws -> URLRequest {
        let url = Foundation.URL(string: BitfinexRouter.baseURL)!
        var urlRequest = URLRequest(url: url.appendingPathComponent(path))
        urlRequest.httpMethod = method.rawValue
        
        let urlEncoder = URLEncoding.default
        
        switch self {
        case .btcusd:
            return try urlEncoder.encode(urlRequest, with: ["limit_bids": 10, "limit_asks": 10, "group": 1])
        }
    }
}
```

The file _BitfinexListing.swift_ has a structure _ListItem_. We analyze the values from the JSON response to our respective variables.

```swift
import Foundation
import SwiftyJSON

struct Listing {
    let timestamp : String
    let asks: [ListingItem]
    let bids: [ListingItem]
    
    init(with json: JSON) {
        self.timestamp = json["timestamp"].stringValue
        self.asks = json["asks"].arrayValue.map({ ListingItem.init(with: $0) })
        self.bids = json["bids"].arrayValue.map({ ListingItem.init(with: $0) })
    }
}

struct ListingItem {
    let price : Double
    let amount : Double
   
    init(with json: JSON) {
            self.price = json["price"].doubleValue
            self.amount = json["amount"].doubleValue
    }
}
```

In the file _API.swift_ in the structure API to be contained queries.

```swift
import Foundation
import Alamofire

struct API {
    static func Bitfinex_BTC_USD() -> DataRequest {
        return Alamofire.request(BitfinexRouter.btcusd)
    }
}
```

In the file _ViewController.swift_ in the function _fetchBitfinex_BTC_USDListing()_ we make a request for information from the Bitfinex market about Bitcoin in dollars. First, we get a JSON response using the corresponding method from the _API.swift_. Then we add our request, bet on external arrays.

```swift
import UIKit
import SwiftyJSON
import Charts
import Alamofire


class ViewController: UIViewController {
    @IBOutlet weak var chartView: BarChartView!
    @IBOutlet weak var ask: UITextField!
    @IBOutlet weak var bid: UITextField!
    
    fileprivate var currentRequest: DataRequest?
    
    var asksArr : [ListingItem] = []
    var bidsArr : [ListingItem] = []
    
    var timer = Timer()
    
    override func viewDidLoad() {
        super.viewDidLoad()
        
        setupChartsView()
        fetchBitfinex_BTC_USDListing()
        timer = Timer(timeInterval: 5.0, target: self, selector: #selector(fetchBitfinex_BTC_USDListing), userInfo: nil, repeats: true)
        RunLoop.main.add(timer, forMode: .defaultRunLoopMode)
    }
    
    @objc func fetchBitfinex_BTC_USDListing() {
        API.Bitfinex_BTC_USD().responseJSON { (response) in
            guard let JSONObject = response.value
                else { return }
            
            let json = JSON(JSONObject)
            let listings = Listing(with: json)
            
            self.ask.text = listings.asks
                .map({String($0.amount)})
                .joined(separator: ", ")
            self.bid.text = listings.bids
                .map({String($0.amount)})
                .joined(separator: ", ")
            
            self.asksArr = listings.asks
            self.bidsArr = listings.bids
            
            self.drawChart()
        }
    }
```

In the function _setupChartsView_, we assign the necessary values for plotting the graph - the histogram. In the _drawChart()_ function, set our graph.

```swift
    private func setupChartsView() {
        chartView.drawBarShadowEnabled = false
        chartView.drawValueAboveBarEnabled = false
        
        chartView.maxVisibleCount = 60
        
        let leftAxisFormatter = NumberFormatter()
        leftAxisFormatter.minimumFractionDigits = 0
        leftAxisFormatter.maximumFractionDigits = 1
        leftAxisFormatter.negativeSuffix = " $"
        leftAxisFormatter.positiveSuffix = " $"
        
        let xAxis = chartView.xAxis
        xAxis.labelPosition = .bottom
        xAxis.labelFont = .systemFont(ofSize: 10)
        xAxis.granularity = 1
        xAxis.labelCount = 7
        xAxis.valueFormatter = DefaultAxisValueFormatter(formatter: leftAxisFormatter)
        
        let leftAxis = chartView.leftAxis
        leftAxis.labelFont = .systemFont(ofSize: 10)
        leftAxis.labelCount = 8
        leftAxis.labelPosition = .outsideChart
        leftAxis.spaceTop = 0.15
        leftAxis.axisMinimum = 0 // FIXME: HUH?? this replaces startAtZero = YES
        
        let rightAxis = chartView.rightAxis
        rightAxis.enabled = true
        rightAxis.labelFont = .systemFont(ofSize: 10)
        rightAxis.labelCount = 8
        rightAxis.valueFormatter = leftAxis.valueFormatter
        rightAxis.spaceTop = 0.15
        rightAxis.axisMinimum = 0
        
        let l = chartView.legend
        l.horizontalAlignment = .left
        l.verticalAlignment = .bottom
        l.orientation = .horizontal
        l.drawInside = false
        l.form = .circle
        l.formSize = 9
        l.font = UIFont(name: "HelveticaNeue-Light", size: 11)!
        l.xEntrySpace = 4
    }
    
    func drawChart() {
        let asksVals = asksArr.map({ BarChartDataEntry(x: $0.price, y: $0.amount) })
        let bidsVals = bidsArr.map({ BarChartDataEntry(x: $0.price, y: $0.amount) })
        let yVals = asksVals + bidsVals
        let colors = yVals.enumerated().map { (offset, _) -> UIColor in
            if offset < asksVals.count {
                return UIColor.red // Цвет для asks
            } else {
                return UIColor.blue // Цвет для bids
            }
        }
        
        var set1: BarChartDataSet! = nil
        if let set = chartView.data?.dataSets.first as? BarChartDataSet {
            set1 = set
            set1.values = yVals
            set1.colors = colors
            chartView.data?.notifyDataChanged()
            chartView.notifyDataSetChanged()
        } else {
            set1 = BarChartDataSet(values: yVals, label: "Latest data")
            set1.colors = colors
            set1.drawValuesEnabled = false
            
            let data = BarChartData(dataSet: set1)
            data.setValueFont(UIFont(name: "HelveticaNeue-Light", size: 10)!)
            data.barWidth = 0.4 // Ширина колонки
            chartView.data = data
        }
    }
}
```
The final form of the application:

![](https://github.com/Ivanna1998/ApplicationStart/blob/master/%D0%A1%D0%BD%D0%B8%D0%BC%D0%BE%D0%BA%20%D1%8D%D0%BA%D1%80%D0%B0%D0%BD%D0%B0%202018-06-23%20%D0%B2%2000.38.40.png)