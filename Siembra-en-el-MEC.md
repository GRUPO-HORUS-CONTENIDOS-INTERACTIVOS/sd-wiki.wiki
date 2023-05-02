# Configuracion de maquinas #
## Instalación de ambiente##
> **OBS:** Todos los comandos se asumen se ejecutaron con el usuario root.

**Servidor de BD**

Instalar los siguientes paquetes:
```bash
>> apt install mysql-server mysql-client vim nfs-common
>> update-alternatives --config editor
```

Configurar la BD:
> Nombre de Base de datos de prueba: sd_desarrollo_mec

```bash
>> mysql_secure_installation
>> systemctl enable mysql
>> mysql -u root -p
CREATE DATABASE {NOMBRE_DE_BASE_DE_DATOS};
CREATE USER '{USUARIO}'@'%' IDENTIFIED BY '{CONTRASEÑA}';
GRANT ALL ON {NOMBRE_DE_BASE_DE_DATOS}.* TO '{USUARIO}'@'%';
```

> **OBS:** FileServer se instaló en el server de BD de pruebas
Configurar directorio para fileserver

```bash

>> mkdir /var/nfs/file_upload/ -p
>> chown mecuser:mecuser /var/nfs/file_upload/
>> vim /etc/exports
/var/nfs/file_upload    {DIRECCION_IP_CLIENTE/NOMBRE_DE_DOMINIO}(rw,sync,no_subtree_check) {DIRECCION_IP_CLIENTE/NOMBRE_DE_DOMINIO}(rw,sync,no_subtree_check)

>> systemctl restart nfs-kernel-server
```


**Servidor de BE**

Instalar paquetes y configurar vim como editor por defecto:

```bash
>> apt install openjdk-11 vim nfs-common
>> update-alternatives --config editor

```

Configurar el directorio compartido de red para file_upload

```bash

>> mkdir /nfs/file_upload -p
>> vim /etc/fstab
{DIRECCION_IP_SERVIDOR/NOMBRE_DE_DOMINIO}:/var/nfs/file_upload /nfs/file_upload   nfs auto,nofail,noatime,nolock,intr,tcp,actimeo=1800 0 0
```

Configurar el servicio de Keycloak
> **OBS:** Se instaló Keycloak en el ambiente del MEC dentro del servidor BE
> Ver referencias de los archivos de configuración en los servidores on-premise

```bash

>> useradd keycloak
>> vim /etc/keycloak/keycloak.conf
>> vim /etc/systemd/system/keycloak.service
>> systemctl daemon-reload
>> systemctl enable keycloak
>> systemctl restart keycloak
```

Configurar el BE
> **OBS 1:** Ver referencias de los archivos de configuración en los servidores on-premise

> **OBS 2:** Realizar los cambios de usuarios si corresponden

> **OBS 3:** Se asume que se copiará el jar directamente en el directorio final

```bash

>> mkdir /var/log/spring
>> chown {USUARIO}:{GRUPO} /var/log/spring/
>> vim /etc/sd/application.properties
>> vim /etc/systemd/system/sd.service
>> systemctl daemon-reload
>> systemctl enable sd
>> systemctl restart sd
```




**Servidor de FE**

Instalar los paquetes necesarios y configurar vim como editor por defecto
```bash

>> apt install nginx vim nfs-kernel-server git curl npm apache2-utils
>> update-alternatives --config editor
```

Configurar el directorio compartido para file_upload
> **OBS:** en la instancia de prueba no fue necesario colocar los archivos estáticos como directorio compartido, en un stack multi FE si será necesario.

```bash

>> mkdir /nfs/file_upload -p
>> vim /etc/fstab
{DIRECCION_IP_SERVIDOR/NOMBRE_DE_DOMINIO}:/var/nfs/file_upload /nfs/file_upload   nfs auto,nofail,noatime,nolock,intr,tcp,actimeo=1800 0 0
```

Instalar la versión de NPM e instalar AWS CLI para realizar la sincronización de S3
> **OBS 1:** Es necesario configurar las credenciales de aws-cli antes de utilizar el comando.

> **OBS 2:** Se asume que los componentes estáticos ya serán descargados directamente en el directorio correspondiente.

