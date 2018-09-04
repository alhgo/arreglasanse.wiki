He diseñado mi primer "amago" de framework, inspirado en gran parte en https://getkirby.com/. Espero ir mejorándolo con el tiempo. De momento estas son sus principales funcionalidades:

# Configuración
Los datos del sitio son almacenados en el archivo "includes/config.php" mediante el método "get" de la clase "c":

`c::set('nombre_del_parametro','valor');`

Para recuperarlos en cualquier momento se utiliza el método get (al que se le puede pasar un valor por defecto):

`c::get('nombre_del_parametro','valor por defecto');`

## Configuración multidominio
Se pueden crear varios archivos de configuración para que se apliquen dependiendo del servidor en el que está corriendo la página.

Por defecto, todos los parámetros del archivo "config.php" se aplican, pero si queremos aplicar unos nuevos que solo se apliquen por ejemplo en "localhost", deberemos crear un archivo llamado "/includes/config.localhost.php".

Igualmente, podemos crear un archivo con nuestro dominio, de forma que los datos de configuración sólo se aplicarán cuando la página esté subida a ese dominio (sobreescribiendo los datos iniciales si están duplicados). Ejemplo: "/includes/config.midominio.com.php"

## Site

Los parámetros básicos del sitio son llamados de forma automática en el objeto $site. De esta forma podemos recuperarlos siempre que queramos. Los datos disponibles son:

- $site->title;
- $site->url;
- $site->descr;

Ejemplo de uso:

`<title><?php echo $site->title ?></title>`

## Librerías
Todos los archivos php que se incluyan en la carpeta "includes/libs" automáticamente serán incorporadas al framework.

Si queremos que una librería en concreto no se aplique, es suficiente con poner un guion bajo al comienzo del nombre (ej.- "_libreriaAnulada.php"

Se ha añadido la librería del SDK para PHP de Firebase, obtenida mediante composer, pero cambiando los nombres y redirigiendo los include para que toda la librería se encuentre en "firebasePHP.php" y en la subcarpeta "firebasePHP".

# Toolkit
La librería "core.php" contiene las principales funcionalidades de la página. Aquí se muestran algunas de ellas.

## Log
Existe un registro de error (includes/error_log.txt) al que podemos llamar para insertar una línea nueva mediante la clase y el método siguiente:

`log::putErrorLog("texto del error");`

Automáticamente añadirá la fecha y la hora en la que se ha producido el error.

## URL
Hay una clase dedicada a herramientas de manejo de páginas. Estas son algunas de sus funciones

### Go 
Redirige la página hacia la dirección que se especifique. Ejemplo:

`url::go('page.php');`

Por defecto entiende que la página es local del sitio, y por tanto le añadirá al comienzo la URL del sitio.
Si queremos que sea un domino externo, deberemos especificarlo en el segundo parámetro "local":

`url::go('http://google.es',false);`

