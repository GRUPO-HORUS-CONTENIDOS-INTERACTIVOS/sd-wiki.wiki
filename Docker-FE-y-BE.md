# Jenkins Jobs #
Para la creación de las imágenes de Docker se han generado dos Dockerfiles que son utilizados dentro de los Jobs de Jenkins para la construcción de las imágenes de FE y BE.

Se han considerado únicamente builds con tag puesto que los ambientes habilitados son:

* CEDI
    * Testcontenidos
    * Capacitaciones
    * Producción

* Cloud
    * Preproducción
    * Producción

Las imágenes de **FE** son construidas de manera independiente para cada uno de los ambientes pues las **variables de entorno** son particulares para cada uno de ellos y son utilizadas al momento de construir los archivos estáticos.

Para el **BE** las imágenes son únicas pues la ejecución del mismo se hace mediante variables de configuración en el **application.properties**.

Los Jobs de Jenkins se encuentran aquí: [Link al Repo](https://github.com/GRUPO-HORUS-CONTENIDOS-INTERACTIVOS/sd-jenkins/tree/master/docker_image_build)

Las imágenes de Docker son posteriormente almacenadas en nuestro repositorio en **AWS Elastic Container Registry**.

---

# Cómo se construyen las imágenes de Docker? #
## Backend ##
El jar se construye mediante Maven y luego es necesario mover el mismo al directorio del repositorio de backend y renombrarlo. Es decir:

```bash
sd-backend/sd-backend.jar
```

Una vez concluido con ese paso se puede ejecutar la construcción de la imágen. Para esto se debe ejecutar el comando dentro de la carpeta sd-backend. Ejemplo:
```bash
docker build -t yourusername/repository-name .
```

## Frontend ##
A diferencia del Backend, el FE se construye un docker multi-stage, en donde en la primera parte se construye la aplicación y en la segunda se mueven los datos a un servidor Nginx. Para la ejecución se debe configurar el archivo .env con las variables de entorno correspondiente y se debe ubicar la misma dentro del directorio del repositorio sd-ui.

A continuación, se construye directamente la imagen. Ejemplo:

```bash
docker build -t yourusername/repository-name .
```

---
# Ejecución de las imágenes de Docker #
## Cloud ##
Al momento de redacción de este documento aún no se encuentra implementado el proceso de deploy automático de las imágenes en FE ni en BE. El proceso general consiste en el siguiente:

* Iniciar sesión en el repositorio ECR
* Descargar la imagen
* Ejecutar la imagen de docker según los parámetros correspondientes

> **Requerimientos:** Se requiere tener instalado el AWS CLI, además de políticas y roles para la ejecución de la autenticación con el repositorio ECR.
> Además es necesario para el FE contar con una configuración de Nginx válida y para el BE una application.properties

### Frontend ###
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 010368765188.dkr.ecr.us-east-1.amazonaws.com

docker pull 010368765188.dkr.ecr.us-east-1.amazonaws.com/sd-ui:ambiente-tag

docker run -d -p 80:80 -v <path_configuracion_nginx>:/etc/nginx/conf.d/default.conf 010368765188.dkr.ecr.us-east-1.amazonaws.com/sd-ui:ambiente-tag
```

### Backend ###
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 010368765188.dkr.ecr.us-east-1.amazonaws.com

docker pull 010368765188.dkr.ecr.us-east-1.amazonaws.com/sd-backend:tag

docker run -d -p 8080:8080 -v <path_application_properties>:/usr/src/sd/application.properties 010368765188.dkr.ecr.us-east-1.amazonaws.com/sd-backend:tag
```

## MEC ##
Para el MEC existen los mismos requisitos que para Cloud, excepto que se deben tener otras consideraciones como:
* Directorio de file_upload
* Directorio de archivos estáticos y multimedia
* Directorio de los certificados SSL
* Hostname del servidor de entrada a la aplicación

### Frontend ###
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 010368765188.dkr.ecr.us-east-1.amazonaws.com

docker pull 010368765188.dkr.ecr.us-east-1.amazonaws.com/sd-ui:ambiente-tag

docker run -d --name cedi-ui -p 80:80 -v /etc/nginx/sites-available/mec-dev.conf:/etc/nginx/conf.d/default.conf -v <path_file_upload>:<path_file_upload> -v <path_archivos_estaticos>:<path_archivos_estaticos> 010368765188.dkr.ecr.us-east-1.amazonaws.com/sd-ui:ambiente-tag
```

### Backend ###
```bash
aws ecr get-login-password --region us-east-1 | docker login --username AWS --password-stdin 010368765188.dkr.ecr.us-east-1.amazonaws.com

docker pull 010368765188.dkr.ecr.us-east-1.amazonaws.com/sd-backend:tag

docker run -d -p 8080:8080 --add-host <nombre_de_dominio>:<direccion_ip> -v <path_ssl_certs>:/usr/local/openjdk-11/lib/security/cacerts -v <path_application_properties>:/usr/src/sd/application.properties -v <path_file_upload>:/nfs/file_upload 010368765188.dkr.ecr.us-east-1.amazonaws.com/sd-backend:$1
```