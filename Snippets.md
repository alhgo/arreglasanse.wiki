# Snippets
De nuevo inspirado en el framework Kirby (https://getkirby.com/docs/templates/snippets) se ha creado una función que permite ordenar el código a partir de snippets.

Para ello, se debe crear un archivo en la carpeta "includes/snippets" y llamarlo utilizando la función "snippet":

Archivo "includes/snippet/header.php":

```
<!doctype html>
<html>
<head>
<meta charset="utf-8">
<title>Título de la página</title>
</head>
```
Lo incrustamos en nuestra página:

`snippet("header.php");`

## Pasando variables 
Podemos crear snippets con variables, y pasárselas mediante el segundo argumento de la función en forma de array:

`snippet("header.php",['titulo' => 'Hola mundo']);`

```
<!doctype html>
<html>
<head>
<meta charset="utf-8">
<title><?= $titulo ?></title>
</head>
```
## Return
Si no queremos que muestre el código del snippet, sino sencillamente asignarlo a una variable, deberemos pasar el tercer parámetro buleano de la función como "true";

`$texto = snippet("header.ptp",array(),true);`