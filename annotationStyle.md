```mermaid
graph TB;
    id1(annotationStyle)-->id2(colour);
    id1(annotationStyle)-->id3(glyph);
```
## Overview
The annotationStyle object contains the following data:
```json
"annotationStyle": {
    "colour": "",
    "glyph": ""
}
```
## Data
### colour
The name of the colour stored as an asset in the Xcode project.
### glyph
The name of the icon displayed in the annotation. Only icon names from SF Symbols are valid.