```mermaid
graph TB;
    id1(legendGraphic)-->id2(filename);
    id1(legendGraphic)-->id7(url);
```
## Overview
The legendGraphic object contains the following data:
```json
"legendGraphic": {
    "filename": "",
    "url": ""
}
```
## Data
### filename
The name of the graphic file stored in the app assets. Can be `null` if graphic file is not stored inside the app.
### url
The url to request the graphic file, e.g. using a GetLegendGraphic-request. Can be `null` if legend graphic is not provided via an url.