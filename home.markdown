# Описание интерфейсных функций карты

## onTerminalPositionChange(x, y, l : Number, ignoreApproximation: Boolean)

Перемещает маркер пользовательского терминала в заданые координаты.

`x` - координата терминала по горизонтали *

`y` - координата терминала по вертикали *

`l` - этаж, на котором находится терминал

`ignoreApproximation` - использовать апроксимацию координат терминала относительно возможных маршрутов или нет. Аргумент является необезательным.

[*] - координаты указываются в метрах

## removeTerminal()

Метод удаляет маркер пользовательского терминала с карты.

## loadMapCanvas(Canvas: JSON, POI: JSON)

Загрузка слоя картографической подложки с поэтажным планом. Может также одновременно инициализировать слой содержащий POI. Параметры `Canvas` и `POI` передаются в формате GeoJSON. Форматы файлов данных описаны на соответствующих страницах [loadMapCanvas_Data](loadMapCanvas_Data) и [loadMapPOI_Data](loadMapPOI_Data)

## addMapCanvas(Canvas: JSON)

Добавление данных картографической подложки. Метод используется, если информация по этажам помещения хранится в нескольких источниках. Параметр `Canvas` передаются в формате GeoJSON. 

## clearMapCanvas()

Очистка картографической подложки. Функция вызывается без параметров.

## loadMapPOI(POI: JSON)

Загрузка слоя POI. `POI` передаются в формате GeoJSON.

## clearPOILayer()

Очистка слоя POI. Метод вызывается без параметров.

## loadTechLayer(TechLayer: JSON)

Загрузка данных слоя содержащего служебные данные. `TechLayer` передаются в формате GeoJSON.

## clearTechLayer()

Очистка технического слоя. Метод вызывается без параметров.

## loadRoutes(routes: JSON)

Загрузка данных маршрутного графа.

`routes` - содержит JSON описывающий маршрутный граф. Формат данных описан на [соответствующей странице loadRoutes_Data](loadRoutes_Data)

## higlightRoutes(Routes: JSON)

Загрузка слоя содержащего все возможные маршруты. `Routes` передаются в формате GeoJSON. Метод служит для отладки при отрисовки возможных маршрутов.

## clearRouteLayer()

Очистка слоя с визуализацией маршрутов. Метод вызывается без параметров.

## setRouteStart(point: JSON)

Метод создаёт макркер обозначающий начало маршрута. Координаты точки задаются в формате:

```
{
    x: Number,
    y: Number,
    l: Number
}
```

## setRouteEnd(point: JSON)

Метод создаёт макркер обозначающий конец маршрута. Координаты точки задаются в формате:

```
{
    x: Number,
    y: Number,
    l: Number
}
```

## higlightPOI(poi_id: String, style: JSON, unhighlight_previous: Boolean)
 
Подсвечивает заданный по `poi_id` POI стилем переданным в `style`. В случае если передан параметр `unhighlight_previous` происходит снятие подсветки с ранее выделенного POI.

`poi_id` - идентификатор POI 
`style` - объект описывающий стиль POI
`unhighlight_previous` - нужно ли отменить подсветку ранее подсвеченного POI 

Пример вызова функции с указанием стиля:
```
higlightPOI(2, {
    weight: 0.5,
    color: '#0072C6',
    dashArray: '15,20',
    fillColor: '#E83E59',
    fillOpacity: 0.2
}, true);
```

## findRoute(startPoint: JSON, endPoint: JSON)

Выбирает кратчайший маршрут между `startPoint` и `endPoint` по графу загруженному ранее через функцию `loadRoutes`.
Псоле отработки метода происходит центрирование карты на конечную точку маршрута.

Формат объектов `startPoint` и `endPoint`:
```
{
    x: Number,
    y: Number,
    l: Number
}
```

## findRouteFromCurrentPosition(endPoint: JSON)

Выбирает кратчайший маршрут от текущей позиции терминала в требуемую точку `endPoint` по графу загруженному ранее через функцию `loadRoutes`.

Фомат объекта `endPoint`:
```
{
  x: Number,
  y: Number,
  l: Number
}
```

## setCenter(centerPoint : JSON)

Центрирование текущего центра карты на заданную точку `centerPoint`.
Формат объекта `centerPoint`:
```
{
 x: Number,
 y: Number,
 l: Number
}
```

# Взаимодействие карты с мобильным приложением

## Взаимодействие с приложением Android

На стороне Android-приложения реализуеся следующий класс:

```
public class JavascriptInterfaceActivity extends Activity {

    WebView wv;

    JavaScriptInterface JSInterface;

    @Override
    public void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);
        setContentView(R.layout.main);
        wv = (WebView)findViewById(R.id.webView1);

        wv.getSettings().setJavaScriptEnabled(true);

        JSInterface = new JavaScriptInterface(this);
        wv.addJavascriptInterface(JSInterface, "JSInterface");

        wv.loadUrl("file:///android_asset/map/index.html");

    }


    public class JavaScriptInterface {
        Context mContext;

        /** Instantiate the interface and set the context */
        JavaScriptInterface(Context c) {
            mContext = c;
        }

        public void mapClick()
        {
            Intent i = new Intent(JavascriptInterfaceActivity.this, nextActivity.class);
            startActivity(i);
            finish();
        }
    }
}

```

Нас стороне webview, содержащий карту, при клике\тапе происходит вызов метода JSInterface.mapClick(pointINFO: JSON), который передаёт объект pointINFO в приложение.
Объект pointINFO содержит информацию о объекте на которм был совершён клик\тап.

При возникновении события смены этажа на карте, происходит вызов JSInterface.setFloor(levelLabel: String), где  levelLabel - строковое обозначение этажа (например "Парковка").