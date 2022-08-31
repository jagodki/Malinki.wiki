```mermaid
graph LR;
    id1(Assets)-->id2(AccentColor);
    id1(Assets)-->id3(BasemapImages);
```

## Accent Colour
Malinki requires an accent colour for customising the app. The Xcode project of this project contains a default colour (pink), which can be edited for your own app. Just select _**Assets**_ in the _**project navigator**_ on the left size. Then select the assets entry _**AccentColor**_ and open the _**Attributes Inspector**_ on the right side. There you have various options for adjusting the accent colour, e.g. change the colour and adjusting the _**Appearance**_ (only one colour or light and dark).
<p align="center"><img src="https://raw.githubusercontent.com/jagodki/Malinki/main/assets/wiki_assets_colours.png" width=750/></p>

## Images
It is mandatory to provide one image per basemap in the assets catalogue. The Xcode project contains a folder with the default images. These images can be removed and own images inserted. It is not mandatory to store the images in an own folder or in the default folder. because the images will be referred by their name. The images must have the following size, otherwise thy will be scaled:
- width = 100 px
- size = 50 px
<p align="center"><img src="https://raw.githubusercontent.com/jagodki/Malinki/main/assets/wiki_assets_images.png" width=750/></p>