```bash

>> npm install -g n
>> n 16.10.0
>> curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
>> unzip awscliv2.zip
>> sudo ./aws/install
>> aws s3 sync s3://assets-sd-on-premise/ /var/www/html/
>> aws s3 sync s3://assets-sd/ /var/www/html/
>> chown www-data:www-data /var/www/html/*
>> systemctl enable nginx
>> systemctl restart nginx
```




## Prestaciones ##

## Versiones de librerias etc ##

## Usuraios y contraseñas ##
### AWS CLI ###
(Para descarga de contenidos desde S3)

**Usuario:** mecs3
> **OBS:** Generar el access key

### Base de Datos ###
**Ambiente de desarrollo**

root:desarrolloMEC2022
mec:dbUserMECdev

### keycloak ###
MEC: MEC2021

## Configuraciones basicas ##
### Nginx ###
Para el proxy_pass de /auth al servidor de keycloak incluir los sigueintes headers

```json
proxy_set_header    Host               $host;
proxy_set_header    X-Real-IP          $remote_addr;
proxy_set_header    X-Forwarded-For    $proxy_add_x_forwarded_for;
proxy_set_header    X-Forwarded-Host   $host;
proxy_set_header    X-Forwarded-Server $host;
proxy_set_header    X-Forwarded-Port   $server_port;
proxy_set_header    X-Forwarded-Proto  $scheme;
```
Tambien estamos recibiendo el trafico SSL directo por lo que el nginx debe escuchar el puerto 443

La configuración utilizada en producción es:
```bash
server {
  listen 80;
  listen [::]:80;

  root /var/www/html/nginx-data/build;

  index index.html index.htm index.nginx-debian.html;
  access_log /var/log/nginx/cedi-access.log;
  error_log /var/log/nginx/cedi-error.log;
  
  server_name aprendizaje.mec.edu.py;

location /cedi/assets {
      alias /var/www/html/{PATH_TO};
      rewrite ^(.*)(\+)+(.*)$ '$1 $3';
  }
  location /cedi/multimedia {
      alias /var/www/html/{PATH_TO};
      rewrite ^(.*)(\+)+(.*)$ '$1 $3';
  }
  location /cedi/archivos {
      alias /var/www/html/{PATH_TO};
      rewrite ^(.*)(\+)+(.*)$ '$1 $3';
  }
  location /cedi/files_uploads {
      alias /var/www/html/{PATH_TO};
  }
  location = /cedi/favicon.ico {
      alias /var/www/html/{PATH_TO};
  }
  location = /basic_status {
    stub_status;
    allow 127.0.0.1;
    deny all;
  }
  location /cedi/catalogo {
    alias /var/www/html/{PATH_TO};
    rewrite ^(.*)(\+)+(.*)$ '$1 $3';
  }
  location /cedi/portadas {
    alias /var/www/html/{PATH_TO};
    rewrite ^(.*)(\+)+(.*)$ '$1 $3';
  }
  location /cedi {
    try_files $uri $uri/ /index.html;
  }
  location /cedi/static{
    alias /var/www/html/{PATH_TO};
  }
  location /cedi/htmlcontent{
    alias /var/www/html/{PATH_TO};
  }
  location /cedi/htmlcontentmec{
    alias /var/www/html/{PATH_TO};
  }
  location /cedi/matrix{
      alias /var/www/html/{PATH_TO};
  }
}
```
### Keycloak ###
Es necesario levantar el keycloak configurando su frontendUrl con el dominio + ruta donde sera servido.
Temporalmente se hizo esto colocando en duro el dominio en el archivo /opt/keycloak/bin/launch.sh agregando el siguiente parametro al llamado a standalone.sh 
```bash
-Dkeycloak.frontendUrl=https://testcontenidos.mec.gov.py/auth
```

Luego en la consola de admin, en la configuracion del realm definir las urls de redireccion, root, etc tambien con el dominio eg: https://testcontenidos.mec.gov.py/*

### Backend ###
Puede que el truststore por defecto no reconozca el certificado del dominio (es necsario para configurar el oauth con el dominio) por lo que se tiene que agregar a mano. Estamos utilizando el truststore default de java por lo que se puede hacer de la siquiente manera

