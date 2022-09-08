```mermaid
graph TB;
    id1(inAppPurchases)-->id2(mapToolsProductID);
    id1(inAppPurchases)-->id3(supportText);
```
## Overview
The inAppPurchases object contains the following data:
```json
"inAppPurchases": {
    "mapToolsProductID": "",
    "supportText": {}
}
```
## Data
### mapToolsProductID
The product id of the in-app purchase, used e.g. in AppStore Connect to register the product. Default-value is _**com.mapTools**_.
### supportText
An array of the support text in different languages. This text will be displayed in the bottom sheet with the in-app purchase.