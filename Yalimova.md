### **ApplicationForCryptocurrency**

***

In this application, we only read data from the _Bitfinex_ exchange.
Getting the API in the file _BitfinexRouter.swift_. We set our URL address. In function, _asURLRequest()_, we call the method using the URL and path of the variable that contains the ending of the URL. Then we create a structure that will contain the answer to our query.

```swift
import Foundation
import Alamofire

struct API {
    static func Bitfinex_BTC_USD() -> DataRequest {
        return Alamofire.request(BitfinexRouter.btcusd)
    }
}
```

The file _BitfinexListing.swift_ has a structure _ListItem_. We analyze the values from the JSON response to our respective variables.

In the file _API.swift_ in the structure API to be contained queries.

In the file _ViewController.swift_ in the function _fetchBitfinex_BTC_USDListing()_ we make a request for information from the Bitfinex market about Bitcoin in dollars. First, we get a JSON response using the corresponding method from the _API.swift_. Then we add our request, bet on external arrays.

In the function _setupChartsView_, we assign the necessary values for plotting the graph - the histogram. In the _drawChart()_ function, set our graph.