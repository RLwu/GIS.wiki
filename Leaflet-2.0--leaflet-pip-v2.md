### 简单插件编写leaflet-pip-v2
> github源码：<br/>
> leaflet-pip-v2: [https://github.com/brandonxiang/leaflet-pip-v2](https://github.com/brandonxiang/leaflet-pip-v2)<br/>
> leaflet-pip:[https://github.com/mapbox/leaflet-pip](https://github.com/mapbox/leaflet-pip)

在学习了leaflet之后，你可能会注意到它的[插件](http://leafletjs.com/plugins.html)，生态丰富，实用有效。当然，你也可以写一些满足自己需求的插件。相对而言，这有点难度。

而leaflet的插件而言，我将其分为两大类：

* 自成一类的数据处理型
* L.extend的继承扩展型 [Leaflet 3.0](Leaflet 3.0)

### demo

* leaflet-pip
![leaflet-pip](https://raw.githubusercontent.com/RLwu/Vue-leaflet/master/images/leaflet-pip.png)

* leaflet-pip-v2
![leaflet-pip-v2](https://raw.githubusercontent.com/RLwu/Vue-leaflet/master/images/leaflet-pip-v2.png)

不难看出，leaflet-pip的本意是通过点选择面，与点产生包含关系的多边形被选择，将其设置为红色。

而leaflet-pip-v2的想法是通过面去选择点，与面积相交的点被选择，将其设置成半透明。

### 原理

本插件的目标是去完成一个找出点与面包含关系的查询，即Point in Polygon(pip)。当然，方法很多，你可以使用空间查询，那可以是后端技术利用空间数据库。方法可以参考substack/point-in-polygon以及maxogden/geojson-js-utils，而mapbox/leaflet-pip则是利用过这两个库。

原理都是PNPOLY。原理大概是将多边形分成多个三角形，判断点是否在三角形内。而凸三角形或凹三角形可能影响判断点是否在多边形。


