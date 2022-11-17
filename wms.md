```mermaid
graph TB;
    id1(wms)-->id2(baseURL);
    id1(wms)-->id7(crs);
    id1(wms)-->id3(layers);
    id1(wms)-->id4(styles);
    id1(wms)-->id12(format);
    id1(wms)-->id17(version);
    id1(wms)-->id13(width);
    id1(wms)-->id14(height);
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
    "width": 256,
    "height": 256
}
```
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
The CRS as EPSG code for GetMap-requests. `EPSG:3857` is recommended, `EPSG:4326` is also possible but will result in distorted map images. Other CRS cannot be integrated.
### layers
The layers of the service to be queried.
### styles
The styles of the layers to be queried. An empty string, i.e. `""`, will query the default styles.
### format
The image format of the queried images, e.g. `"image/png"` or `"image/jpg"`.
### version
The WMS version, e.g. `"1.3.0"`.
### width
The width of the queried image. The value `256` is mandatory.
### height
The height of the queried image. The value `256` is mandatory.