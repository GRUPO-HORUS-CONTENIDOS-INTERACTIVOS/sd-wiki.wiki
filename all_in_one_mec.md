# Servidor All-in-One MEC

# Requisitos #
* Ubuntu 20.04 LTS
* 2 CPU
* 4 GB RAM
* 30 GB HDD/SDD

---
# Consideraciones para el deploy #
Las variables de entorno del proyecto de FE que deben ser modificadas para la construcción del proyecto sd-ui son:
```bash
REACT_APP_PUBLIC_URL=
PUBLIC_URL=
REACT_APP_IS_MEC=1
```
---
# Cambio de credenciales por defecto #
Para poder acceder de manera local a los servidores desde una consola, es necesario configurar las credenciales de los usuarios **ubuntu** y **root**.  
Primero es necesario cambiar de usuario a root y luego realizar las modificaciones.
```bash
ubuntu@hostname:~$ sudo -i
root@hostname:~$ passwd
```
**OBS:** Contraseña para el usuario root será **MEC2021**.
```bash
root@hostname:~$ passwd ubuntu
```
**OBS:** Contraseña para el usuario ubuntu será **MEC2021**.

---
# Instalar MySQL 8 #
**Agregar el repositorio:**

```bash
wget -c https://dev.mysql.com/get/mysql-apt-config_0.8.11-1_all.deb
sudo dpkg -i mysql-apt-config_0.8.11-1_all.deb
sudo apt update
```

**Instalar MySQL**

```bash
sudo apt install mysql-server
sudo mysql_secure_installation
```
**OBS:** Contraseña para el usuario root de MySQL será **MEC2021**.  

**Crear la base de datos**  
**OBS:** Reemplazar **${NOMBRE_DE_BD}** por en nombre de la base de datos.  
```bash

sudo mysql -u root -p
create database ${NOMBRE_DE_BD}
```

---
# Instalar OpenJDK 11 #
```bash
sudo apt update
sudo apt install openjdk-11-jdk
```

**Configuraciones para el backend**.  
**OBS:** El ***${USER}*** debe ser configurado de acuerdo al usuario que estará ejecutando el servicio.     

```bash
sudo vim /etc/systemd/system/sd.service
```

```bash
[Unit]
Description=SD Server Daemon

[Service]
ExecStart=/usr/bin/java -jar /opt/sd-backend.jar --spring.config.location=file:/etc/sd/application.properties --logging.file.name=/var/log/spring/spring-app.log
User=${USER}

[Install]
WantedBy=multi-user.target
```

**Configurar el application.properties**
```bash
sudo mkdir /etc/sd/
sudo vim /etc/sd/application.properties
```

```bash
server.error.include-stacktrace=never

# DATABASE
#spring.jpa.hibernate.ddl-auto=update
spring.datasource.url=jdbc:mysql://localhost:3306/${NOMBRE_DE_LA_BD}
spring.datasource.username=${USUARIO}
spring.datasource.password=${CONTRASEÑA}

#SPRING FLYWAY AUTOMATICALLY
spring.flyway.enabled=true

# SECURITY
#spring.security.oauth2.resourceserver.jwt.issuer-uri=https://cognito-idp.us-east-1.amazonaws.com/us-east-1_ySYQ9I7m2

#GSON
#spring.mvc.converters.preferred-json-mapper=gson

#AWS CLOUD
#cloud.aws.bucket.file.name:
#cloud.aws.bucket.file.url:
#cloud.aws.bucket.credentials.accessKey:
#cloud.aws.bucket.credentials.secretKey:
#cloud.aws.region.static:
#cloud.aws.cognito.userPoolId:

# Files upload location, default empty:
#upload.path:/home/${JAVA_PROCESS_USER}/files_uploaded
# Upload folder location in S3 (include slash in the end)
#upload.environment:

spring.servlet.multipart.max-file-size=10MB
spring.servlet.multipart.max-request-size=10MB

server.servlet.context-path=/api
#mixpanel implementation
#application.mixpanel.token=75e7a9d4fbc339f410c73741849b547d
```

**Configurar los logs**   
**OBS:** El ***${USER}*** debe ser configurado de acuerdo al usuario que estará ejecutando el servicio.   
```bash
sudo mkdir /var/log/spring/
sudo touch /var/log/spring/spring-app.log
sudo chown ${USER}:${USER} /var/log/spring/spring-app.log
```

