```mermaid
graph TB;
    id1(scale)-->id2(min);
    id1(scale)-->id7(max);
```
## Overview
The scale objects contains the following data:
```json
"mapConstraints": {
    "min": 1.0,
    "max": 1000.0
}
```
## Data
### min
The minimum scale as a double value. Because of the usage of the MapKit framework, the value represents the minimum distance between the view point and the ground in meters. More information in the [MapKit documentation](https://developer.apple.com/documentation/mapkit/mkmapview/camerazoomrange).
### max
The maximum scale as a double value. Because of the usage of the MapKit framework, the value represents the maximum distance between the view point and the ground in meters. More information in the [MapKit documentation](https://developer.apple.com/documentation/mapkit/mkmapview/camerazoomrange).