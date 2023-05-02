# Creación del Data Warehouse de SI - Preprod #
28-09-2021
## Resumen ##
Este documento presenta las tareas a realizar, paso a paso, para la creación del Data Warehouse (DW) de Siembra Inteligente (SI) para pre-producción (preprod). En este documento se aborda solamente la creación y carga inicial del DW. Debido a que este DW tiene el propósito de ser utilizado para pruebas de integración entre Siembra Digital (SD) y SI, no se prevé por el momento realizar tareas de carga incremental de datos sobre la misma.

## Arquitectura General del Pipeline para Data Warehousing ##
La figura presentada a continuación consiste en el  pipeline utilizado como base para el data warehousing que nos permite llevar los datos a partir de la base de datos de SD al DW. Las siguientes secciones presentan paso a paso como los datos fluyen a través de este pipeline.

![3936141023-Sin título](https://user-images.githubusercontent.com/130503579/235765933-af178065-3c79-4600-a932-7985cbabcab2.png)

## Paso 1: Exportación de Datos desde Base de Datos de Siembra Digital - Preprod ##
El primer paso a realizar consiste en la exportación de datos de la base de datos de Siembra Digital (SD) Preprod a AWS S3. En líneas generales, utilizamos S3 como un data lake a partir del cual se realiza todo el pipeline de ETL para la creación del DW de SI preprod. 

En S3, utilizamos el bucket llamado sd-preprod-for-glue (s3://sd-preprod-for-glue) como data lake, en el cual almacenamos tanto los datos exportados desde la base de datos de SD como los resultados del ETL (explicados en la Sección 3 de este documento).

La exportación de la base de datos de SD consiste en lo siguiente: Exportar cada una de las tablas de la base de datos de SD como un archivo independiente CSV. Por ejemplo, la tabla lesson de la BD es exportada como lesson.csv.
Al momento de la escritura de este documento, la exportación la hacemos en forma manual. Se tiene previsto a futuro realizar una exportación automática, o alternativamente, accediendo directamente a la fuente de datos (base de datos preprod MySQL de SD).

Nota: Para crear el CSV para la tabla answer, no incluir la columna content_answer (que es una columna del tipo JSON), ya que posteriormente se generan problemas tanto en S3 como en Data Catalog (Glue).

## Paso 2: Creación del Data Catalog (AWS Glue) ##
A continuación, se utiliza el Data Catalog de AWS Glue para crear un catálogo de las tablas (archivos CSV creados en la sección previa) a ser utilizadas en el proceso de ETL. Para ello, utilizamos un crawler de AWS Glue que permite acceder a cada uno de los archivos CSV previamente creados y generar un catálogo de datos en base a los mismos. El crawler utilizado para el efecto se llama crawler-sd-preprod, y utiliza como fuente de datos el bucket S3 s3://sd-preprod-for-glue.

## Paso 3: Ejecución del proceso ETL ##
Para las tareas de ETL, hemos clonado los jobs ETL utilizados para el DW principal de SI y los hemos adaptado a las fuentes de datos utilizadas en preprod. Los jobs utilizados para el efecto son:

* d_docente_alumno-preprod: Este job permite cargar las tablas dimensionales d_docente y d_alumno del DW.
* d_actividad-prepod: Este job permite cargar la tabla dimensional d_actividad 
* h_desempenho-preprod: Este job permite cargar la tabla de hechos h_desempenho.

Al ejecutar los dos jobs arriba mencionados, se crean automáticamente los directorios d_docente/, d_alumno/, d_actividad/ y h_desempenho/ en el bucket s3://sd-preprod-for-glue. Estos directorios contienen los archivos con los datos a ser cargados en la base de datos Redshift (como explicados en la siguiente sección).
Existen dos tablas dimensionales más en el DW de SI preprod que deben también ser pobladas: d_fecha y d_hora. Como estas tablas son mayormente estáticas y preconstruidas en los data warehouses (en general), simplemente las reutilizamos del DW principal de siembra inteligente. Estas tablas son representadas como archivos CSV (d_fecha.csv y d_hora.csv) en el bucket s3://sd-preprod-for-glue.

NOTA: En primer lugar se deben ejecutar los jobs que generan las tablas dimensionales y luego los jobs que genera la tabla de hechos

## Paso 4: Carga de datos en el DW ##
El paso final consiste en la carga de datos, a partir del bucket S3 (s3://sd-preprod-for-glue), al DW alojado en AWS Redshift (nombre de BD: si_dw_prod). El esquema de la base de datos debe estar pre-creado, tanto para el schema "public" como "backup" (éste último es utilizado para realizar daily backups, de modo a poder hacer rápidamente un rollback en caso de que la carga automática tenga fallas y/o deje el DW principal en un estado inconsistente). 
A continuación, especificamos los comandos de Redshift a ser utilizados para la carga de datos desde S3 a Redshift:


```sql

BEGIN;

-- Se realiza backup de datos actuales antes de realizar loading de nuevos datos.
truncate table backup.bkp_h_desempenho;
truncate table backup.bkp_d_actividad;
truncate table backup.bkp_d_alumno;
truncate table backup.bkp_d_docente;
truncate table backup.bkp_d_fecha;
truncate table backup.bkp_d_hora;
truncate table backup.bkp_d_leccion;
truncate table backup.bkp_h_participacion;

insert into backup.bkp_d_hora
select * from public.d_hora;

insert into backup.bkp_d_fecha
select * from public.d_fecha;

insert into backup.bkp_d_docente
select * from public.d_docente;

insert into backup.bkp_d_alumno
select * from public.d_alumno;

insert into backup.bkp_d_actividad
select * from public.d_actividad;

insert into backup.bkp_h_desempenho
select * from public.h_desempenho;

insert into backup.bkp_h_participacion
select * from public.h_participacion;

insert into backup.bkp_d_leccion
select * from public.d_leccion;

-- Se inicia el proceso de carga de los nuevos datos.
-- En esta carga obviamos las dimensiones d_fecha y d_hora, por ser prácticamente inmutables.
truncate table h_desempenho;
truncate table d_actividad;
truncate table d_alumno;
truncate table d_docente;
truncate table d_leccion;
truncate table h_participacion;

copy d_alumno (id_alumno,nombre_alumno,apellido_alumno,documento_alumno,email_alumno,telefono_alumno,matricula_alumno)
from 's3://etl-jobs-prod-outputs/d_alumno/'
iam_role 'ROL IAM'
explicit_ids
csv
IGNOREHEADER 1;

copy d_docente (id_docente,nombre_docente,apellido_docente,documento_docente,email_docente,telefono_docente)
from 's3://etl-jobs-prod-outputs/d_docente/'
iam_role 'ROL IAM'
explicit_ids
csv
IGNOREHEADER 1;

copy d_actividad (id_actividad_sustituto,actividad_etiqueta,id_escuela_sustituto,escuela,id_seccion_sustituto,seccion,secuencia_seccion,id_grado_sustituto,grado,secuencia_grado,anho_lectivo,id_unidad_sustituto,unidad,secuencia_unidad,descripcion_unidad,id_clase_sustituto,clase,secuencia_clase,id_leccion_sustituto,leccion_etiqueta,id_materia_sustituto,materia,secuencia_materia,id_actividad)
from 's3://etl-jobs-prod-outputs/d_actividad/'
iam_role 'ROL IAM'
explicit_ids
csv
IGNOREHEADER 1;

copy d_leccion (id_leccion,id_escuela_sustituto,escuela,id_seccion_sustituto,seccion,secuencia_seccion,id_grado_sustituto,grado,secuencia_grado,anho_lectivo,id_unidad_sustituto,unidad,secuencia_unidad,descripcion_unidad,id_clase_sustituto,clase,secuencia_clase,id_leccion_sustituto,leccion_etiqueta,id_materia_sustituto,materia,secuencia_materia)
from 's3://etl-jobs-prod-outputs/d_leccion/'
iam_role 'ROL IAM'
explicit_ids
csv
IGNOREHEADER 1;

copy h_desempenho (desempenho_porcentaje,id_docente,id_fecha,id_hora,id_actividad,total_puntos,puntos_correctos,id_alumno)
from 's3://etl-jobs-prod-outputs/h_desempenho/'
iam_role 'ROL IAM'
explicit_ids
csv
IGNOREHEADER 1;

copy h_participacion (id_leccion,id_fecha_entrega,id_hora_entrega,id_alumno,id_docente)
from 's3://etl-jobs-prod-outputs/h_participacion/'
iam_role 'ROL IAM'
explicit_ids
csv
IGNOREHEADER 1;

COMMIT;

```