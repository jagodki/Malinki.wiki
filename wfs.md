```mermaid
graph TB;
    id1(wfs)-->id2(baseURL);
    id1(wfs)-->id3(crs);
    id1(wfs)-->id4(typename);
    id1(wfs)-->id5(typenames);
    id1(wfs)-->id6(version);
    id1(wfs)-->id7(additionalParameters);
```
## Overview
The wfs object contains the following data:
```json
"wfs": {
    "baseURL": "",
    "crs": "",
    "typename": "",
    "typenames": "",
    "version": "",
    "additionalParameters": ""
}
```
## Data
### baseURL
The base URL of the service. All other url parameters will be concated to this string.
### crs
The CRS as EPSG code for GetMap-requests. `EPSG:4326` is mandatory at the moment.
### typename
The typename respectivly the layer to be queryied.
### typenames
The typename respectivly the layer to be queryied.
### version
The version of the WFS.
### additionalParameters
Additional parameters to be concated to the GetFeature-request, e.g. "key1=value1&key2=value2".