```bash
openssl s_client -connect testcontenidos.mec.gov.py:443 < /dev/null | sed -ne '/-BEGIN CERTIFICATE-/,/-END CERTIFICATE-/p' > public.crt

/usr/lib/jvm/java-1.11.0-openjdk-amd64/bin/keytool -import -alias testcontenidos.mec.gov.py -keystore /usr/lib/jvm/java-1.11.0-openjdk-amd64/lib/security/cacerts -file public.crt
```



# Deployar applicacion #

## Estrategia para checkout de codigo ##

## Variables de ambiente ##
### FrontEnd ###
```bash
export REACT_APP_ENVIRONMENT=demo
export REACT_APP_API_URL=https://<dominio>{/<subruta>}/api
export REACT_APP_PUBLIC_URL=
export PUBLIC_URL=
export REACT_APP_S3_FILE_UPLOAD=
export REACT_APP_AUTH_REGION=
export REACT_APP_AUTH_USER_POOL_ID=
export REACT_APP_AUTH_USER_POOL_WEB_CLIENT_ID=
export REACT_APP_S3_ASSETS=
export REACT_APP_AUTH_PROVIDER=oauth
export REACT_APP_IS_MEC=true
export REACT_APP_GTM_ENABLED=false
export REACT_APP_MATOMO_ENABLED=false
export REACT_APP_MATOMO_URL=
export REACT_APP_MATOMO_TAG_MANAGER_CONTAINER_URL=
export REACT_APP_MATOMO_SITE_ID=
export REACT_APP_AUTHORITY=https://<dominio>{/<subruta>}/auth/realms/sd-realm/
export REACT_APP_CLIENT_ID=sd-backend
export REACT_APP_REDIRECT_URI=https://<dominio>{/<subruta>}
export REACT_APP_ON_PREMISE_FILE_UPLOAD=https://<dominio>{/<subruta>}/files_uploads/
export REACT_APP_EXTERNAL_LOGIN_PAGE=
export REACT_APP_EXTERNAL_REDIRECT_LOGOUT_URL=
export REACT_APP_EXTERNAL_REDIRECT_INVALID_TOKEN_URL=

```



### BackEnd ###

```bash
# DATABASE
#spring.jpa.hibernate.ddl-auto=update
spring.datasource.url=jdbc:mysql://<ip-mysqll>:3306/sd_desarrollo_mec
spring.datasource.username=user
spring.datasource.password=pass

#SPRING FLYWAY AUTOMATICALLY
spring.flyway.enabled=false

#SENTRY CONFIGURATION
sentry.dsn=----
sentry.environment=----

# SECURITY
spring.security.oauth2.resourceserver.jwt.issuer-uri=https:/<dominio>{/<subruta>}/auth/realms/sd-realm

#GSON
#spring.mvc.converters.preferred-json-mapper=gson

#AWS CLOUD
cloud.aws.bucket.file.name: ----
cloud.aws.bucket.file.url: http://---/
cloud.aws.bucket.credentials.accessKey: ----
cloud.aws.bucket.credentials.secretKey: ----
cloud.aws.region.static: us-east-2
cloud.aws.cognito.userPoolId: ----


# Files upload location, default empty:
upload.path:/nfs/file_upload/
# Upload folder location in S3 (include slash in the end)
upload.cloud.environment: preproduccion/
upload.location:filesystem

spring.servlet.multipart.max-file-size=10MB
spring.servlet.multipart.max-request-size=10MB

server.servlet.context-path=/api
#mixpanel implementation
application.mixpanel.token=------
```


## Feature flags ##
* REPORTS (update feature_flag set value = "1" where name = "REPORTS";)
* ACTIVITY_STATE_REPORT (update feature_flag set value = "1" where name = "ACTIVITY_STATE_REPORT";)
* CAPACITY_DEVELOPMENT  (update feature_flag set value = "1" where name = "CAPACITY_DEVELOPMENT";)
* STUDENT_ACTIVITY_STATUS_REPORT  (update feature_flag set value = "1" where name = "STUDENT_ACTIVITY_STATUS_REPORT";)

