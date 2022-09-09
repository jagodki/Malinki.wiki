```mermaid
graph TB;
    id1(region)-->id2(center);
    id1(region)-->id7(longitudinalMeters);
    id1(region)-->id3(longitudinalMeters);
```
## Overview
The region object contains the following data:
```json
"region": {
    "center": {},
    "longitudinalMeters": 10000000.0,
    "latitudinalMeters": 10000000.0
}
```
## Data
### center
An object containing information about the center of the visible and usable map region.
### longitudinalMeters
A double value with the north-south-distance according to the center of the visible and usable map region.
### latitudinalMeters
A double value with the east-west-distance according to the center of the visible and usable map region.