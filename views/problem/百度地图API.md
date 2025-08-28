### 百度地图API使用汇总

##### 1.  百度地图API 的new BMap.Autocomplete，第一次在input输入，内容为空

```
用途：用于下拉input框的地址搜索
```

![image-20250326143609418](/public/imgs/image-20250326143609418.png)

解决方案


![image-20250326144314276](/public/imgs/image-20250326144314276.png)

~~~ABAP
#注意：上方代码，会出现选择下拉选项时， myGeo.getPoint 经纬度匹配到错误点位问题 
~~~

![image-20250326152540140](/public/imgs/image-20250326152540140.png)

解决方法：使用search替换掉 myGeo.getPoint

##### 2.下载的geojson数据，和百度地图区域偏移

```js
使用 gcoord 进行坐标系转换
convertPoint(coordinates) {
            const [lng, lat] = coordinates;
            const bdCoordinates = gcoord.transform(
                [lng, lat],
                gcoord.WGS84,
                gcoord.BD09
            );
            return bdCoordinates;
},
```

##### 3.使用百度地图多边形绘图工具，完成以后没有拖拽修改，直接双击完成

#需要下载百度 DrawingManager.js文件到本地，对在原型方法上增加功能，不要忘记引入工具的css

功能案例写在了项目 vue3-ts-pinia 里