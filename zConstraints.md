```mermaid
graph TB;
    id1(zConstraints)-->id2(min);
    id1(zConstraints)-->id7(max);
```
## Overview
The zConstraints object contains the following data:
```json
"zConstraints": {
    "min": 0,
    "max": 25
}
```
## Data
### min
The lowest zoom level regarding the TMS standard for querying map data from the service. **This value is also used for WMS and WMTS.**
### max
The highest zoom level regarding the TMS standard for querying map data from the service. **This value is also used for WMS and WMTS.**