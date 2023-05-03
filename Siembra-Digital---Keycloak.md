# ¿Qué es Keycloak y porqué?
Keycloak es un IdP similar a Cognito que ofrece el servicio de autenticar usuarios a través de su propia base de datos o delegando a otro IdP o proveedor de identidad que use OAuth (como por ejemplo el login con Google).

Queremos usar Keycloak para proveer una alternativa a Cognito en los casos de que Siembra deba correr en una nube local y no se quiera depender de la nube de Amazon.

# Como levantar y configurar todo localmente

## Descargar e iniciar servidor

Hay dos formas de levantar Keycloak de manera local, una es a través de Docker y la otra es levantando la aplicación directamente con la JVM de Java.

### Opción 1: Descarga con docker

- Antes, asegurate de tener Docker bien instalado en tu PC

1. Ejecutá el siguiente comando para descargar la imagen de docker y levantarla
    `$ docker run -p 8280:8080 -e KEYCLOAK_ADMIN=admin -e KEYCLOAK_ADMIN_PASSWORD=admin quay.io/keycloak/keycloak:17.0.0 start-dev`
2. Visitá `http://localhost:8280` para acceder usando las credenciales de más arriba
    Para más información, seguí la guía de Keycloak para usar Docker

OBS: En esta opción se requieren configuraciones extras para hacer debug de SPIs

