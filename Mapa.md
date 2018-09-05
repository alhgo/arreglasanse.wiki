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
* Ant: antigüedad de las marcas (5 -> todas)
* Solved: mostrar y ocultar las marcas resueltas ('show')


### Archivo JSON
Llamando al archivo "includes/mapJson.php" se obtiene un archivo en formato JSON con todas las marcas, en el orden correcto e indicando las que deben ser ocultas.

