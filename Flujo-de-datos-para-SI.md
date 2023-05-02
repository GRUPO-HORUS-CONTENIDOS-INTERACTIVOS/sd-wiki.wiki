# **Flujo de los datos para SI** #
Siembra Inteligente - update 28/10/2011

## Resumen ##
Los datos siguen el siguiente flujo según cada [enviromenent](https://lucid.app/lucidchart/a8e97e81-0cee-408e-b1a2-6b051acc8841/edit?invitationId=inv_a13d3782-b740-4846-a359-97e936b1e1e7) 

La esquematización del origen de los datos (base de datos SD) y como son representados en el Data Warehouse SI se encuentran en el siguiente [enlace](https://lucid.app/lucidchart/c58db019-bfd7-4636-ab6e-c213cde64552/edit?viewport_loc=-7%2C128%2C1350%2C674%2C3vJmdc-y-mET&invitationId=inv_5473bf08-8619-4b7d-9f0d-2849ed0ccd5d)


## **Entorno ASIMOV DEV** ##

Para acceder a la [Instancia dev](https://asimov.siembradigital.com.py/app/misreportes/reportededesempeno)

**Procedimiento**

1. Para actualizar sd-dev-for-glue utilizar ejecutar el job *Proyecto SI-on-demand-dump-to-csv* desde jenkins con el environmet DEV
2. Seguidamente ejecular el crawler  dev-all-crawler para actualizar el Data Catalog
3. Finalmento ejecutar los ETL Jobs de la siguiente manera: (i) jobs que generan tablas dimensionales (ii) jobs que generan tablas de hechos

sd-asimov-dev(MySQL) -> sd-dev-for-glue(S3) -> siembra-digital-dev-db(Data Catalog) -> si-dhw-dev(Redshift)

### **Base de datos SD:** ###
Nombre: sd-asimov-dev


### **Bucket S3:** ###
Nombre: sd-dev-for-glue

**Folders**

* activity/
* answer/	
* assignment_delivery_log/
* assignment_delivery/
* available_points/
* class/
* flyway_schema_history/
* lesson/
* school/	
* sd_user/
* section_sd_user/
* section/
* study_program/
* subject/
* subscription/
* unit/
* user_request_log/
* user_type/
* year/
* h_desempenho/
* d_actividad/
* d_docente/
* d_alumno/
* d_leccion/
* h_participacion/

### **AWS Glue - Data Catalog:** ###
Nombre: siembra-digital-dev-db

El crawler que crea y actualiza el schema en el data catalog para todas las tablas es *dev-all-crawler*, en caso de ser necesario crear un crawler para una tabla en especifico

Nota: Para crear nuevos crawlers usar el Service role	*awsGlueRole*

### **AWS Glue - ETL JOBs:** ###

* dev-h_desempenho_incremental
* dev-h_participacion_incremental
* dev-d_actividad-incremental
* dev-d_docente_alumno-incremental
* dev-d_lesson_incremental

* dev-h_participacion
* dev-h_desempenho
* dev-d_docente_alumno
* dev-d_lesson
* dev-d_actividad

### **Amazon Redshift - Base de datos SI:** ###
Nombre: si-dhw-dev

## **Entorno PRE-PRODUCCION** ##

Para acceder a la [Instancia Preprod dev](https://preproduccion.siembradigital.com.py/app/)

**Procedimiento**

1. Para actualizar sd-dev-for-glue utilizar ejecutar el job *Proyecto SI-on-demand-dump-to-csv* desde jenkins con el environmet PRE-PRODUCCION
2. Seguidamente ejecular el crawler  dev-all-crawler para actualizar el Data Catalog
3. Finalmento ejecutar los ETL Jobs de la siguiente manera: (i) jobs que generan tablas dimensionales (ii) jobs que generan tablas de hechos

sd-preprod-dev(MySQL) -> sd-preprod-for-glue(S3) -> siembra-digital-preprod-db(Data Catalog) -> si-dhw-preprod(Redshift)

### **Base de datos SD:** ###
Nombre: sd-preprod-dev

### **Bucket S3:** ###
Nombre: sd-preprod-for-glue

**Folders**

* activity/
* answer/	
* assignment_delivery_log/
* assignment_delivery/
* available_points/
* class/
* flyway_schema_history/
* lesson/
* school/	
* sd_user/
* section_sd_user/
* section/
* study_program/
* subject/
* subscription/
* unit/
* user_request_log/
* user_type/
* year/
* h_desempenho/
* d_actividad/
* d_docente/
* d_alumno/
* d_leccion/
* h_participacion/

### **AWS Glue -  Data Catalog:** ###
Nombre: siembra-digital-preprod-db

Nota: Para crear nuevos crawlers usar el Service role	*awsGlueRole*

### **AWS Glue - ETL JOBs**: ###

* preprod-h_desempenho_incremental
* preprod-h_participacion_incremental
* preprod-d_actividad-incremental
* preprod-d_docente_alumno-incremental
* preprod-d_lesson_incremental
* 
* preprod-h_participacion
* preprod-h_desempenho
* preprod-d_docente_alumno
* preprod-d_lesson
* preprod-d_actividad

### Amazon Redshift - Base de datos SI: ###
Nombre: si-dhw-preprod


## **Entorno  PRODUCCION** ##

Para acceder a la [Instancia Prod](https://siembradigital.com.py/)

**Procedimiento**

1. El job de jenkins *Dump de datos a csv* actualiza el bucket S3 de produccion todos los dias de forma automatica en la madrugada
2. Programar el crawler con la misma cadencia que el job de jenkins PENDIENTE
3. Programar los ETL jobs con la misma cadencia PENDIENTE

sd-db (MySQL) -> sd-prod-for-glue (S3) -> (Data Catalog) -> si-dhw (Redshift)

### **Base de datos SD:** ###
Nombre: sd-db (?)

### **Bucket S3:** ###
Nombre: sd-prod-for-glue

**Folders**

* activity/
* answer/	
* assignment_delivery_log/
* assignment_delivery/
* available_points/
* class/
* flyway_schema_history/
* lesson/
* school/	
* sd_user/
* section_sd_user/
* section/
* study_program/
* subject/
* subscription/
* unit/
* user_request_log/
* user_type/
* year/
* h_desempenho/
* d_actividad/
* d_docente/
* d_alumno/

### **AWS Glue - Data Catalog- (PENDIENTE):** ###
	
### **AWS Glue - ETL JOBs  - (PENDIENTE):** ###

* prod-h_desempenho_incremental
* prod-h_participacion_incremental
* prod-d_actividad-incremental
* prod-d_docente_alumno-incremental
* prod-d_lesson_incremental
* 
* prod-h_participacion
* prod-h_desempenho
* prod-d_docente_alumno
* prod-d_lesson
* prod-d_actividad

### **Amazon Redshift - Base de datos SI:** ###
Nombre: si-dhw