## 基本概念
![ol3](https://raw.githubusercontent.com/RLwu/GIS/master/images/ol3.jpg)

### Map
OpenLayers 3 的核心部件是Map（_ol.Map_）。它被呈现到对象_target_容器（例如：包含在地图的网页上的_div_元素）。所有地图的属性可以在构造时进行配置，或者通过使用_setter_方法，如_setTarget()_。
```
<div id="map" style="width:100%,height:400px"></div>
<script>
    var map = new ol.Map({target:'map'});
</script>
```

### View
_ol.View_负责地图的中心点，放大投影之类的设置。<br/>
一个_ol.View_实例包含投影_projection_，该投影决定中心点_center_的坐标系以及分辨率的单位，如果没有指定（如下面的代码段），默认的投影是球墨卡托（EPSG:3857），以米为地图单位。<br/>
放大_zoom_选项是一种方便的方式来指定地图的分辨率，可用的缩放级别由_maxZoom_（默认值为28）、_zoomFactor_（默认值为2）、_maxResolution_（默认由投影在256*256像素瓦片计算）决定。起始于缩放级别0，以每像素_maxResolution _的单位为分辨率，后续的缩放级别是通过_zoomFactor_区分之前的缩放级别的分辨率来计算的，直到缩放级别达到 _maxZoom _。<br/>
```
map.setView(new ol.View({
     center: [0, 0],
     zoom: 2
})); 
```

### Source
OpenLayers 3使用_ol.source.Source_子类获取远程数据图层，包含免费的和商业的地图 瓦片服务，如OpenStreetMap、Bing、OGC资源（WMS或WMTS）、矢量数据（GeoJSON格式、KML格式…）等。
```
var osmSource = new ol.source.OSM(); 
```

### Layer 
一个图层是资源中数据的可视化显示，OpenLayers 3包含三种基本图层类型：_ol.layer.Tile_、_ol.layer.Image _和 _ol.layer.Vector_。<br/>
**_ol.layer.Tile_**用于显示瓦片资源，这些瓦片提供了预渲染，并且由特定分别率的缩放级别组织的瓦片图片网格组成。   
**_ol.layer.Image_**用于显示支持渲染服务的图片，这些图片可用于任意范围和分辨率。    
**_ol.layer.Vector_**用于显示在客户端渲染的矢量数据。