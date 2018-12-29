La aplicación se basa en la API de Google Maps, para lo cual es necesario adquirir una [Clave de desarrollador](https://developers.google.com/maps/documentation/javascript/get-api-key?hl=es-419) válida.

Toda la información, tanto los datos del mapa, como las marcas a insertar y sus categorías, se construye a través de la clase independiente "map" incluida en el archivo "includes/libs/map.php" y muestra los resultados en el archivo JSON "includes/mapJson.php", el cuál es leído desde la librería javascript "js/map.js"

## Datos de configuración del mapa

Los datos principales, como la ubicación inicial del mapa, la clave de desarrollador, el nivel de zoom, etc. se configuran en el archivo de configuración del sitio

## Marcas
La clase MAP tiene un procedimiento que le devuelve todas las marcas.

`getMarks($map_config)`

Pero hay que darle un array con todas las opciones para obtenerlas, lo que permitirá no sólo ordenarlas sino también gestionar cuáles se muestran y cuáles no. Esos datos se obtienen mediante la clase USER si está logeado o bien del archivo de configuración correspondiente:
```
$user = new Users;
$map_config = array();
if($user->logged){ 
   $map_config = $user->user_data['marks_config'];
}
else
{
	$map_config = c::get('marks.config');
}
```

Los datos devueltos (y sus valores por defecto son) son:

* Order: orden de las markas ('time_updated')
* Order_type ('DESC')
* Hide: categorías a ocultar en un array (array vacío)
* Ant: antigüedad de las marcas (5 -> todas (def) / 4 -> 1 año / 3 -> 6 meses / 2 -> 3 meses / 1 -> 1 mes / 0 -> 1 semana)
* Solved: mostrar y ocultar las marcas resueltas ('show')


### Archivo JSON
Llamando al archivo "includes/mapJson.php" se obtiene un archivo en formato JSON con todas las marcas, en el orden correcto e indicando las que deben ser ocultas. Este archivo devuelve los datos de configuración del mapa, así como las categorías y las marcas siguiendo los criterios especificados. Estos datos serán usados para construir el mapa y la barra lateral del navegador. Ejemplo de archivo JSON devuelto:

```
{
    "config": {
        "apiKey": "APIKEYDELAMAPA",
        "lat": 40.554,
        "lng": -3.625,
        "zoom": 14
    },
    "cats": [
        {
            "id_cat": 5,
            "order": 2,
            "name": "Limpieza",
            "icon": "limpieza.png"
        },
        {
            "id_cat": 8,
            "order": 3,
            "name": "Parques y zonas verdes",
            "icon": "parques.png"
        },
        {
            "id_cat": 6,
            "order": 4,
            "name": "Sanidad y servicios",
            "icon": "servicios.png"
        },
        {
            "id_cat": 9,
            "order": 5,
            "name": "Movilidad, transporte y aparcamiento",
            "icon": "movilidad.png"
        },
        {
            "id_cat": 10,
            "order": 6,
            "name": "Ruido",
            "icon": "ruido.png"
        },
        {
            "id_cat": 12,
            "order": 7,
            "name": "Educaci\u00f3n y cultura",
            "icon": "cultura.png"
        },
        {
            "id_cat": 11,
            "order": 8,
            "name": "Deportes",
            "icon": "deportes.png"
        },
        {
            "id_cat": 7,
            "order": 9,
            "name": "Otros",
            "icon": "otros.png"
        }
    ],
    "marks_config": {
        "order": "time_updated",
        "order_type": "DESC",
        "hide": [],
        "ant": 4,
        "solved": "show"
    },
    "marks": [
        {
            "id_mark": 2,
            "id_usr": 1,
            "id_cat": 7,
            "lat": "40.56570",
            "lng": "-3.62330",
            "tit": "Segunda marca",
            "descr": "Esta es la segunda incidencia",
            "image": "default.jpg",
            "icon": "s-otros.png",
            "updated": 1535213406,
            "time_solved": 1351166313,
            "ant": 0,
            "agree": 1,
            "comments": 0,
            "hidden": false
        },
        {
            "id_mark": 1,
            "id_usr": 5,
            "id_cat": 6,
            "lat": "40.56500",
            "lng": "-3.62570",
            "tit": "Primera marca",
            "descr": "Esta es la descripci\u00f3n de la incidencia",
            "image": "default.jpg",
            "icon": "servicios.png",
            "updated": 1351166013,
            "time_solved": null,
            "ant": 2,
            "agree": 5,
            "comments": 2,
            "hidden": true
        }
    ]
}
```

Al llamarlo, se le pueden pasar parámetros como criterio de búsqueda, tipo de búsqueda (ASC ó DESC), antigüedad a mostrar, categorías a ocultar, etc. Ejemplo:

`http://arreglasanse.com/includes/mapJson.php?order=agree&order_type=DESC`

