```mermaid
graph TB;
    id1(rasterTypes)-->id2(tms);
    id1(rasterTypes)-->id7(wms);
    id1(rasterTypes)-->id3(wmts);
    id1(rasterTypes)-->id4(apple);
```
## Overview
The rasterTypes object contains the following data:
```json
"rasterTypes": {
    "tms": {},
    "wms": {},
    "wmts": {},
    "apple": true
}
```
## Data
### tms
An object containing the configuration for a TMS. This value has to be `null` if not used.
### wms
An object containing the configuration for a WMS. This value has to be `null` if not used.
### wmts
An object containing the configuration for a WMTS. This value has to be `null` if not used.
### apple
This value has to be `true`, if Apples own map service should be used and `null`, if not. The internal name of the layer has to be one of the predefined names to control the map type, if this value is `true`, documented in the [basemap article](https://github.com/jagodki/Malinki/wiki/basemap).