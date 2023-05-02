# Resumen #

En este documento presentamos los detalles de los tests de consistencia de datos entre el Data Warehouse (DW) alojado en Redshift y la Base de Datos (BD) de Siembra Digital (SD). El propósito central del test consiste en identificar posibles discrepancias entre los datos almacenados en el DW y aquellos almacenados en la BD de SD. El tipo de test utilizado es el de **Black Box Testing**, en el cual se comparan los datos de entrada tomados de la BD de SD con los datos almacenados en el DW (siguiendo un modelo dimensional de datos), los cuales son producidos por el flujo de Extraction-Transform-Load (ETL) implementados como Jobs en AWS Glue, de Siembra Inteligente (SI).

La Figura 1 presenta el esquema general para la realización de tests de consistencia de datos. Dichos tests son realizados para cada una de las tablas de hechos y dimensionales almacenadas en el DW. El script SQL generado sobre la BD de SD genera como resultado una tabla (archivo CSV) que contiene los datos que deberían estar almacenados en la tabla dimensional o de hecho correspondiente en el DW. Por otro lado, el script SQL generado sobre el DW consiste en una consulta que recupera los datos tal cual se encuentran almacenados en la tabla correspondiente en el DW. En los apartados presentados a continuación, se presentarán en detalles los tests de consistencia realizados junto con los scripts SQL y Jobs (AWS Glue) utilizados para el efecto.

![334431876-Screen Shot 2021-12-17 at 11 33 54](https://user-images.githubusercontent.com/130503579/235765152-5d249cd2-ef36-48ca-a9ef-67fb1ad4afba.png)


**Figura 1.** Esquema para el test de consistencia de datos entre DW y BD de Siembra Digital.

# Test de Consistencia de Datos para la tabla dimensional d_actividad #

Para realizar el test de consistencia de datos de la tabla d_actividad, utilizamos como entrada los datos generados por los siguientes scripts SQL:

**Consulta SQL para la generación de archivo CSV a partir de BD de SD**

```sql
select 
    scho.id as id_escuela_sustituto,
    scho.name as escuela, 
    ye.id as id_grado_sustituto,
    ye.name as grado,
    ye.sequence_number as secuencia_grado,
    sec.id as id_seccion_sustituto,
    sec.name as seccion,
    sec.sequence_number as secuencia_seccion,
    un.id as id_unidad_sustituto,
    un.name as unidad,
    un.sequence_number as secuencia_unidad,
    un.description as descripcion_unidad,
    sub.id as id_materia_sustituto,
    sub.name as materia,
    sub.sequence_number as secuencia_materia,
    cla.id as id_clase_sustituto,
    cla.name as clase,
    cla.sequence_number as secuencia_clase,
    les.id as id_leccion_sustituto,
    les.name as leccion_etiqueta,
    act.id as id_actividad_sustituto,
    act.id_tag as actividad_etiqueta        
from activity act
inner join lesson les on les.id = act.lesson_id
inner join subject sub on sub.id = les.subject_id
inner join class cla on cla.id = les.class_id
inner join unit un on un.id = cla.unit_id
inner join year ye on ye.id = un.year_id
inner join subscription subs on subs.subject_id = sub.id and subs.year_id = ye.id
inner join section sec on sec.id = subs.section_id and sec.year_id = ye.id
inner join school scho on scho.id = sec.school_id
```

**Consulta SQL para la generación de archivo CSV a partir del DW (Redshift)**

```sql
select *
from d_actividad
```

El Job de AWS Glue utilizado para realizar el test de consistencia de datos toma los archivos CSVs creados por ambas consultas presentadas arriba, realiza las comparaciones pertinentes, y produce como resultado un archivo CSV donde se reporta la existencia o no de consistencia entre los datos. Para el caso del test de consistencia de datos de la tabla d_actividad, se utiliza [este Job](https://console.aws.amazon.com/gluestudio/home?region=us-east-1#/editor/job/test-d_actividad/graph). Al inspeccionar este Job, se puede idenificar los buckets S3 desde donde se leen los datos de entrada y donde se escriben los resultados del test.