## Librerias de la app SD ##

### Frontend ##

   *  aws-amplify                  3.4.16
   *  date-io
   ```bash
        -date-fns                  1.3.13
        -dayjs                     1.3.13
        -luxon                     1.3.13
        -moment                    1.3.13
   ```
   *  material-ui
   ```bash
        -core                      4.11.0(Cambiara a mui probablemente)
        -icons                     4.9.1
        -lab                       4.0.0-alpha.56
        -pickers                   3.3.10
   ```
   *  randex
   ```bash
        -material-ui-multiple-dates-picker 0.4.0
   ```
   *  sentry
   ```bash
        -react                     6.5.1
   ```                          
   *  testing-library
   ```bash
        -jest-dom                  4.2.4
        -react                     9.5.0
        -user-event                7.2.1
   ```
   *  visx
   ```bash
        -annotation                2.5.0
        -axis                      2.4.0
        -grid                      2.4.0
        -group                     2.1.0
        -legend                    2.2.2
        -responsive                2.4.1
        -scale                     2.2.2
        -shape                     2.4.0
        -tooltip                   2.2.2
        -visx                      2.5.0
        -xychart                   2.1.0
   ```
   *  axios                        0.21.0
   *  compressorjs                 1.1.1
   *  date-fns                     2.0.0-beta.5
   *  env-cmd                      10.1.0
   *  fontsource-open-sans         3.0.9
   *  fontsource-oswald            3.0.3
   *  formik                       2.2.6
   *  formik-material-ui           3.0.1
   *  html2pdf.js                  0.10.1
   *  oidc-client-ts               2.0.0-rc.3
   *  prop-types                   15.7.2
   *  react                        16.13.1      
   *  react-device-detect          1.17.0
   *  react-dom                    16.13.1
   *  react-drag-drop-container    6.1.1
   *  react-gtm-module             2.0.11
   *  react-mathjax                2 0.0.2
   *  react-oidc-context           2.0.0-beta.2
   *  react-redux                  7.2.2
   *  react-router-dom             5.2.0
   *  react-scripts                3.4.3
   *  react-spring                 9.2.4
   *  redux                        4.0.5
   *  styled-components            5.3.1
   *  yup                          0.32.8

## Backend ##

   *  software.amazon.awssdk
   ```bash
            -bom 2.15.33
            -auth
            -aws-core
            -s3
            -cognitoidentityprovider
   ```
   *  springboot
   ```bash
            -spring-boot-starter-actuator
            -spring-boot-starter-web
            -spring-boot-starter-oauth2-resource-server
            -spring-boot-starter-data-jdbc
            -spring-boot-starter-data-jpa
            -spring-boot-starter-validation
            -pring-boot-devtools
            -spring-boot-starter-test
            -spring-cloud-starter-netflix-zuul 2.2.9.RELEASE
   ```
   *  mysql/mysql-connector-java
   *  io.springfox/springfox-boot-starter 3.0.0
   *  org.flywaydb/flyway-core
   *  org.projectlombok/lombok          1.18.10
   *  org.apache.commons
   ```bash
            -commons-collections        4 4.4
            -commons-lang3              3.11
   ```
   *  google
   ```bash
            -gson                       2.8.0
   ```
   *  buncycastle
   ```bash
            -bcpkix-jdk15on             1.61
   ```
   *  com.amazonaws
   ```bash
            -aws-java-sdk-cognitoidp    1.11.172
   ```
## Librerias de herramientas utilizadas en MEC ##
* Graylog
```bash
graylog-server          4.2.6-1
mongodb-org             4.0.28
elasticsearch-oss       7.10.2
apt-transport-https     2.0.6
uuid-runtime            2.34-0
pwgen                   2.08-2
```
* Zabbix
```bash
zabbix-server-mysql     1:6.0.3-1
zabbix-frontend-php     1:6.0.3-1
zabbix-nginx-conf       1:6.0.3-1
zabbix-sql-scripts      1:6.0.3-1
zabbix-agent            1:6.0.3-1 
```
* Bareos
```bash
bareos                      21.0.0-4
bareos-database-postgresql  21.0.0-4
bareos-filedaemon           21.0.0-4
```