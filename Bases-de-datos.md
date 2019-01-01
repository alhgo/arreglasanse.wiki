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

Tal y como recomienda Firebase, es mejor incluir solo las funcionalidades que se van a usar, en este caso la app obligatoria, el uso de bases de datos y los métodos para autenticarse. Se añaden en el snippet header:

```
        <!--Firebase-->
	<script src="https://www.gstatic.com/firebasejs/5.4.0/firebase-app.js"></script>
	<script src="https://www.gstatic.com/firebasejs/5.4.0/firebase-auth.js"></script>
	<script src="https://www.gstatic.com/firebasejs/5.4.0/firebase-database.js"></script>
```
Ahora hay que inicializar la APP:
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
          console.log('APP Firebase inicializada');
```

Una vez inicializada, podemos crear en cualquier momento la referencia a la base de datos (o a cualquier de sus apuntes). Ejemplo de llamada a un usuario a partir de su token:

`var userRef = firebase.database().ref('users/<?= echo $user->user_data['fb_token'] ?>');`

Tutoriales de uso de Firebase:

[https://www.firebase.com/docs/web/guide/](https://www.firebase.com/docs/web/guide/)

### Archivo de configuración y Clave Secreta

Antes de comenzar, debemos crear unas claves válidas para nuestro proyecto:

https://console.firebase.google.com/project/_/settings/serviceaccounts/adminsdk?authuser=0

`Panel de Control de FB -> Configuración del proyecto -> Cuentas de servicio -> SDK de Firebase -> generar nueva clave`

Ir a "Generar una nueva clave privada" y descargar el archivo JSON con los datos. Ese es el archivo que se guardará en la carpeta "includes" con el nombre que indiquemos en el archivo de configuración (pueden ser diferentes dependiendo del dominio):

`c::set('fb.jsonFile','nombreDelArchivoDescargado.json');`

Esto debe acompañarse de la configuración de la clave secreta del proyecto: 

Console de Firebase -> Configuración del proyecto -> Cuentas de servicio -> Secretos de la Base de datos

Ese dato lo añadiremos al archivo de configuración también:

c::set('fb.token','CLAVESECRETA'); 

## Ejemplo de uso de Firebase (javascript)

### Autenticarse

Firebase permite múltiples modos para que los usuarios se [autentiquen](https://firebase.google.com/docs/auth/?hl=es-419) mediante aplicaciones de terceros (facebook, google, git-hub, etc.). Pero para una página como esta que tiene su propio sistema de gestión de usuarios, debemos crear un token personalizado y logearnos con él en firebase:

https://firebase.google.com/docs/auth/web/custom-auth?hl=es-419

Para ello debemos generar un token válido a partir del ID de firebase, el cual se generó al insertar el usuario y quedó almacenado en nuestra base de datos. A partir de él, podremos logearnos utilizando la función "_signInWithCustomToken_" y recuperar ese ID para actualizar los datos.

### Crear un token para Firebase

**NOTA:** este token se genera automáticamente mediante la clase USER y puede ser recuperado en cualquier momento mediante _$user->user_data['custom_token']_;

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

Usaremos el sistema de autenticación de Firebase a partir del token generado. Una vez logeado, actualizaremos su apunte en la base de datos par indicar cuándo se logeó por última vez.

#### Persistencia de la sesión

Las autenticaciones en FB están configuradas para durar hasta que el usuario se sale mediante _signOut_. Por ello, antes de crear la sesión, deberemos establecer que éstas duren solo hasta que el usuario cierre el navegador (SESSION), tal y como se establece en la documentación de FB:

https://firebase.google.com/docs/auth/web/auth-state-persistence?hl=es-419

Así que antes de abrir una nueva sesión, comprobaremos si el usuario está logeado:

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
		
	  <?php if($user->logged) : ?> 	
	
		//FB Auth. Si no está logeado, lo hacemos
		var user = firebase.auth().currentUser;
		firebase.auth().onAuthStateChanged(function(user) {
			if(user == null) {
			//Configuramos la persistencia para SESSION
			//https://firebase.google.com/docs/auth/web/auth-state-persistence?hl=es-419
			firebase.auth().setPersistence(firebase.auth.Auth.Persistence.SESSION)
		  .then(function() {
				console.log('Signed In FB');
				firebase.auth().signInWithCustomToken('<?= $user->user_data['custom_token'] ?>')
				.catch(function(error) {
				// Handle Errors here.
				var errorCode = error.code;
				var errorMessage = error.message;
				if(error)
				  {
					  alert(errorCode);
					  window.location.href = '<?= c::get('site.url') ?>/error.php?error=FirebaseUserLogin&add=errorCode:' + errorCode;
				  }
					});
				});
			}
			else{
				//Añadimos el apunte de logeo
				uid = user.uid; 
				var now = Math.floor(Date.now() / 1000);
				firebase.database().ref('users/' + uid + '/lastLogin').set(now);
				console.log('FB Last Login:' + ' ' + now);
			}
		});

		<?php endif ?>

```

### Logout

Al cerrar la sesión como usuario tiene que hacerlo también enFB. Por eso añadimos el siguiente código en el archivo "logout.php":

```
<script>
firebase.auth().signOut().then(function() {
  	  // Sign-out successful.
	  console.log('Signed Out');
	  //Redirigimos
	window.location.href = '<?= c::get('site.url') ?>';
	}).catch(function(error) {
  	  // An error happened.
	  console.error('Sign Out Error', error);
	});
</script>
```

Podemos lanzar un evento siempre que el estado de autenticación cambie:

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

Ejemplo que limita la lectura y escritura dentro de la instancia "users" (fuera de ella se mantienen los permisos totales, lo cual no es recomendable en cualquier caso):
```
{
  "rules": {
    "users": {
      "$user_id": {
        ".read": "$user_id === auth.uid",
        ".write": "$user_id === auth.uid"
      }
    },
    ".read": true,
    ".write": true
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

