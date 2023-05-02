# Ambiente Producción
La función de este ambiente es ser utilizado por lo clientes de Siembra Digital.

---
## EC2 ELB
El punto de entrada de la aplicación es mediante el Aplication Load Balancer configurado.
La instancia en particular es: **sd-prod-alb**

El APL tiene configurado dos listeners:

* **Puerto 80:** El cual tiene configurado un *redirect rule* al listener del puerto 443 de manera a evitar conexiones no SSL.

```
HTTPS://#{host}:443/#{path}?#{query}
```

* **Puerto 443:** Sobre este puerto llegan todas las peticiones y son cifradas mediante el certificado configurado previamente.

---
## EC2
Las instancias en donde se ejecuta la plataforma del ambiente **Producción** se ejecutan en dos Avalability Zone:

* us-east-1b
* us-east-1c

| Nombre | Tipo de Instancia | Avalability Zone | Repositorio |
| --------|---------|-------|------|
| sd-preprod-frontend | t2.medium | us-east-1b | **sd-ui-prototype/** MASTER |
| sd-preprod-backend | t2.medium | us-east-1b | **sd-backend-prototype/** MASTER |
| sd-preprod-dev-frontend | t2.medium | us-east-1b | **sd-ui/** MASTER |
| sd-preprod-dev-backend | t2.medium | us-east-1b | **sd-backend/** MASTER |
| sd-preprod-drupal | t2.medium | us-east-1c | **sd-docker-drupal8** |


### Configuraciones Generales
Instancias con **Ubuntu 20.04 LTS** utilizando el segmento de red **10.0.33.0/24**, excepto **sd-prod-drupal** que tiene configurada la red **10.0.49.0/24**.

| Tipo de Instancia | vCPU | Memoria |
| --- | --- | --- |
| t2.medium | 2 | 4 GB |

### Configuraciones particulares

#### Instancias sd-prod-*-frontend
Las intancias ejecutan **Nginx** para servir el contenido de la Web sobre el puerto **80**.

Las configuraciones de sitios disponibles del Nginx se encuentran en **/etc/nginx/sites-available** y las configuraciones vigentes están en **/etc/nginx/sites-enabled**.

El archivo de configuraciones del Nginx en el ambiente de **Producción** está en **/etc/nginx/sites-available**
```
server {
	listen 80;
	listen [::]:80;

	root /var/www/html/build;
	index index.html index.htm index.nginx-debian.html;

	location / {
		try_files $uri /index.html;
	}
}
```

El contenido de la web se ubica dentro del directorio **/var/www/html/build** y el se basa en el repositorio **sd-ui**.


##### sd-prod-frontend
El archivo que indica las configuraciones personalizadas para la generación del paquete se encuentran en el archivo **.env-cmdrc**
```
{
    "prod": {
        "REACT_APP_APPLICATION_URL": "https://prod.siembradigital.com.py/app/",
        "REACT_APP_API_URL": "https://prod.siembradigital.com.py/api",
        "REACT_APP_URL_IMG_DRUPAL": "https://drupal.siembradigital.com.py"
    },
}
```

##### sd-prod-dev-frontend
Se crearon credenciales en **Jenkins** de tipo secret text, con las las configuraciones personalizadas para la generación del paquete.

```
    REACT_APP_ENVIRONMENT: Produccion
    REACT_APP_API_URL_PROD: https://prod.siembradigital.com.py/app/api
    REACT_APP_PUBLIC_URL_PROD: /app
    PUBLIC_URL_PROD: /app
    REACT_APP_S3_FILE_UPLOAD_PROD: [S3_ENDPOINT_URL]
    REACT_APP_AUTH_REGION_PROD: [COGNITO_REGION]
    REACT_APP_AUTH_USER_POOL_ID_PROD: [COGNITO_USER_POOL_ID]
    REACT_APP_AUTH_USER_POOL_WEB_CLIENT_ID_PROD: [COGNITO_CLIENT_ID]
```

#### Instancias sd-preprod-*-back
Estos servidores ejecutan servicios construidos en Java, por lo tanto se realizaron configuraciones para poder desplegar los servicios como demonios en Linux.

Las configuraciones son guardadas en **/etc/systemd/system/sd.service**:
```
[Unit]
Description=SD Server Daemon

[Service]
ExecStart=/usr/bin/java -jar /opt/sd-backend.jar --spring.config.location=file:/etc/sd/application.properties --logging.file.name=/var/log/spring/spring-app.log
User=ubuntu

[Install]
WantedBy=multi-user.target
```

Las configuraciones del servicio se encuentran en **/etc/sd/application.properties**
##### sd-prod-backend
```
host.port=443
host.url=https://drupal.siembradigital.com.py:${host.port}

decouplerouter.url=${host.url}/router/translate-path
drupal.url=${host.url}/jsonapi


server.error.include-stacktrace=never

# DATABASE
#spring.jpa.hibernate.ddl-auto=update
spring.datasource.url=jdbc:mysql://[RDS_ENDPOINT_URL]:3306/sd_prod_prototype
spring.datasource.username=[RDS_USER]
spring.datasource.password=[RDS_PASSWORD]

server.servlet.context-path=/api
```

##### sd-prod-dev-backend
```
server.error.include-stacktrace=never

# DATABASE
spring.datasource.url=jdbc:mysql://[RDS_ENDPOINT_URL]:3306/sd_prod_dev
spring.datasource.username=[RDS_USER]
spring.datasource.password=[RDS_PASSWORD]

# SECURITY
spring.security.oauth2.resourceserver.jwt.issuer-uri=https://[COGNITO_ENDPOINT_URL]

#GSON
#spring.mvc.converters.preferred-json-mapper=gson

#AWS CLOUD
cloud.aws.bucket.file.name: sd-upload-files
cloud.aws.bucket.file.url: https://[S3_ENDPOINT_URL]
cloud.aws.bucket.credentials.accessKey: [S3_ACCESS_KEY]
cloud.aws.bucket.credentials.secretKey: [S3_SECRET_KEY]

# Files upload location, default empty:
upload.path:/home/ubuntu/files_uploaded

server.servlet.context-path=/app/api
```

El paquete Java **sd-backend.jar** se encuentra ubicado en el directorio **/opt**.

---
## RDS
Se encuentra configurado para el ambiente **produccion** una instancia de AWS RDS. La instancia **db.t3.medium** y tiene como nombre **sd-database-prod**.

| Engine | Region & AZ | Size | vCPU | RAM |
| --- | --- | --- | --- | --- |
| MySQL | us-east-1b | db.t3.medium | 1 | 2GB |

Los esquemas de base de datos disponibles son:

* sd_prod_prototype
* sd_prod_dev

---
## S3
Para el almacenamiento de datos, así como para todo contenido estático necesario por los servicios. Para esto, se encuentra configurado en **Jenkins** las credenciales de entorno utilizado para la construcción del frontend de los servicios de Siembra Digital.

En particular para el ambiente test-revisión el bucket configurado tiene el siguiente endpoint: **sd-upload-files**

El contenido estático se encuentra en: **assets-sd**

---
## Cognito
Para la gestión de usuarios de Siembra Digital se encuentra habilitado un **User Pool** dentro de Cognito. La instancia de cognito se encuentra en  **us-east** (North Virginia), identificado como **sd-prod-userpool**.

Las configuraciones de AWS Cognito se realizan en los archivos **.env.development** y **.env.nobackend.development** del repositorio **sd-ui** y en las credenciales almacenadas en los Jobs de **Jenkins**, y en **application.properties** del repositorio **sd-backend**.