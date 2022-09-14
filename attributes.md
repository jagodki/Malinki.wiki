```mermaid
graph TB;
    id1(attributes)-->id2(id);
    id1(attributes)-->id3(title);
    id1(attributes)-->id4(geometry);
```
## Overview
The attributes object contains the following data:
```json
"attributes": {
    "id": "",
    "title": "",
    "geometry": ""
}
```
## Data
### id
The name of the id field provided by the feature service.
### title
The name of the title field provided by the feature service.
### geometry
The name of the geometry field provided by the feature service. Can be `null`, if no geometry is published.