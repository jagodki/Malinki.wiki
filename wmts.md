```mermaid
graph TB;
    id1(wms)-->id2(baseURL);
    id1(wms)-->id7(tileMatrixSet);
    id1(wms)-->id3(layer);
    id1(wms)-->id4(style);
    id1(wms)-->id12(format);
    id1(wms)-->id17(version);
```
## Overview
The wmts object contains the following data:
```json
"wms": {
    "baseURL": "",
    "tileMatrixSet": "",
    "layer": "",
    "style": "",
    "format": "",
    "version": ""
}
```
## Data
### baseURL
The base URL of the service. All other url parameters will be concated to this string.
### tileMatrixSet
The name of the tile matrix set of the service.
### layer
The layer of the service to be queried.
### style
The style of the layer to be queried.
### format
The image format of the queried tiles, e.g. `"image/png"` or `"image/jpg"`.