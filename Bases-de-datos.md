# MySQL
La principal base de datos que usa es MySQL.

Se ha implementado la librería de https://github.com/ThingEngineer/PHP-MySQLi-Database-Class

## Conectar con la base de datos
Usamos la clase "C" para obtener los datos de configuración

```
$db = new MysqliDb (Array (
                'host' => c::get('db.host'),
                'username' => c::get('db.username'), 
                'password' => c::get('db.password'),
                'db'=> c::get('db.database'),
                'port' => 3306,
                'prefix' => '',
                'charset' => 'utf8'));
```
**Insertar un registro**
```
$data = Array ("login" => "admin",
               "firstName" => "John",
               "lastName" => 'Doe'
);
$id = $db->insert ('users', $data);
if($id)
    echo 'user was created. Id=' . $id;
```
**Actualizar un registro**
```
$data = Array (
	'firstName' => 'Bobby',
	'lastName' => 'Tables',
	'editCount' => $db->inc(2),
	// editCount = editCount + 2;
	'active' => $db->not()
	// active = !active;
);
$db->where ('id', 1);
if ($db->update ('users', $data))
    echo $db->count . ' records were updated';
else
    echo 'update failed: ' . $db->getLastError();
```

**Obtener los datos de un registro**

```
$db->where ("id_user", $id);
$user = $db->getOne ("users");
```

**Obtener todos los registros o solo 10**

```
$users = $db->get('users');
$users = $db->get('users', 10);
```

# FIREBASE

