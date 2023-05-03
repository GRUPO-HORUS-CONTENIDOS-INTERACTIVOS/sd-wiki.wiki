# Entorno de desarrollo Dockerizado
Esta documentación se divide en dos áreas, cada una con un enfoque diferente y específico:

1. [Cómo iniciar Siembra Digital utilizando Docker.](https://github.com/GRUPO-HORUS-CONTENIDOS-INTERACTIVOS/sd-wiki/wiki/ejecutar_dev_env_en_docker#iniciar-siembra-digital-utilizando-docker)

2. [Conceptos y definiciones de Docker, docker compose, volumenes y herramientas que son utilizadas para el ambiente dockerizado.](https://github.com/GRUPO-HORUS-CONTENIDOS-INTERACTIVOS/sd-wiki/wiki/ejecutar_dev_env_en_docker#conceptos-docker)


Para fines de mejor distribución del contenido de esta documentación, se describen inicialmente los pasos y configuraciones necesarias para ejecutar los servicios de Siembra Digital dentro de docker.


# Iniciar Siembra Digital utilizando Docker

## INSTALACIÓN DE DOCKER

### Pasos para la instalación

### 1. Instalar Docker Desktop(Windows):
#### Windows
1. Instalar WSL2: [Install WSL2](https://learn.microsoft.com/es-es/windows/wsl/install-manual#step-4---download-the-linux-kernel-update-package)
2. Elegir una distro de linux, se recomienda ubuntu 20 o 22.
2. Instalar Docker Desktop: Ingresar a [Install Docker Desktop](https://docs.docker.com/desktop/install/windows-install/) e instalar el .msi
#### Linux
1. Agregar el repositorio

        sudo apt-get update
        sudo apt-get install \
            ca-certificates \
            curl \
            gnupg \
            lsb-release

2. Agregar el Key oficial de Docker

        sudo mkdir -p /etc/apt/keyrings
        curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg

3. Configurar el repositorio

        echo \
        "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
        $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

4. Actualizar la lista de repositorios

        sudo apt-get update

5. Instalar Docker Engine, containerd, y Docker Compose. 

        sudo apt-get install docker-ce docker-ce-cli containerd.io docker-compose-plugin

Más detalles y opciones de instalación en el [enlace.](https://docs.docker.com/engine/install/ubuntu/)

Detalles sobre pasos post-instalación en el [enlace.](https://docs.docker.com/engine/install/linux-postinstall/)



## 2. Clonar los repositorios de los servicios:
- [sd-backend](https://bitbucket.org/softwarenatura/sd-backend/src/master/)
- [sd-ui](https://bitbucket.org/softwarenatura/sd-ui/src/master/)
- [mec-mock-app](https://github.com/GRUPO-HORUS-CONTENIDOS-INTERACTIVOS/mec-mock-app) 
- [sd-docker](https://github.com/GRUPO-HORUS-CONTENIDOS-INTERACTIVOS/sd-docker)

## 3. Configuraciones - Docker Compose:
El archivo de docker compose se encuentra en el repositorio de **sd-docker**. El docker compose contiene 5 servicios a ser creados y ejecutados: 
- Base de datos 
- Keycloak
- Backend
- Frontend
- Mec mock app

Estos servicios ya se encuentran configurados para poder ejecutarlos, sin embargo, es necesario indicarle al archivo docker compose los paths de los repositorios de Siembra Digital, por ejemplo, es necesario indicarle en qué path se encuentra el repositorio **sd-ui** para que pueda utilizarlo.

### Configuración de archivos de variables de entorno
En el repositorio de **sd-docker** se encuentran 4 archivos de variables de entorno:

- .env
    Este es el archivo principal de variables de entorno, aquí deben ser seteados los paths hacia los repositorios. 
- fe-dev.env
    Este archivo contiene las variables de entorno del frontend.
- keycloak.env
    Este archivo contiene las variables de entorno de keycloak, como credenciales.
- mysql.env
    Este archivo contiene las variables de entorno de mysql, como credenciales.

> **Nota:** Si se realiza un cambio en un archivo de environment, es necesario volver a ejecutar el contenedor correspondiente para que tome efecto.

Se describe el contenido del **.env** a continuación:

        MYSQL_DATA_PATH=
        KEYCLOAK_SPI_PATH=
        BACKEND_REPO_PATH=
        M2_BACKEND_DEPENDENCIES_PATH=
        MEC_MOCK_APP_REPO_PATH=
        FRONTEND_REPO_PATH=

**MYSQL_DATA_PATH**
Si el contenedor de Base de Datos en Docker se detiene o elimina, todos los datos de los schemas de la BD serán borrados, por esto, es necesario hacer persistir los datos en tú máquina local (host windows). Para esto, es necesario crear una carpeta en el host Windows, en el path que creas conveniente. 

    Ej: Se crea una carpeta con el nombre docker-mysql-data en el escritorio de Windows, 
        por lo que el path deberia quedar similar a: C:\Users\{YOUR_USER}\Desktop\docker-mysql-data
    

Esto es posible gracias a la herramienta **volume** de docker,  que es explicado en [Conceptos y definiciones de Docker, docker compose, volumenes y herramientas que son utilizadas para el ambiente dockerizado](https://github.com/GRUPO-HORUS-CONTENIDOS-INTERACTIVOS/sd-wiki/wiki/ejecutar_dev_env_en_docker#conceptos-docker). 

**KEYCLOAK_SPI_PATH**
En esta variable, se debe indicar el path en donde se encuentra el archivo **.jar** del SPI generado.
 
**BACKEND_REPO_PATH**
En esta variable, se debe indicar el path en donde se encuentra el repositorio del backend. *No se debe ingresar la barra al final.* Ej: C:\Users\{YOUR_USER}\Desktop\sd-backend

**M2_BACKEND_DEPENDENCIES_PATH**
En esta variable, se debe indicar el path en donde se encuentra la carpeta **.m2**, en dicha carpeta se encuentran todas las dependencias del backend.

**MEC_MOCK_APP_REPO_PATH**
En esta variable, se debe indicar el path en donde se encuentra el repositorio del mec mock app. *No se debe ingresar la barra al final.* Ej:C:\Users\{YOUR_USER}\Desktop\mec-mock-app

**FRONTEND_REPO_PATH**
En esta variable, se debe indicar el path en donde se encuentra el repositorio del frontend. *No se debe ingresar la barra al final.* Ej: C:\Users\{YOUR_USER}\Desktop\sd-ui

### Configuración de archivo host 

#### Windows
1. Modificar el archivo hosts Windows:

        C:\Windows\System32\drivers\etc\hosts y agregar lo siguiente: 
        127.0.0.1	keycloak
    Abrir como administrador el bloc de notas para que te permita la edición de este archivo.

#### Linux
1. Modificar el archivo hosts Linux:

        vim /etc/hosts y agregar lo siguiente: 
        127.0.0.1	keycloak

### Iniciar Docker Compose

Para empezar el ambiente de desarrollo dockerizado, ubicarse en el repositorio **sd-docker**, y ejecutarlo, para esto se describen los comandos disponibles:

        docker compose up -d

    Este comando inicia todos los servicios dentro del archivo docker compose, en modo demonio, es decir, se ejecuta en background.

        docker compose up

    Este comando inicia todos los servicios dentro del archivo docker compose, e imprime en consola todos los logs de los servicios.

### Comandos útiles - Docker y Docker compose
Para listar todas las imagenes.

    docker image ls


Para listar todos los contenedores.

    docker ps -a

Para listar todos los contenedores activos.
    
    docker ps

En caso de iniciar el docker compose con el comando **docker compose up -d** los logs no serán impresos en pantalla, para visualizar los logs:

    docker logs -f {nombre_o_id_del_contenedor}

Para detener un contenedor específico.

    docker stop {nombre_o_id_del_contenedor}

Para eliminar un contenedor. Para eliminar contenedores, estos deben estar en estado stop.
    
    docker rm {nombre_o_id_del_contenedor}

Para eliminar una imagen de docker. Para eliminar imagenes, estas no deben estar siendo utilizadas por ningún contenedor, es importante realizar los dos pasos anteriores antes.

    docker rmi {nombre_o_id_de_la_imagen}

Para utilizar un servicio en especifíco del archivo Docker compose. Esto es útil si solo se quiere utilizar un servicio. Se puede indicar **1** o **más** servicios.

    docker compose up {nombre_del_servicio}

Lista de los nombres de servicios disponibles en docker compose:

- sd-database
- sd-keycloak
- sd-backend
- sd-mec-mock
- sd-ui     

Para detener y eleminar un contenedor creado con *compose*. Esto detiene todos los contenedores creados con *compose*

    docker compose down
# Conceptos Docker
En este apartado, se abarca un breve un resumen sobre algunos servicios que se estan utilizando para Dockerizar el ambiente Dev de Siembra Digital.

## Volume
Los volúmenes son el mecanismo preferido para conservar los datos generados y utilizados por los contenedores de Docker. Si bien los montajes de enlace dependen de la estructura de directorios y el sistema operativo de la máquina host, Docker administra completamente los volúmenes.

*En el archivo docker compose se utiliza varias veces la herramienta de volumen de docker.*

Ej: 

![code](https://user-images.githubusercontent.com/130503134/235755965-17207ccf-6e3e-4f8c-a6f4-9fb05f9f025d.png)

Descripción:

En la línea 2, se copia el archivo **sd_database.sql** desde la máquina host (Windows) dentro del contenedor de docker correspondiente (sd-database), esta copia se realiza especifícamente en el path **/docker-entrypoint-init.d/sd_database.sql**

*Sin embargo*, en la línea 5, se está montando como volúmen una carpeta del host (Windows) dentro del contenedor de docker, especifícamente en el path **/var/lib/mysql**. Esto se realiza por lo siguiente: 
    
- Todos los datos que se generan en el schema de la base de datos dentro del contenedor de docker, serán eliminados si el contenedor se detiene o elimina, por ende se necesita persistir los datos de forma local dentro de la máquina host, para que asi, si el contenedor se detiene, los datos vuelvan a estar presentes en el contenedor gracias al ***volume***.

Es totalmente posible crear y eliminar volumenes.

Ejemplo de implementación:

- Se necesita trabajar por el theme de keycloak, y se quiere utilizar el keycloak dentro del Docker. Para esto lo que se haría es montar como volumen el o los archivos necesarios para el theme, dentro del contenedor de docker en el path correspondiente desde donde Keycloak lo lee, utilizando ***volume***

        volume:
            - /path_donde_se_encuentra_el_archivo/el_archivo_o_carpeta:/opt/keycloak/themes

Listo el archivo ya se encuentra dentro del contenedor de Docker, en el path indicado.