This implementation of the geoApi is using ESRI's [Javascript API](https://developers.arcgis.com/javascript/). This page maintains a list of classes in the API that are being loaded and used.  The list is used as reference when generating a [custom build](http://jso.arcgis.com/) of the ESRI JS API.

Map and Map Enhancements
* esri/map
* esri/dijit/Basemap
* esri/dijit/BasemapGallery
* esri/dijit/BasemapGallery

Layers
* esri/layers/FeatureLayer
* esri/layers/GraphicsLayer
* esri/layers/WMSLayer
* esri/layers/LayerDrawingOptions

Layers (to be added)
* esri/layers/ArcGISDynamicMapServiceLayer
* esri/layers/WMSLayerInfo
* esri/layers/ArcGISImageServiceLayer
* esri/layers/ArcGISTiledMapServiceLayer
* esri/layers/WebTiledLayer [WMTS support]
* esri/layers/ImageParameters [support definition queries in Dynamic]

Utility
* dojo/Deferred
* esri/request