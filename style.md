```mermaid
graph TB;
    id1(style)-->id2(annotationStyle);
    id1(style)-->id3(featureStyle);
```
## Overview
The style object contains the following data:
```json
"style": {
    "annotationStyle": {},
    "featureStyle": {}
}
```
## Data
### annotationStyle
An object with information about the styling for map annotations within.
### featureStyle
An object with information about the styling for the queried geometry from the feature info request within.