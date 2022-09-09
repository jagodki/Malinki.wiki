```mermaid
graph TB;
    id1(onStartUp)-->id2(theme);
    id1(onStartUp)-->id7(basemap);
    id1(onStartUp)-->id3(initialMapPosition);
```
## Overview
The onStartUp object contains the following data:
```json
"onStartUp": {
    "theme": 0,
    "basemap": 0,
    "initialMapPosition": {}
}
```
## Data
### theme
An integer representing the map theme visible on startup.
### basemap
An integer representing the basemap visible on startup.
### initialMapPosition
An object containing information for the map position on startup.