### Opción 2: Descarga directa y ejecución por línea de comando 
1. Descargar Keycloak de su página oficial [Download Keycloak 18.0.1](https://www.keycloak.org/archive/downloads-18.0.1.html). Elegir la versión *Keycloak, Distribution powered by Quarkus*. Este archivo contiene la aplicación lista para ser ejecutada, no hace falta un application server.
2. Extraer los contenidos de la carpeta
3. Utilizando una terminal de línea de comando navegar hasta la carpeta `bin` y ejecutar el siguiente comando:

    - (windows usando powershell) `> .\kc.bat start-dev --http-port=8180`
    - (windows usando cmd) `> kc.bat start-dev --http-port=8180`
    - (linux) `> ./kc.bat start-dev --http-port=8180`

4. Ir a `http://localhost:8180`, te va a pedir que crees una cuenta de admin. Creá la cuenta de admin e iniciá sesión.

## Configuración y puesta en marcha de Keycloak

1. Creá un nuevo realm. En la esquina superior izquierda, hacer click en "Master", add realm con el nombre: `sd-realm`

    ![ejemplo cuenta `sd-realm`](https://user-images.githubusercontent.com/130503134/235748564-b2349a29-3364-4064-a7c7-05064634d46d.png)

2. Creá un nuevo cliente, puede ser `sd-backend`
3. Configurá el cliente con las siguientes opciones:
    1. En el campo **Valid Redirect URIs** agregá las URLs donde van a estar corriendo tus aplicaciones localmente (tanto backend como front-end):
        - http://localhost:8080/*
        - http://localhost:3000/*
    > **Nota:** Es super importante agregar el `*` al final de cada URL.

    2. En el campo **Web Origins** agregá la URL: `+`
    3. Hacé click en `Save`.
    4. Hacé click en la pestaña `Mappers` y creá un nuevo mapper:
        - name: username (no es importante, puede ser otro nombre)
        - Mapper Type: User Property
        - Property: username (escribir literalmente username)
        - Token Claim Name: username (escribir literalmente username)
        - Claim JSON Type: String
        - Add to ID token: ON
        - Add to access token: ON
        - Add to userinfo: ON
     5. Hacé click en `Save`.
4. Creá un nuevo usuario, puede ser `user1`
![1704367759-add-user](https://user-images.githubusercontent.com/130503134/235749672-65a0833e-94b6-4e00-9162-c39c84fc4897.png)
5. Navegá al usuario, visitá la pestaña `Credentials` y creale una nueva contraseña. Asegurate que la opción **Temporary** está desmarcada.
6. Para probar que todo anda bien, podés intentar hacer login con este nuevo usuario utilizando postman haciendo este request:
```
POST http://localhost:8180/realms/<el-ream-que-creaste>/protocol/openid-connect/token
BODY {
    client_id: <el-client-que-creaste>
    username: user1
    password: user1
    grant_type: password
}
```

Este es un ejemplo del cURL con usuario Realm "sd-realm", usuario y password "user1"

```
curl --location --request POST 'http://localhost:8180/realms/sd-realm/protocol/openid-connect/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'client_id=sd-backend' \
--data-urlencode 'username=user1' \
--data-urlencode 'password=user1' \
--data-urlencode 'grant_type=password'
```
![1454607887-postman](https://user-images.githubusercontent.com/130503134/235749812-3bbdac20-86d5-4af6-8d37-ffa7c9cd5d1b.png)

## Configuración de sd-backend

Si todo lo anterior salió bien, entonces la configuración en sd-backend es bastante directa, sólo hace falta hacer un cambio:

```
spring.security.oauth2.resourceserver.jwt.issuer-uri=http://localhost:8180/realms/<el-realm-que-creaste>
```

Con ese cambio, se pueden utilizar los tokens generados en la sección anterior para interactuar directamente con `sd-backend`.

## Configuración de sd-ui

1. Hacer pull de la rama: `sd-mec` (O algún hijo de esta rama)
2. Modificar las siguientes variables del archivo `.env.development`
```
REACT_APP_AUTHORITY=<url_keycloak_realm>
REACT_APP_CLIENT_ID=<keycloak_client_id>
REACT_APP_REDIRECT_URI=<FE_URI>
```
3. Levantar de nuevo la aplicación con estos cambios.

```
VARIABLES DE ENTORNO:
REACT_APP_AUTHORITY=http://localhost:8180/realms/<url_keycloak_realm>/
Ejemplo <url_keycloak_realm> con usuario realm sd-realm
REACT_APP_AUTHORITY=http://localhost:8180/realms/sd-realm/

REACT_APP_CLIENT_ID=<keycloak_client_id>
Ejemplo <keycloak_client_id> con cliente sd-backend
REACT_APP_CLIENT_ID=sd-backend

REACT_APP_REDIRECT_URI=<FE_URI>
Ejemplo <FE_URI> con URI http://localhost:3000
REACT_APP_REDIRECT_URI=http://localhost:3000
```
## Como levantar SSO en local
1. Instalar proyecto [mec-mock-app](https://github.com/GRUPO-HORUS-CONTENIDOS-INTERACTIVOS/mec-mock-app)
2. Crear usuario en Keycloak que exista en el proyecto Mec mock. Ejemplo: MF111111 y que exista en la BD de CEDI
3. Clonar el repositorio [keycloak-custom-spis](https://github.com/GRUPO-HORUS-CONTENIDOS-INTERACTIVOS/keycloak-custom-spis)
4. Hacer un clean y package para generar el archivo `keycloak-sha1.jar`
5. Copiar el .jar en la carpeta `providers` de la instalación de Keycloak
6. Crear el Authentication Flow llamado `MEC FLOW`
7. Darle al boton `Add execution` elegir la opción `MEC SSO Authenticator`
8. Seleccionar como predeterminado el `MEC FLOW`
9. Levantar el keycloak con el siguiente comando:
    - (windows usando powershell) `> .\kc.bat start-dev --http-port=8180 --spi-authenticator-mec-sso-token-authenticator-mec-sso-server-url=http://localhost:3001/validate_token_capacitacion`
    - (windows usando cmd) `> kc.bat start-dev --http-port=8180 --spi-authenticator-mec-sso-token-authenticator-mec-sso-server-url=http://localhost:3001/validate_token_capacitacion`
    - (linux) `> .\kc.bat start-dev --http-port=8180 --spi-authenticator-mec-sso-token-authenticator-mec-sso-server-url=http://localhost:3001/validate_token_capacitacion`

OBS: Se puede hacer debugging agregando el parametro `--debug` e ingresando a IntelliJ e ingrsando ctrl + alt + F5 (Attach Process) y seleccionar el puerto de debugging de Keycloak (probablemente diga algo como QuarkusEntryPoint)
![3256948401-intellij-run-jest-from-file](https://user-images.githubusercontent.com/130503134/235750156-2b5977ed-ee69-4e92-b7e1-ee992e4fec07.png)

## Configuración del theme del login de Keycloak
Se dispone en un [repositorio](https://github.com/GRUPO-HORUS-CONTENIDOS-INTERACTIVOS/sd-keycloak-theme) con el tema para sd y las [configuraciones](https://docs.google.com/document/d/1SFDz3s4tOU80bkDDAa3SxAd7uT-OgWJ8/edit?usp=share_link&ouid=117442488920834058518&rtpof=true&sd=true) correspondientes.  

## Configuración de Keystore para certificados HTTPS

Fuente: https://stackoverflow.com/a/69579303/349326

En caso de hacer consultas a sitios HTTPS como parte de los flujos de auth, es necesario indicar a KeyCloak un archivo donde pueda encontrar los certificados publicos usados para el trafico con HTTP y SSL.

Los pasos a seguir son:
1. Crear un keystore de JAVA con el certificado público
2. Configurar KeyCloak para que lea del keystore
3. Reiniciar KeyCloak

A continuación, los pasos en detalle:

**1. Crear un keystore**

   1. Descargar el certificado del MEC se puede hacer usando certutil o [directamente con Google Chrome](https://www.esri.com/arcgis-blog/products/bus-analyst/field-mobility/learn-how-to-download-a-ssl-certificate-for-a-secured-portal/)
   2. Correr `keytool` para crear el keystore en un archivo `jkr` nuevo. 
      `keytool -import -file el-certificado-del-paso-anterior.cer -keystore nombre-del-keystore.jkr`
   3. Al crear el keystore, se le tiene que especificar una constraseña. Es importante recordar esta contraseña porque se necesita en el paso siguiente.
   
   *Nota:* Keystore es una herramienta proveída por Java, va a funcionar si los binarios de Java están bien configurados en el `PATH`.

**2. Configurar KeyCloak**

   1. Editar el archivo de configuración pertinente `standalone.xml` (u otro) y agregar esta configuración:

```xml
<spi name="truststore">
    <provider name="file" enabled="true">
        <properties>
            <property name="file" value="EL PATH DE TU ARCHIVO.jks"/>
            <property name="password" value="EL PASSWORD"/>
            <property name="hostname-verification-policy" value="WILDCARD"/>
        </properties>
    </provider>
</spi>
```


**3. Reiniciar KeyCloak**

   Reiniciar KeyCloak y verificar que la consola no reporte errores comunes como archivo no encontrado, permisos incorrectos de acceso, o contraseña equivocada.

# Debugging local

Si bien podemos sobrevivir usando `logger` o `System.out`, muchas veces es más conveniente tener el debugger conectado directamente a KeyCloak a la hora de desarrollar componentes como SPIs. Para eso, solo basta con seguir estos pasos (para IntelliJ):

1. Ejecutar keycloak en modo debug: esto se hace agregando `--debug` al string de ejecución
2. Podés asegurar que está corriendo en modo debug al mirar en la misma línea de comentado, luego de un montón de `==========` va a aparecer una línea que dice algo así: Listening for transport dt_socket at address: 8787
3. En IntelliJ, en el menú principal seleccionar Run > Attach to Process (en Windows se puede usar el atajo de teclado Ctrl + Alt + F5. No usar este atajo en Linux porque te quitará del entorno gráfico y te llevará a tty5) y va a aparecer una lista de running processes. Elegir el que menciona `keycloak` o `org.jboss`
4. Ya con el IntelliJ conectado, uno puede poner breakpoint en el código del SPI
5. Al hacer correr la lógica del SPI (por ejemplo interactuar con el browser, postman, etc) el IDE va a parar en la línea que le indicaste :tada:

----------------------------------

# Documentación histórica, links y anexos

Visitar [documentación histórica, links y anexos](https://github.com/GRUPO-HORUS-CONTENIDOS-INTERACTIVOS/sd-wiki/wiki/Documentaci%C3%B3n-hist%C3%B3rica,-links-y-anexos-sobre-uso-del-Keycloak)