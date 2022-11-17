```mermaid
graph TB;
    id1(wms)-->id2(baseURL);
    id1(wms)-->id7(crs);
    id1(wms)-->id3(layers);
    id1(wms)-->id4(styles);
    id1(wms)-->id12(format);
    id1(wms)-->id17(version);
    id1(wms)-->id13(queryLayers);
    id1(wms)-->id14(infoFormat);
    id1(wms)-->id15(featureCount);
    id1(wms)-->id16(fields);
```
## Overview
The wms object contains the following data:
```json
"wms": {
    "baseURL": "",
    "crs": "",
    "layers": "",
    "styles": "",
    "format": "",
    "version": "",
    "queryLayers": "",
    "infoFormat": "",
    "featureCount": 10,
    "fields":[]
}
```
Width and height will be inserted automatically in the request. Malinki requests only a very small image for the GetFeatureInfo to improve the results and the computation time of the server.
## Data
### baseURL
The base URL of the service. All other url parameters will be concated to this string.
The string can contain the following time and date related placeholders and will be replaced with the current date and time (only UTC):
- {YYYY}: the current year
- {MM}: the current month
- {DD}: the current day
- {hh}: the current hour
- {mm}: the current minute
- {ss}: the current second
### crs
The CRS as EPSG code for GetFeatureInfo-requests. `EPSG:4326` is mandatory.
### layers
The layers of the service to be queried for the map image.
### styles
The styles of the layers to be queried. An empty string, i.e. `""`, will query the default styles.
### format
The image format of the queried images, e.g. `"image/png"` or `"image/jpg"`.
### version
The WMS version, e.g. `"1.3.0"`.
### queryLayers
The layers of the service to be queried for the feature info.
### infoFormat
The MIME-type of the server response. The response has to be JSON, so a possible info format could be `application/json`.
### featureCount
The maximum number of features returned by the server.
### fields
Not used at the moment by Malinki. Just leave this array empty.