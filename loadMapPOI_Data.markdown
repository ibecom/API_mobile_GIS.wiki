# Формат файла данных для загрузки данных POI

Данные о POI определяются в файле формата GeoJSON с коллекцией из одной или более Feature.

```
{
type: "FeatureCollection",
features: [
{},
{},
{},
{}
]
}
```

Каждая Feature определяет одну POI, ключ id может быть не уникальным.

```
{
type: "Feature",
id: "way/-35781",
properties: {},
geometry: {}
},
```

Ключ properties описывает собственно POI (в tags) и ее привязку к этажу (в relations). Параметр type: "way" является константой, значения id и meta могут быть произвольными.

```
properties: {
type: "way",
id: "-17919",
tags: {},
relations: [],
meta: { }
},
```

В параметре tags содержится вся атрибутивная информация о POI. Атрибут area: "yes" является константой, а fillColor, fillOpacity, labelAlign, lineColor, lineOpacity, lineWeight задают стиль отображения иконки POI. Значения category, model, name, screen используются для передачи дополнительной атрибутивной информации о POI из GIS движка в нативный код приложения при выборе (тап) POI на карте при интерактивной работе пользователя. Допустимо применение и других атрибутов на усмотрение составителя карт и разработчика мобильного приложения, например, description. В случае применения атрибута image GIS движок будет отображать указанный в его значении графический файл с точкой привязки, указанной в атрибуте anchor (по умолчанию 20,20), а атрибут size задает масштабирование исходного изображения в новый размер в пикселах (по умолчанию 40,40).

```
tags: {
area: "yes",
category: "Студия",
description: "The Cube",
image: "events.svg",
fillColor: "#29ABE2",
fillOpacity: "0",
labelAlign: "vertical",
lineColor: "#FFFFFF",
lineOpacity: "0",
lineWeight: "4",
model: "13",
name: "flacon_resource_economy_center",
size: "18,18",
anchor: "9,0",
screen: "27"
},
```

Привязка места расположения POI к этажу здания описывается в параметре reltags - в ключах type: "level" и соответствующем значении value. Значения role, rel могут быть любыми.

```
relations: [
{
role: "",
rel: "-17943",
reltags: {
type: "level",
value: "0"
}
}
],
```

При задании координат места расположения POI особенностью является то, что координаты записываются в файле не в метрах местной прямоугольной системы координат, а в градусах широты и долготы (датум WGS84) с учетом того, что точка X=0, Y=0 здания виртуально размещена в точке с широтой 0 и долготой 0 градусов, ось X ориентирована строго с запада на восток и ось Y ориентирована строго с юга на север. Данные преобразования легко выполняются в любом ГИС редакторе.

В данной реализации GIS движка понятие POI ("точки") расширено до "площадных" POI, то есть областей, определяемых зонами мониторинга. Потому геометрия и место расположение POI может быть задана или полигоном ("площадная" POI)

```
geometry: {
type: "Polygon",
coordinates: [
[
[
0.00076829982,
0.00050563012
],
[
0.0008515164,
0.00050558134
],
[
0.00085186143,
0.00058873374
],
[
0.00076864485,
0.00058878252
],
[
0.00076829982,
0.00050563012
]
]
]
}
```

или точкой

```
geometry: {
type: "Point",
coordinates: [
0.00044285224,
-0.00079862091
]
}
```

### Полный пример файла данных

```
{
type: "FeatureCollection",
features: [
{
type: "Feature",
id: "way/-17919",
properties: {
type: "way",
id: "-17919",
tags: {
area: "yes",
category: "Студия",
fillColor: "#29ABE2",
fillOpacity: "0",
labelAlign: "vertical",
lineColor: "#FFFFFF",
lineOpacity: "0",
lineWeight: "4",
model: "13",
name: "flacon_resource_economy_center",
screen: "27"
},
relations: [
{
role: "",
rel: "-17943",
reltags: {
type: "level",
value: "0"
}
}
],
meta: { }
},
geometry: {
type: "Polygon",
coordinates: [
[
[
0.00076829982,
0.00050563012
],
[
0.0008515164,
0.00050558134
],
[
0.00085186143,
0.00058873374
],
[
0.00076864485,
0.00058878252
],
[
0.00076829982,
0.00050563012
]
]
]
}
},
{
type: "Feature",
id: "way/-17917",
properties: {
type: "way",
id: "-17917",
tags: {
area: "yes",
category: "Площадка",
fillColor: "#8CC63F",
fillOpacity: "0",
lineColor: "#FFFFFF",
lineOpacity: "0",
lineWeight: "4",
model: "7",
name: "flacon_market",
screen: "27",
zone_id: "9"
},
relations: [
{
role: "",
rel: "-17943",
reltags: {
type: "level",
value: "0"
}
}
],
meta: { }
},
geometry: {
type: "Polygon",
coordinates: [
[
[
0.00032659602,
0.00011443737
],
[
0.00000477866,
0.00011597967
],
[
0.00000477154,
0.00000416397
],
[
0.00010422673,
0.00000416397
],
[
0.00010410418,
-0.0000619692
],
[
0.00004597284,
-0.00006155125
],
[
0.00004618946,
-0.00010758401
],
[
0.00010382036,
-0.00010811328
],
[
0.00010384979,
-0.00025436733
],
[
0.00036143297,
-0.00025519682
],
[
0.00036109767,
0.00006282077
],
[
0.00032689487,
0.00006278681
],
[
0.00032659602,
0.00011443737
]
]
]
}
},
{
type: "Feature",
id: "node/-17913",
properties: {
type: "node",
id: "-17913",
tags: {
category: "Пространство мероприятий",
description: "The Cube",
image: "events.svg",
model: "9",
name: "the_cube",
screen: "27"
},
relations: [
{
role: "",
rel: "-17943",
reltags: {
type: "level",
value: "0"
}
}
],
meta: { }
},
geometry: {
type: "Point",
coordinates: [
0.00044285224,
-0.00079862091
]
}
},
{
type: "Feature",
id: "node/-17911",
properties: {
type: "node",
id: "-17911",
tags: {
anchor: "0,9",
description: "Вход",
image: "enter_right.svg",
name: "Вход справа маленький",
size: "18,18"
},
relations: [
{
role: "",
rel: "-17943",
reltags: {
type: "level",
value: "0"
}
}
],
meta: { }
},
geometry: {
type: "Point",
coordinates: [
-0.00017281302,
-0.00004521165
]
}
},
]
}
```
