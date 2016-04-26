##Layers Documentation

###Layers files

* _layers.js_ – contains the array of data layers pulled from the NASA GIBS repository
* _layerPickerModal.js_ – functions to instantiate the slider menu used for adjusting the alpha value of each layer


###Format for adding layers (in layers.js)

#####WMTS Example:
```javascript
var terraSnowCover = layers.addImageryProvider(new Cesium.WebMapTileServiceImageryProvider({
    url: "//map1a.vis.earthdata.nasa.gov/wmts-geo/wmts.cgi?TIME=2014-03-30&layer=MODIS_Terra_Snow_Cover",
    layer: "MODIS_Terra_Snow_Cover",
    style: "",
    format: "image/png",
    tileMatrixSetID: "EPSG4326_500m",
    maximumLevel: 8,
    tileWidth: 256,
    tileHeight: 256,
    tilingScheme: gibs.GeographicTilingScheme()
}));

terraSnowCover.alpha = 1.0;
```

* Push a new ImageryProvider onto the layers array instantiated at the top of the file
* Grab the URL from the website – you may have to look in the Network section of the browser's Developer Tools to find the WMTS or related link
  * For an example, see the [NASA Worldview MODIS_Terra_Snow_Cover](https://map1a.vis.earthdata.nasa.gov/wmts-geo/wmts.cgi?TIME=2014-03-30&layer=MODIS_Terra_Snow_Cover&tilematrixset=EPSG4326_500m&Service=WMTS&Request=GetTile&Version=1.0.0&Format=image%2Fpng&TileMatrix=0&TileCol=0&TileRow=0) data spread
* Take what you need from that URL, in this case only through the layer name, removing the http: 
  ```
  //map1a.vis.earthdata.nasa.gov/wmts-geo/wmts.cgi?TIME=2014-03-30&layer=MODIS_Terra_Snow_Cover
  ```
* Check the original URL for the tileMatrixSetID (e.g. "EPSG4326_500m"), format (e.g. "image/png"), and any other formatting options that are needed for the particular layer service
* Set the default alpha value to be within the range 0.0-1.0, depending on how transparent you want it (1.0 being opaque)


###Functions for adjusting layers (in layerPickerModal.js)
```javascript
layerPickerModalToggle()
```
* Shows and hides the slider menu on click
```javascript
addLayerToggleOption(label, layerName, minValue, maxValue, stepValue, defaultValue)
```
* Instantiates a slider bar, links a layer to it, and gives it a label
```javascript
updateLayerAlpha(layerName, value)
```
* Sets the layer alpha value to the value passed in to the function, which will be increments of 0.1 between 0.0 and 1.0

###Other data and functions

#####Attempt at adding GLIMS data:

```javascript
var glacierData = layers.addImageryProvider(new Cesium.WebMapServiceImageryProvider({
    url: "//www.glims.org/mapservice?layer=glac_lines",
}));

glacierData.alpha = 0.5;
```

Gives error: 
```
ERROR: Cross-Origin Resource Sharing (no Access-Control-Allow-Origin header)
```

You can reference this data at [GLIMS.org](https://www.glims.org/maps/glims).
For an example of the GLIMS WMS service available, see this [GLIMS WMS tile](http://www.glims.org/mapservice?SERVICE=WMS&VERSION=1.3.0&REQUEST=GetMap&FORMAT=image%2Fpng&TRANSPARENT=true&LAYERS=wgi_points&CRS=EPSG%3A3857&STYLES=&WIDTH=1167&HEIGHT=1017&BBOX=-11023510.415200116%2C-4152293.6083030845%2C-5314581.646636872%2C822839.6887224675).