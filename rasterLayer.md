```mermaid
graph TB;
    id1(rasterLayer)-->id2(id);
    id1(rasterLayer)-->id3(internalName);
    id1(rasterLayer)-->id4(externalNames);
    id1(rasterLayer)-->id52(rasterTypes);
    id1(rasterLayer)-->id51(zConstraints);
    id1(rasterLayer)-->id5(imageName);
    id1(rasterLayer)-->id6(opacity);
```
## Overview
The raster layer object contains the following data:
```json
{
    "id": 0,
    "internalName": "",
    "externalNames": {},
    "rasterTypes": {},
    "zConstraints": {},
    "imageName": "",
    "opacity": 1.0
}
```
## Data
### id
An integer value representing the raster layer, should be unique in the whole configuration.
### internalName
A string for the name used for internal uses of the app. Should be unique in the whole configuration. Following internal names are mandatory for the usage of Apple map services:

- apple_roads
- apple_aerial
- apple_hybrid

Use apple as raster type in combination with these internal names to control the Apple map service type.
### externalNames
An object containing the external names of the raster layer.
### rasterTypes
An object representing the data type for raster data.
### zConstraints
An object to store information about the scale constraint, i.e. the visibility range, of the raster layer.
### imageName
A string representing the name of the icon of the raster layer. Only icon names from SF Symbols are valid.
### opacity
A double value for the opacity of the current basemap.