**Copiar el JAR en el directorio /opt**
```bash
sudo cp /${PATH}/sd-backend.jar /opt/sd-backend.jar
```

**Reconfigurar SystemD y configurar el backend para que se inicie automáticamente:**
```bash
sudo systemctl daemon-reload
sudo systemctl enable sd
```

**Iniciar el servicio de backend**
```bash
sudo systemctl start sd
```

---
# Instalar y configurar Nginx #
```bash
sudo apt install nginx
sudo rm -f /etc/nginx/sites-enabled/default
sudo vim /etc/nginx/sites-available/demo.siembradigital.com.py
```


```bash
server {
        listen 80;
        listen [::]:80;

        root /var/www/html/build/app;

        index index.html index.htm index.nginx-debian.html;
        access_log /var/log/nginx/demo-access.log;
        error_log /var/log/nginx/demo-error.log;

        location / {
            try_files $uri $uri/ /index.html;
        }
        location /api {
            proxy_pass http://127.0.0.1:8080;
        }
         location /files_uploads {
            alias /var/www/html/files_uploads;
        }
        location /assets {
            alias /var/www/html/assets;
            rewrite ^(.*)(\+)+(.*)$ '$1 $3';
        }
        location /multimedia {
            alias /var/www/html/multimedia;
            rewrite ^(.*)(\+)+(.*)$ '$1 $3';
        }
        location /archivos {
            alias /var/www/html/archivos;
            rewrite ^(.*)(\+)+(.*)$ '$1 $3';
        }

}
```

```bash
sudo ln -s /etc/nginx/sites-available/demo.siembradigital.com.py /etc/nginx/sites-enabled/demo.siembradigital.com.py
```

**Verificar las configuraciones de Nginx**
```bash
sudo nginx -t
```

**Copiar los archivos del frontend**
```bash
sudo cp /${PATH}/build /var/www/html/
sudo chown -R www-data:www-data /var/www/html/build
```

**Reiniciar el servicio de Nginx**
```bash
sudo systemctl restart nginx
```

---
# Preparación de la VM para ser exportada #
Antes de exportar la máquina virtual, es necesario agregar las siguientes configuraciones:

## Configuraciones de redes y frontend ##
Debido a que en AWS la máquina virtual tiene una interfaz con el nombre **eth0**, las configuraciones de netplan no se aplican al pasar a on-premise, esto debido a que al exportar la VM el nombre de la interfaz puede cambiar y no reflejar lo que indica el archivo de configuración.  
Por tal motivo, es necesario agregar el siguiente script y configurarlo para que el mismo se ejecute con cada reinicio. 
Además, una vez configurada la dirección IP en el servidor, se volverá a realizar un deploy con las configuraciones necesarias para el Frontend.
```bash
ubuntu@hostname:~$ sudo vim /opt/net-frontend.sh
``` 
```bash
INTERFACE=$(ip link show | grep "2: " | awk -F ' ' '{print $2}' | sed 's/://')

echo "network:
  ethernets:
    ${INTERFACE}:
      dhcp4: true
      dhcp6: false
  version: 2" > /etc/netplan/50-cloud-init.yaml

chown root:root /etc/netplan/50-cloud-init.yaml
chmod 644 /etc/netplan/50-cloud-init.yaml
netplan apply

hostnamectl set-hostname siembradigital

export REACT_APP_ENVIRONMENT=demo
export REACT_APP_API_URL=http://${INTERFACE}/api
export REACT_APP_PUBLIC_URL=
export PUBLIC_URL=
export REACT_APP_S3_FILE_UPLOAD=https://sd-upload-file.s3.amazonaws.com
export REACT_APP_AUTH_REGION=us-east-1
export REACT_APP_AUTH_USER_POOL_ID=us-east-1_ySYQ9I7m2
export REACT_APP_AUTH_USER_POOL_WEB_CLIENT_ID=39pdh5f6bg2cm1arfj1t8hjlnd
export REACT_APP_S3_ASSETS=https://assets-sd.s3-us-west-2.amazonaws.com
export REACT_APP_IS_MEC=true


# checkout branch
cd sd-ui

# build
npm install
npm run build:prod

# deploy
rm -rf /var/www/html/build/app
mv build app
sudo mv app /var/www/html/build/

# Remove repo and delete credentials
cd /opt
rm -rf sd-ui
git config --global --unset credential.helper
```

