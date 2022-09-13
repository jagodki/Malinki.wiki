```mermaid
graph TB;
    id1(mapTheme)-->id2(id);
    id1(mapTheme)-->id3(internalName);
    id1(mapTheme)-->id4(externalNames);
    id1(mapTheme)-->id5(iconName);
    id1(mapTheme)-->id6(layers);
```
## Overview
The mapTheme object contains the following data:
```json
{
    "id": 0,
    "internalName": "",
    "externalNames": {},
    "iconName": "",
    "layers": {}
}
```
## Data
### id
An integer value representing the map theme, should be unique in the whole configuration.
### internalName
The internal name of this map theme, should be unique in the whole configuration.
### externalNames
An object containing the external names of the map theme shown in the user interface.
### iconName
A string representing the name of the icon of the map theme. Only icon names from SF Symbols are valid.
### layers
An object containing all map layers of this map theme.