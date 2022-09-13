```mermaid
graph TB;
    id1(externalNames)-->id2(de);
    id1(externalNames)-->id7(en);
    id1(externalNames)-->id3(fr);
    id1(externalNames)-->id4(pl);
    id1(externalNames)-->id8(sv);
```
## Overview
The externalNames object contains the following data:
```json
"externalNames": {
    "de": "",
    "en": "",
    "fr": "",
    "pl": "",
    "sv": ""
}
```
## Data
### de
The external name of the basemap in German.
### en
The external name of the basemap in English. This is the default language, if the device language is not supported by Malinki.
### fr
The external name of the basemap in French.
### pl
The external name of the basemap in Polish.
### sv
The external name of the basemap in Swedish.