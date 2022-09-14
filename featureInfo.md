```mermaid
graph TB;
    id1(featureInfo)-->id2(wms);
    id1(featureInfo)-->id3(wfs);
    id1(featureInfo)-->id4(localFile);
    id1(featureInfo)-->id5(remoteFile);
```
## Overview
The featureInfo object contains the following data:
```json
"featureInfo": {
    "wms": {},
    "wfs": {},
    "localFile": {},
    "remoteFile": {}
}
```
## Data
### wms
An object containing the configuration for GetFeatureInfo-requests on a WMS.
### wfs
An object containing the configuration for GetFeature-requests on a WFS.
### localFile
The name of the local GeoJSON file bundled with the app. The string should not include the file extension, only the file name. Has to be `null` if another vector type is used. Features from GeoJSON will be queried with an interaction of their bounding box with the tapped position.
### remoteFile
The url of the remote GeoJSON file accessable via HTTP or HTTPS. Has to be `null` if another vector type is used. Features from GeoJSON will be queried with an interaction of their bounding box with the tapped position.