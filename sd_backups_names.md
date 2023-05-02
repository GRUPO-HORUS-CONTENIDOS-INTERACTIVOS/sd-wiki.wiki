# Lista de nombres de Backups 
 Este proyecto se desarrollo como complemento para el job de Jenkins **"Do custom restore"** con el fin de poder acceder a los nombres de backups y poder realizar la restauración de la base de datos a través del Job de Jenkins.

## EC2
 La instancia en donde se ejecuta la aplicación es **sd-utils**, en la región us-east-1b. La aplicación se ejecuta dentro de un contenedor de Docker disponible en la instancia. 

## Configuraciones Generales

### Clonar el repositorio
 El proyecto se encuentra en el repositorio **sd-backups**. Ingresar a la instancia y clonar el repositorio. El proyecto se ejecuta en la rama master.

### Docker
 La aplicación se ejecuta dentro de un contenedor de Docker. Las configuraciones para construir la aplicación en Docker están disponibles en el archivo Dockerfile que se encuentra en el repositorio. 

 Para crear el contenedor, ubicarse en el directorio raíz del repositorio clonado y ejecutar el archivo **update_docker_image.sh**.

#### Update Docker Image
 En el archivo ejecutable **update_docker_image.sh** se encuentran comandos de docker necesarios para actualizar las imágenes utilizadas en la aplicación, volver a construir  y ejecutar el contenedor. 


