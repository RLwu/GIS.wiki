### 安装

该库已经发布到npmjs上，所以安装非常简单。
```
npm install leaflet.marker.highlight --save
```

### 原理

突出marker的原理非常简单，在marker附近突出动态显示放大的圆形。只需将一个新的div插入到marker的底下，用css3实现marker的高亮特效。

整个使用的过程分为两种情况，一种是临时高亮显示，另一种是永久高亮显示。

### 临时高亮显示

在鼠标移动到marker上时显示。

### 永久高亮显示

在初始化时，固定显示marker的位置，设置highlight的属性。
```
var marker1 = L.marker([51.5, -0.09], {highlight: true}).addTo(map);
```

或者你也可以不在初始化的情况下设置，通过enableHighlight去设置其永久高亮特效，或者通过disableHighlight去取消高亮特效。

```
marker1.enableHighlight();
```
```
marker1.disableHighlight();
```

### 例子

[DEMO](https://brandonxiang.github.io/leaflet.marker.highlight/examples/)

### License

License [MIT](https://github.com/brandonxiang/leaflet.marker.highlight/blob/master/LICENSE)，欢迎来fork和contribute。
