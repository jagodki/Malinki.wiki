```mermaid
graph TB;
    id1(Root)-->id2(mapThemes);
    id1(Root)-->id7(basemaps);
    id1(Root)-->id3(onStartup);
    id1(Root)-->id4(mapConstraints);
    id1(Root)-->id5(cacheName);
    id1(Root)-->id6(inAppPurchases);
```
## Overview
The configuration file contains the following keys at the root level:
```json
{
    "mapThemes": [],
    "basemaps": [],
    "onStartUp": {},
    "mapConstraints": {},
    "cacheName": "",
    "inAppPurchases": {}
}
```
## Data
### mapThemes
An array to configure all data sticked together to themes.
### basemaps
An array containing basemaps available in the app.
### onStartup
A dictionary containing different configurations directly after the app start.
### mapConstraints
Different settings regarding the map behaviour.
### cacheName
A string with the name of the internal directory for storing the cached map tiles. There are no restrictions for the cache name. The app is tested against the string _**TILE_CACHE**_.
### inAppPurchases
Configurations regarding the in app purchases. Can be set to _**null**_ to disable the in-app purchases, i.e. all map tools would be available.