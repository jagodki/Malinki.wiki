```mermaid
graph TB;
    id1(tms)-->id2(url);
    id1(tms)-->id7(invertedYAxis);
```
## Overview
The tms object contains the following data:
```json
"tms": {
    "url": "",
    "invertedYAxis": true
}
```
## Data
### url
The url of the TMS including placeholders, e.g. `https://tile.openstreetmap.org/{z}/{x}/{y}.png`.
### invertedYAxis
A boolean value indicating, whether the y-axis of the service is inverted (TMS standard) or not (OGC standards).