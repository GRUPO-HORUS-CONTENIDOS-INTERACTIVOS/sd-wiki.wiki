# Configuracion para el flujo de ELT del equipo asimov de data science #


### Requisitos para la configuración ###

* Instancia de DMS
* Endpoint Source (RDS)
* Endpoint target (Redshift)
* DMS Tasks
* Configuraciones en la base de datos SOURCE


### Instancia de DMS ###
La instancia **dms.t2.micro** de 1G se utiliza para los procesos de migración de datos entre DB, la version de DMS a utilizar es la 3.4.6 algunas configuraciones que se utilizan a la hora de crear la instancia son: 

* Availability zone (same to SD DB) us-east-1b
* VPC : vpc-057d49b0c51a05a20 

### Endpoint Source (RDS) ###
El endpoint Source es sd-database-preprod el cual es un motor MySQL apuntado a la base de datos de pre producción
Para estas configuraciones infra debe proveer de los siguientes datos y tildar la opción de acceder de forma manual

* url
* Usuario
* Contraseña
* Puerto
* Nombre del schema

### Endpoint target (Redshift) ### 
El endpoint de Target es dw se debe elegir el motor especifico de Amazon Redshift y tildar para acceder de forma manual los siguientes datos deben ser extraidos del cluster: 

* Server Name (url de acceso) 
* Puerto
* Usuario (debe ser de escritura) 
* Contraseña
* Database name
* VPC: vpc-057d49b0c51a05a20 

### DMS Tasks ###

Existen dos tipos de tareas, Full Load, y Ongoing replication en el equipo se decidió tener las dos tareas por separadas una encargada de realizar toda la carga y otra de manejar los datos incrementalmente. 

Para la carga incremental se debe especificar que schema del source se quiere llevar, para esto utilizar el wizard de Table mappings donde podemos especificar que tablas llevar a la otra fuente pero tambien se tiene muchas otras opciones como realizar filtros específicos de algunas columnas o agregar columnas. 

las configuraciones necesarias en la fuente deben ser las siguientes: 

* MySQL binary log to be enabled and set to row.
* El usuario de la fuente debe tener los siguientes permisos : 


```MySQL
'GRANT REPLICATION SLAVE, REPLICATION CLIENT ON *.* TO `username`@`%`'
'GRANT SELECT, CREATE TEMPORARY TABLES, SHOW VIEW ON `schemaName`.* TO `username`@`%`'

```