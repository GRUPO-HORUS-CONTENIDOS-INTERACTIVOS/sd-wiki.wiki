Se deben realizar 3 pasos para esta tarea.

**1 - Backup de Base de Datos**

Este proceso se realiza en forma automática todos los días.

El equipo debe asegurarse de tener el backup para continuar con los siguientes pasos.


**2 - Borrado de tablas operativas**

Este script se debe ejecutar para limpiar datos de las tablas operativas, datos que corresponden al año lectivo anterior.


```sql
SET FOREIGN_KEY_CHECKS=0;SET unique_checks=0;
delete from available_points;
delete from answer;
delete from assignment_delivery;
delete from assignment_delivery_log;
delete from user_request_log;
delete from sd_user;
delete from section;
delete from section_sd_user;
delete from subscription;
delete from school;
delete from user_type_sd_user_school;
SET FOREIGN_KEY_CHECKS=1;SET unique_checks=1;
```

**3 - Carga de usuarios, secciones **

Se hace por ETL o GoogleSheet.

- Cloud - GoogleSheet: borrado e inserción se realiza en el proceso de carga.

- MEC - ETL: borrado e inserción se realiza en el proceso de carga.

Tablas afectadas en este proceso:
- sd_user
- section
- section_sd_user
- subscription

Todas estas tablas deben ser borradas y cargadas en el proceso de carga.

<br/>
**Nota sobre carga de contenidos **

Las siguientes tablas, son cargadas durante el proceso de inserción de contenido, procesado por el equipo de Carga.

- subject
- unit_by_subject
- unit
- class
- lesson
- year_subject_content

Estas cargas son realizadas siguiendo la [documentación](https://docs.google.com/document/d/1RB2u25yRl3rSKP2hj2W7CUnbOx0AB0szEjzw4bTYBNU/edit).