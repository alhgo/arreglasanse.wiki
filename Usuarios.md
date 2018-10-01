# Usuarios
Hay toda una clase dedicada a la gestión de usuarios. Aquí se describen sus funciones principales.

## Declarar la clase
Podemos declararla en cualquier momento. Si el usuario está logeado, devolverá todos sus datos en un array dentro de la propiedad "user_data". Ejemplo:

```
$user = new Users;
if($user->logged){ 
   echo $user->user_data['username'];
}
```
El atributo "user_data" devuelve un array con todos los datos del usuario:

```
Array
(
    [id_user] => 1
    [fb_token] => TokenDeFirebase
    [admin] => 1 //1 para administrador 0 para usuario normal
    [time_confirmed] => 0 //timedate de la confirmación
    [name] => Álvaro Holguera
    [username] => alhgo
    [birth] => 0 //año de nacimiento
    [avatar] => 
    [password] => 3377437e35aa5c8574fa04f33ce23e10
    [password_recall] => 
    [email] => correo@delusuario.com
    [descr] => Administrador del sitio
    [ident] => 
    [send_mail_com] => 0
    [last_logged] => 
    [cats_notice] => array()
)
```
Entre los datos devuelve el valor "cats_notice" en forma de array con todas las categorías que el usuario ha marcado para recibir avisos en caso de que se añada una nueva marca.
## Gestión de errores de la clase
Las funciones que insertan, actualizan o borran usuarios lanzan excepciones en caso de que se produzca un error. 

Estos errores están en formato de código numérico que mediante la función getErrorCode se puede definir mediante un título (title) y un texto (text).

Ejemplo de la llamada a la función que inserta un usuario temporal (pasando los datos en un array llamado $data) y obtiene el título del error a partir del código recibido en la excepción:

```
try {
	$user->userInsertTemp($data);
}
catch(Exception $e) {
	$error_code = $e->getMessage();
  	$title = $user->getErrorCode($error_code);
	echo 'Message: ' . $title['title'];
}
```