Configurar el script para que se ejecute cada vez que se reinicia la VM
```bash
ubuntu@hostname:~$ sudo -i
root@hostname:~$ chown root:root /opt/net-frontend.sh
root@hostname:~$ chmod +x /opt/net-frontend.sh
root@hostname:~$ crontab -e
``` 
```bash
...
@reboot sh /opt/net-frontend.sh
```

## Modificar pantalla de inicio de consola##
Configurar para que en el inicio del equipo pueda visualizarse la URL de acceso a la Demo de Siembra Digital.
```bash
ubuntu@hostname:~$ sudo vim /etc/issue
``` 
```bash
Ubuntu 20.04.3 LTS \n \l

Para acceder al contenido de Siembra Digital, ingrese mediante una pestaña del navegador a:

-http://\4/
```

## Deploy de Backend##
```bash
ubuntu@hostname:~$ sudo -i
root@hostname:~$ git config --global credential.helper store
root@hostname:~$ git config --global user.name "Siembra Digital"
root@hostname:~$ git config --global user.email sdinfra@softwarenatura.com
root@hostname:~$ cd /opt
root@hostname:~$ git clone https://sd-infra-swnat@bitbucket.org/softwarenatura/sd-backend.git
root@hostname:~$ touch /opt/deploy-be.sh
root@hostname:~$ chmod +x /opt/deploy-be.sh
root@hostname:~$ vim /opt/deploy-be.sh
``` 
```bash
## Es te script no viene validaciones, no esta parametrizado, tiene contraseña expuesta, es fragil contra los cambios.
## Es un mientras hasta que esté lista herramienta para CI/CD

# obtener el branch
cd sd-backend
git checkout master
git pull
git checkout -- .
git checkout $1
git clean -fd
git fetch
git pull

# build
mvn clean -P prod
mvn package -DskipTests -P prod

# backup
sudo mv /opt/sd-backend.jar /tmp/sd-backend.backup.$(date "+%Y.%m.%d-%H.%M.%S").jar

# deploy
sudo cp target/sd-backend*.jar /opt/sd-backend.jar

# migrate
mvn flyway:repair clean -DskipTests -P prod -Dflyway.user=root -Dflyway.password=MEC2021 -Dflyway.url=jdbc:mysql://localhost:3306/sd_mec_dev
mvn flyway:migrate clean -DskipTests -P prod -Dflyway.user=root -Dflyway.password=MEC2021 -Dflyway.url=jdbc:mysql://localhost:3306/sd_mec_dev

# restart service
sudo service sd restart
```

## Deploy de Frontend##
```bash
root@hostname:~$ git clone https://sd-infra-swnat@bitbucket.org/softwarenatura/sd-ui.git
root@hostname:~$ touch /opt/deploy-fe.sh
root@hostname:~$ chmod +x /opt/deploy-fe.sh
root@hostname:~$ vim /opt/deploy-fe.sh
``` 
```bash
## Disclaimer
## Es te script no viene validaciones, no esta parametrizado, es fragil contra los cambios.
## Es un mientras hasta que esté lista herramienta para CI/CD

export REACT_APP_ENVIRONMENT=demo
export REACT_APP_API_URL=http://10.0.75.97/api
export REACT_APP_PUBLIC_URL=
export PUBLIC_URL=
export REACT_APP_S3_FILE_UPLOAD=https://sd-upload-file.s3.amazonaws.com
export REACT_APP_AUTH_REGION=us-east-1
export REACT_APP_AUTH_USER_POOL_ID=us-east-1_ccbGn9JnF
export REACT_APP_AUTH_USER_POOL_WEB_CLIENT_ID=39pdh5f6bg2cm1arfj1t8hjlnd
export REACT_APP_S3_ASSETS=https://assets-sd.s3-us-west-2.amazonaws.com
export REACT_APP_IS_MEC=true


# checkout branch
cd sd-ui

# build
npm install
npm run build:prod

# backup
sudo rm -r /var/www/html/build/app-old
sudo rm -r /var/www/html/build/app

# deploy
mv build app
sudo mv app /var/www/html/build
```

---
# Checklist
Todas las cosas que sean necesarias borrar