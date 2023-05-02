# Envio de correos utilizando AWS SES

## Ejecución del script
1. Antes de ejecutar el script debe asegurarse de tener **node.js**
2. Realizar **npm install**
3. Ejecutar **npm run sendMail --** con los siguientes parametros separados por espacios:
    * --username=**UserNameDelUsuario**
    * --password=**NuevaContraseñaTemporalDelUsuario**
>**Nota:** Para ejecutar el envio de correos es necesario tener en consideración que el usuario al que se desea resetear su contraseña y que para se le pueda enviar un mensaje a su correo, el mismo debe de estar en la BD. Si al usuario que se desea cambiar su password no tiene un correo, el job tirará un error.


# Envio de correos customizados
Si se desea enviar un correo utilizando AWS SES utilizando la función de envio de correo se debe:
    - Setear las variables de entorno en el .env
    - Llamar a la función send_email de ses_sendmail.js la cual necesita recibir como parametros, el email del usuario a quien se desea enviar el correo, y el correo que se desea enviar, el cual deberá ser un string.
El manejo de errores es necesario para poder saber si el correo es o no enviado.