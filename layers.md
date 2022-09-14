```mermaid
graph TB;
    id1(layers)-->id2("[vectorLayers]");
    id1(layers)-->id3("[rasterLayers]");
```
## Overview
The layers object contains the following data:
```json
"layers": {
    "vectorLayers": [],
    "rasterLayers": []
}
```
## Data
### vectorLayers
An array of vector layer objects.
### rasterLayers
An array of raster layer objects.