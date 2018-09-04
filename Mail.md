# PHP Mailer
Para enviar correos desde la herramienta se usa la librería PHPMailer (https://github.com/PHPMailer/PHPMailer)

Aunque las posibilidades de esta librería son grandes, de momento sólo se usa para enviar correos en formato HTML

## Construir el cuerpo del correo

Para enviar correos en formato HTML y un diseño aparente, se ha cogido como referencia esta librería básica:https://github.com/leemunroe/responsive-html-email-template

Además se ha creado la clase **mailBody** que básicamente coge el código HTML incluido en la página "includes/templates/mail_html_basic.html" y sustituye ciertos textos por los contenidos que se pasan al construir la clase:

- bodyHTML -> el resultado final, incluyendo todo el código HTML
- bodyPreheader -> texto invisible que algunos clientes de correo mostrarán como previo
- bodyContent -> el contenido del correo en formato html

### Botones
Adicionalmente se ha creado una función para incrustar botones en el contenido del correo, con un texto concreto y enlazados a una url determinada.

# Ejemplo de uso:
Aquí se muestra como construir el cuerpo del correo y enviarlo

```
//Declaramos las clases	
$mail = new PHPMailer(true);
$body = new mailBody; 
//Construimos el texto de previo para algunos clientes
$body->bodyPreheader = "Texto que mostrarán algunos clientes de correo como Preview";
//Construimos el cuerpo, que incluye párrafos y un botón
$body->bodyContent = "
		<p>Párrafo 1</p>
		" . $body->bodyButton("http://laultimapregunta.com","Texto del botón") . "
		<p>Párrafo 2</p>";
$body->getBodyHTML();
	
//Datos del correo
$mail->setFrom(c::get('mail.from'), c::get('mail.fromName'));
$mail->addAddress('destinatario@laultimapregunta.com','Nombre del destinatario');
$mail->Subject  = 'Asunto del correo';
$mail->isHTML(true); //Indicamos que es un correo HTML
$mail->CharSet = 'UTF-8'; //Convertimos los caracteres a UTF8
$mail->Body = $body->bodyHTML; //Insertamos el cuerpo construido previamente
//Enviamos el correo y comprobamos que se ha mandado correctamente	
if(!$mail->send()) {
  echo 'Message was not sent.';
  echo 'Mailer error: ' . $mail->ErrorInfo;
} else {
  echo 'Message has been sent.';
}
```



