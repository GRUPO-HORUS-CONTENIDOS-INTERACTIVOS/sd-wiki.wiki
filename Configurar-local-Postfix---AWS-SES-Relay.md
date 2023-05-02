# Configuración de Postfix en Ubuntu + AWS SES #
---
## Configuraciones en AWS ##
Antes de iniciar las configuraciones locales es necesario realizar pasos previos en AWS para obtener las credenciales de acceso al servidor de correo saliente y que el correo sea verificado para que no sea filtrado como SPAM.   

Estos pasos podrían ser emulados con servidores con IPs Públicas que no se encuentren dentro de listas negras para la salida de correos y servidores DNS con los registros correspondientes.  
En este caso, se utilizó AWS Route 53 y AWS SES.   

* [Verificación de identidad de correos en AWS](https://docs.aws.amazon.com/es_es/ses/latest/DeveloperGuide/verify-email-addresses.html).  
* [Autenticación de correos electrónicos en AWS](https://docs.aws.amazon.com/ses/latest/DeveloperGuide/send-email-authentication.html).  
* [Credenciales SMTP](https://docs.aws.amazon.com/es_es/ses/latest/DeveloperGuide/smtp-credentials.html).     

---
## Instalación de Postfix ##
```bash
sudo apt update
sudo apt install postfix -y
```

### Configuración de Postfix ###
```bash
sudo cp /usr/share/postfix/main.cf.debian /etc/postfix/main.cf
```


Reemplazar previamente el servidor de correo saliente que será utilizado (AWS SES u otro).   
```bash
sudo postconf -e "relayhost = [${NOMBRE_HOST_SERVIDOR_DE_CORREOS_SALIENTE}]:587" \
"smtp_sasl_auth_enable = yes" \
"smtp_sasl_security_options = noanonymous" \
"smtp_sasl_password_maps = hash:/etc/postfix/sasl_passwd" \
"smtp_use_tls = yes" \
"smtp_tls_security_level = encrypt" \
"smtp_tls_note_starttls_offer = yes" \
"inet_protocols = ipv4"
```

Configurar las credenciales del SMTP Server saliente (AWS SES u otros).  
**OBS:** Reemplazar con las credenciales obtenidas anteriormente.
```bash
sudo vim /etc/postfix/sasl_passwd
```
```bash
[${NOMBRE_HOST_SERVIDOR_DE_CORREOS_SALIENTE}]:587 ${USUARIO}:${CONTRASEÑA}
```
```bash
sudo postmap hash:/etc/postfix/sasl_passwd
sudo postconf -e 'smtp_tls_CAfile = /etc/ssl/certs/ca-certificates.crt'
```

Como las configuraciones se encuentran en **texto plano** resulta necesario protegerlas
```bash
sudo chown root:root /etc/postfix/sasl_passwd /etc/postfix/sasl_passwd.db
sudo chmod 0600 /etc/postfix/sasl_passwd /etc/postfix/sasl_passwd.db
```

Reiniciar el postfix para que tome las configuraciones.
```bash
sudo systemctl restart postfix
```

Configurar para que el servicio de postfix se inicie con el arranque del equipo.
```bash
sudo systemctl enable postfix
```

### Probar configuraciones ###
```bash
sendmail -f ${REMITENTE} ${DESTINATARIO}
From: ${NOMBRE_REAL_DEL_DESTINATARIO} <${REMITENTE}>
Subject: ${ASUNTO}                
${MENSAJE}
.
```