Este portal utiliza la Base de Datos en tiempo real [Firebase](https://www.firebase.com/), aunque en principio solo para los avisos a través de la aplicación móvil.

Para inicializarla:

[https://firebase.google.com/docs/web/setup](https://firebase.google.com/docs/web/setup)

Una vez hemos incluido el código que inicializa la APP, podemos crear en cualquier momento la referencia a la base de datos (o a cualquier de sus apuntes). Ejemplo de llamada a un apunte de evento a partir de su token:

`var eventRef = firebase.database().ref('events/<?php echo $token ?>');`

Tutoriales de uso de Firebase:

[https://www.firebase.com/docs/web/guide/](https://www.firebase.com/docs/web/guide/)


## Ejemplo de uso de Firebase (javascript)

### Autenticarse

Firebase permite múltiples modos para que los usuarios se [autentiquen](https://firebase.google.com/docs/auth/?hl=es-419) mediante aplicaciones de terceros (facebook, google, git-hub, etc.). Pero para una página como esta que tiene su propio sistema de gestión de usuarios, debemos crear un token personalizado y logearnos con él en firebase:

https://firebase.google.com/docs/auth/web/custom-auth?hl=es-419

Para ello debemos generar un token válido a partir del ID de firebase, el cual se generó al insertar el usuario y quedó almacenado en nuestra base de datos. A partir de él, podremos logearnos utilizando la función "_signInWithCustomToken_" y recuperar ese ID para actualizar los datos.

### Crear un token para Firbase

Usando la librería PHP y la clase _createCustomToken_, podemos generar un token válido que usaremos para loegearnos:

```
$user = new users;

//Firebase
use Kreait\Firebase\Factory;
use Kreait\Firebase\ServiceAccount;

$serviceAccount = ServiceAccount::fromJsonFile(__DIR__.'/includes/' . c::get('fb.jsonFile'));

$firebase = (new Factory)
			->withServiceAccount($serviceAccount)
			->withDatabaseUri(c::get('fb.url'))
			->create();

//OBtenemos un Token válido para autenticarse a partir del ID generado en firebase
$uid = $user->user_data['fb_token'];
$customToken = $firebase->getAuth()->createCustomToken($uid);
```
### Autenticarse en Firebase

Usaremos el sistema de autenticación de Firebase a partir del token generado:

```
         // Initialize Firebase
	  var config = {
		apiKey: "<?= c::get('fb.apiKey') ?>",
		authDomain: "<?= c::get('fb.authDomain') ?>",
		databaseURL: "<?= c::get('fb.databaseURL') ?>",
		projectId: "<?= c::get('fb.projectId') ?>",
		storageBucket: "<?= c::get('fb.storageBucket') ?>",
		messagingSenderId: "<?= c::get('fb.messagingSenderId') ?>"
	  };
	  firebase.initializeApp(config);
		
	  //Auth 
	  firebase.auth().signInWithCustomToken('<?= $customToken ?>').catch(function(error) {
	  // Handle Errors here.
	  var errorCode = error.code;
	  var errorMessage = error.message;
	  // ...
	});
```
Podemos lanzar un evento siempre que el estado de autenicación cambie:

```
      firebase.auth().onAuthStateChanged(function(user) {
	  if (user) {
		// User is signed in.
		console.log('logeado en firebase');
	  } else {
		alert('Se ha producido un error al logear el usuario en la base de datos.')
	  }
	  // ...
	});
```

A través del objeto User de Fireabase podemos recuperar el uid, que es igual al ID del apunte en la base de datos, lo que nos permite acceder a esa referencia sin hacerlo público:

```
var user = firebase.auth().currentUser;
if (user != null) {
     uid = user.uid; 
}
```

### Reglas de uso de Firebase

Para asegurarnos de que solo los usuarios leen y escriben en su referencia de firebase, se actualizan las reglas de la base de datos:

https://firebase.google.com/docs/database/security/user-security?hl=es-419

Ejemplo:
```
{
  "rules": {
    "users": {
      "$user_id": {
        ".read": "$user_id === auth.uid",
        ".write": "$user_id === auth.uid"
      }
    }
  }
}
```

### Leer y escribir datos

**Escribir un apunte**

Escribir un dato en una referencia específica (por ejemplo una configuración sobre la visualización de las marcas):

`firebase.database().ref('users/' + uid + '/marks_config/order').set('nuevo valor');`


**Leer una referencia y mostrar todos los apuntes**

```
var eventRef = firebase.database().ref('users/' + uid + '/avisos');
eventRef.on('child_added', function (snapshot) {
var fb_token = snapshot.key //Token del apunte leído
var params = snapshot.val(); //Valores del apunte, por ejemplo var texto= params.texto;
  });
```

**Insertar registro**

Insertar un nuevo registro generando un "token" único (por ejemplo una consulta de un evento), creando siempre primero una referencia a la base de datos:

```
var eventRef = firebase.database().ref('users/' + uid + '/avisos');
var newPostRef = eventRef.push();
newPostRef.set({
  from: from_name,
  email: from_mail,
  message: message						

});
```

## Librería PHP
Para poder acceder a la base de datos Firebase desde PHP se utiliza el SDK para PHP:

https://firebase-php.readthedocs.io/en/latest/

Requiere PHP 7 o superior y la extensión [mbstring](http://php.net/manual/en/book.mbstring.php) instalada.

NOTA: para que funcione localmente, ha sido necesario descargar y ubicar en el archivo PHP.ini el archivo de certificados, tal y como se explica en https://firebase-php.readthedocs.io/en/latest/troubleshooting.html 

### Ejemplo de uso
Primero se inicia la base de datos utilizando el archivo de configuración descargado en formato json y la URL de la base de datos, todo ello configurado en el archivo de configuración:

```
use Kreait\Firebase\Factory;
use Kreait\Firebase\ServiceAccount;

$serviceAccount = ServiceAccount::fromJsonFile(__DIR__.'/includes/' . c::get('fb.jsonFile'));

$firebase = (new Factory)
    ->withServiceAccount($serviceAccount)
    ->withDatabaseUri(c::get('fb.url'))
    ->create();

$database = $firebase->getDatabase();
```
Una vez iniciada, podemos hacer cualquier operación. Por ejemplo:

**Obtener el registro de una ubicación predeterminada:**

```
$reference = $database->getReference('path/to/child/location');
$value = $reference->getValue();
print_r($value);
```

**Insertar un registro y obtener el ID:**

```
$newPost = $database
    ->getReference('blog/posts')
    ->push([
        'title' => 'Título: ' . time(),
        'body' => 'Hola mundo.'
    ]);

$key = $newPost->getKey();
```


## Autenticación

Firebase tiene varios sistemas de autenticación para evitar que personas no autorizadas lean y/o escriban en la base de datos.

Aunque soporta sistemas de logeo mediante terceros (google, facebook, etc.), para las APIs de la plataforma se debe usar el sistema mediante contraseña:

[https://firebase.google.com/docs/auth/web/password-auth](https://firebase.google.com/docs/auth/web/password-auth)

Una vez logeado, podemos obtener sus datos o administrarlo:

[https://firebase.google.com/docs/auth/web/manage-users](https://firebase.google.com/docs/auth/web/manage-users)

En la consola de Firebase se creará un usuario administrador que será el único autorizado a escribir en ciertas partes de la base de datos. Ese usuario, identificado por un correo y una contraseña para su logeo, tendrá un UID que le identifique en las reglas de la base de datos.

Existe un usuario creado que tiene acceso de escritura a toda la base de datos, que es el que se logea al entrar en el Panel de Administración. Sus datos están almacenados en el archivo de configuración y corresponden a los datos proporcionados por Firebase (sus claves y tokens).

Por otro lado, para la lectura y escritura en tiempo real, el Panel de Control siempre se logea con el usuario que tiene ID: SLD7PZ26pmVioiacms4h66BH1gr2. De esta forma podemos crear reglas específicas para él. Ejemplo:

> "live_channels": {
>         ".read": true,
>         ".write" : "auth.uid == 'SLD7PZ26pmVioiacms4h66BH1gr2'" 
>       },



Esos datos también son los que utiliza la librería PHP de firebase para conectarse (permitiendo usarse en cualquier script php de la página)

Por otro lado, para asegurarnos que solo los usuarios logeados pueden escribir en su correspondiente sección de la página (ej.- users/[token de usuario]/stats), se ha creado una regla que da acceso de lectura y escritura al usuario logeado con su token (además del administrador):



Más info sobre reglas en:

[https://firebase.google.com/docs/reference/security/database/](https://firebase.google.com/docs/reference/security/database/)