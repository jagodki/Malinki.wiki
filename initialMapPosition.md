```mermaid
graph TB;
    id1(initialMapPosition)-->id2(longitude);
    id1(initialMapPosition)-->id7(latitude);
    id1(initialMapPosition)-->id3(longitudinalMeters);
    id1(initialMapPosition)-->id4(latitudinalMeters);
```
## Overview
The initialMapPosition object contains the following data:
```json
"initialMapPosition": {
    "longitude": 15.0,
    "latitude": 56.0,
    "longitudinalMeters": 1000000.0,
    "latitudinalMeters": 1000000.0
}
```
## Data
### longitude
A double value for the longitude of the initial map position.
### latitude
A double value for the latitude of the initial map position.
### longitudinalMeters
A double value with the north-south-distance according to the center of the initial map position.
### latitudinalMeters
A double value with the east-west-distance according to the center of the initial map position.