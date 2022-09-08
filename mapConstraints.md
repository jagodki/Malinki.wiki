```mermaid
graph TB;
    id1(mapConstraints)-->id2(scale);
    id1(mapConstraints)-->id7(region);
```
## Overview
The mapConstraints objects contains the following data:
```json
"mapConstraints": {
    "scale": {},
    "region": {}
}
```
## Data
### scale
An object containing information about the minimum and maximum map scale for the app.
### region
An object containing information about the map region, respectively the bounding box of map.