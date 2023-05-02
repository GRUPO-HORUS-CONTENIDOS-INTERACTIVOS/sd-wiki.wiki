# Test de Calidad de Datos en columnas para cada tabla del DW (Redshift) #
Los tests de columna realizan pruebas sobre una única columna en las tablas del DW. Estas pruebas suelen ser sencillas, tales como verificar si poseen valores nulos, si los valores almacenados salen del rango prescrito, y si los valores respetan el formato predefinido.

Se espera tener un script que verifique estos casos atendiendo la lógica de negocio de la tabla y registrar estos resultados en una tabla de logs en un schema diferente a public. o escribirlos en un archivo en S3, elegir el camino más sencillo para esta iteración
## Test de Calidad por tabla ##
Existe un query por cada tabla de de la base de datos en Redshifit.
Los queries test de las tablas dimensionales arrojan como resultado: 2 columnas: (i)Identificador de la tabla y (ii)reason, donde reason es un mensaje que indica el error encontrado.
El query de la tabla de hechos desempenho arroja como resultado 5 columnas, donde las primera 4 son los identificadores de las tablas dimensionales y reason.

Nota: en este abordaje no se escribió test para hora y fecha debido a que estas tablas no cambian en un futuro próximo
### Reason options: ###
* missing_XYZ: indica que XYZ es null o esta empty
* duplicate_XYZ: indica que  XYZ esta duplicada
* negative_XYZ: indica que XYZ tiene valor negativo
* outOfRange_XYZ: indica que XYZ está fuera del rango esperado
## Queries de configuración: ##
El output de los queries se guardan en un view en un schema diferente

1. Seleccionar la base de datos

2. Crear el schema


```sql
-- 
create schema if not exists test authorization awsuser;

```
3. Crear las vistas por cada test
### Test de calidad sobre las tablas dimensionales###


-- TEST d_alumno
```sql
CREATE OR REPLACE VIEW "test"."quality_test_d_alumno" 
AS 
 (((((((( SELECT al.id_alumno,
                'missing_nombre' AS reason
         FROM   d_alumno al
         WHERE  al.nombre_alumno IS NULL
                OR al.nombre_alumno::text = ''::text
         UNION ALL
         SELECT al.id_alumno,
                'missing_apellido' AS reason
         FROM   d_alumno al
         WHERE  al.apellido_alumno IS NULL
                OR al.apellido_alumno::text = ''::text)
         UNION ALL
         SELECT al.id_alumno,
                'missing_documento' AS reason
         FROM   d_alumno al
         WHERE  al.documento_alumno IS NULL
                OR al.documento_alumno::text = ''::text)
         UNION ALL
         SELECT al.id_alumno,
                'missing_email' AS reason
         FROM   d_alumno al
         WHERE  al.email_alumno IS NULL
                OR al.email_alumno::text = ''::text)
         UNION ALL
         SELECT al.id_alumno,
                'missing_telefono' AS reason
         FROM   d_alumno al
         WHERE  al.telefono_alumno IS NULL
                OR al.telefono_alumno::text = ''::text)
         UNION ALL
         SELECT al.id_alumno,
                'missing_matricula' AS reason
         FROM   d_alumno al
         WHERE  al.matricula_alumno IS NULL
                OR al.matricula_alumno::text = ''::text)
        UNION ALL
         SELECT al.id_alumno,
                'missing_indicador' AS reason
         FROM   d_alumno al
         WHERE  al.indicador_fila_actual IS NULL
                OR al.indicador_fila_actual::text = ''::text)
         UNION ALL
         SELECT al.id_alumno,
                'negative_matricula' AS reason
         FROM   d_alumno al
         WHERE  al.matricula_alumno::text < 0::text
                AND al.matricula_alumno::text <> ''::text)
         UNION ALL
         SELECT al.id_alumno,
                'missing_username' AS reason
         FROM   d_alumno al
         WHERE  al.nombre_usuario IS NULL
                OR al.nombre_usuario::text = ''::text)
         UNION ALL
         SELECT al.id_alumno,
                'duplicate_matricula' AS reason
         FROM   d_alumno al
                JOIN (SELECT   al.matricula_alumno
                      FROM     d_alumno al
                      GROUP BY al.matricula_alumno
                      HAVING   count(*) > 1) x
                ON x.matricula_alumno::text = al.matricula_alumno::text;

```
-- TEST d_docente
```sql

CREATE OR REPLACE VIEW "test"."quality_test_d_alumno" 
AS 
  ((((((((( SELECT al.id_alumno,
                  'missing_nombre' AS reason
           FROM   d_alumno al
           WHERE  al.nombre_alumno IS NULL
                  OR al.nombre_alumno::text = ''::character varying::text
           UNION ALL
           SELECT al.id_alumno,
                  'missing_apellido' AS reason
           FROM   d_alumno al
           WHERE  al.apellido_alumno IS NULL
                  OR al.apellido_alumno::text = ''::character varying::text)
           UNION ALL
           SELECT al.id_alumno,
                  'missing_documento' AS reason
           FROM   d_alumno al
           WHERE  al.documento_alumno IS NULL
                  OR al.documento_alumno::text = ''::character varying::text)
           UNION ALL
           SELECT al.id_alumno,
                  'missing_email' AS reason
           FROM   d_alumno al
           WHERE  al.email_alumno IS NULL
                  OR al.email_alumno::text = ''::character varying::text)
           UNION ALL
           SELECT al.id_alumno,
                  'missing_telefono' AS reason
           FROM   d_alumno al
           WHERE  al.telefono_alumno IS NULL
                  OR al.telefono_alumno::text = ''::character varying::text)
           UNION ALL
           SELECT al.id_alumno,
                  'missing_matricula' AS reason
           FROM   d_alumno al
           WHERE  al.matricula_alumno IS NULL
                  OR al.matricula_alumno::text = ''::character varying::text)
           UNION ALL
           SELECT al.id_alumno,
                  'missing_indicador' AS reason
           FROM   d_alumno al
           WHERE  al.indicador_fila_actual IS NULL
                  OR al.indicador_fila_actual::text = ''::character varying::text)
           UNION ALL
           SELECT al.id_alumno,
                  'negative_matricula' AS reason
           FROM   d_alumno al
           WHERE  al.matricula_alumno::text < 0::character varying::text
                  AND al.matricula_alumno::text <> ''::character varying::text)
           UNION ALL
           SELECT al.id_alumno,
                  'missing_username' AS reason
           FROM   d_alumno al
           WHERE  al.nombre_usuario IS NULL
                  OR al.nombre_usuario::text = ''::character varying::text)
           UNION ALL
            SELECT al.id_alumno,
                'missing_username' AS reason
         FROM   d_alumno al
         WHERE  al.nombre_usuario IS NULL
                OR al.nombre_usuario::text = ''::text)
         UNION ALL
           SELECT al.id_alumno,
                  'duplicate_matricula' AS reason
           FROM   d_alumno al
                  JOIN (SELECT   al.matricula_alumno
                        FROM     d_alumno al
                        GROUP BY al.matricula_alumno
                        HAVING   count(*) > 1) x
                  ON x.matricula_alumno::text = al.matricula_alumno::text;


```
-- TEST d_actividad
```sql

CREATE OR REPLACE VIEW "test"."quality_test_d_actividad" 
AS 
  (((((((((( SELECT a.id_actividad,
                   'missing_escuela' AS reason
            FROM   d_actividad a
            WHERE  a.escuela IS NULL
                   OR a.escuela::text = ''::character varying::text
            UNION ALL
            SELECT a.id_actividad,
                   'missing_grado' AS reason
            FROM   d_actividad a
            WHERE  a.grado IS NULL
                   OR a.grado::text = ''::character varying::text)
            UNION ALL
            SELECT a.id_actividad,
                   'missing_seccion' AS reason
            FROM   d_actividad a
            WHERE  a.seccion IS NULL
                   OR a.seccion::text = ''::character varying::text)
            UNION ALL
            SELECT a.id_actividad,
                   'missing_unidad' AS reason
            FROM   d_actividad a
            WHERE  a.unidad IS NULL
                   OR a.unidad::text = ''::character varying::text)
            UNION ALL
            SELECT a.id_actividad,
                   'missing_materia' AS reason
            FROM   d_actividad a
            WHERE  a.materia IS NULL
                   OR a.materia::text = ''::character varying::text)
            UNION ALL
            SELECT a.id_actividad,
                   'missing_clase' AS reason
            FROM   d_actividad a
            WHERE  a.clase IS NULL
                   OR a.clase::text = ''::character varying::text)
            UNION ALL
            SELECT a.id_actividad,
                   'missing_leccion' AS reason
            FROM   d_actividad a
            WHERE  a.leccion_etiqueta IS NULL
                   OR a.leccion_etiqueta::text = ''::character varying::text)
    		UNION ALL
            SELECT a.id_actividad,
                   'missing_indicador' AS reason
            FROM   d_actividad a
            WHERE  a.indicador_fila_actual IS NULL
                   OR a.indicador_fila_actual::text = ''::character varying::text)
            UNION ALL
            SELECT a.id_actividad,
                   'missing_actividad' AS reason
            FROM   d_actividad a
            WHERE  a.actividad_etiqueta IS NULL
                   OR a.actividad_etiqueta::text = ''::character varying::text)
            UNION ALL
            SELECT a.id_actividad,
                   'missing_anho_lectivo'::character varying AS reason
            FROM   d_actividad a
            WHERE  a.anho_lectivo IS NULL)
            UNION ALL
            SELECT a.id_actividad,
                   'outOfRange_anho_lectivo'::character varying AS reason
            FROM   d_actividad a
            WHERE  NOT ( a.anho_lectivo >= 2021
                         AND a.anho_lectivo <= 2041 ))
            UNION ALL
            SELECT tablewithcount.id_actividad,
                   'duplicate_row' AS reason
            FROM   (SELECT d_actividad.id_actividad, d_actividad.id_escuela_sustituto, d_actividad.escuela, d_actividad.id_grado_sustituto, d_actividad.grado, d_actividad.secuencia_grado, d_actividad.id_seccion_sustituto, d_actividad.seccion, d_actividad.secuencia_seccion, d_actividad.id_unidad_sustituto, d_actividad.unidad, d_actividad.secuencia_unidad, d_actividad.descripcion_unidad, d_actividad.id_materia_sustituto, d_actividad.materia, d_actividad.secuencia_materia, d_actividad.id_clase_sustituto, d_actividad.clase, d_actividad.secuencia_clase, d_actividad.id_leccion_sustituto,
                           d_actividad.leccion_etiqueta, d_actividad.id_actividad_sustituto, d_actividad.actividad_etiqueta, count(*) OVER(  PARTITION BY d_actividad.escuela, d_actividad.grado, d_actividad.secuencia_grado, d_actividad.seccion, d_actividad.secuencia_seccion, d_actividad.unidad, d_actividad.secuencia_unidad, d_actividad.descripcion_unidad, d_actividad.materia, d_actividad.secuencia_materia, d_actividad.clase, d_actividad.secuencia_clase, d_actividad.leccion_etiqueta, d_actividad.actividad_etiqueta ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS count
                    FROM   d_actividad) tablewithcount
            WHERE  tablewithcount.count > 1;



```
-- TEST d_leccion
```sql
CREATE OR REPLACE VIEW "test"."quality_test_d_leccion" 
AS 
  ((((((((((((((((((((( SELECT l.id_leccion,
                              'missing_id_escuela' AS reason
                       FROM   d_leccion l
                       WHERE  l.id_escuela_sustituto IS NULL
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_escuela' AS reason
                       FROM   d_leccion l
                       WHERE  l.escuela IS NULL
                              OR l.escuela::text = ''::character varying::text)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_id_grado' AS reason
                       FROM   d_leccion l
                       WHERE  l.id_grado_sustituto IS NULL)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_grado' AS reason
                       FROM   d_leccion l
                       WHERE  l.grado IS NULL
                              OR l.grado::text = ''::character varying::text)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_secuencia_grado' AS reason
                       FROM   d_leccion l
                       WHERE  l.secuencia_grado IS NULL)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_id_seccion' AS reason
                       FROM   d_leccion l
                       WHERE  l.id_seccion_sustituto IS NULL)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_seccion' AS reason
                       FROM   d_leccion l
                       WHERE  l.seccion IS NULL
                              OR l.seccion::text = ''::character varying::text)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_secuencia_seccion' AS reason
                       FROM   d_leccion l
                       WHERE  l.secuencia_seccion IS NULL)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_id_unidad' AS reason
                       FROM   d_leccion l
                       WHERE  l.id_unidad_sustituto IS NULL)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_unidad' AS reason
                       FROM   d_leccion l
                       WHERE  l.unidad IS NULL
                              OR l.unidad::text = ''::character varying::text)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_secuencia_unidad' AS reason
                       FROM   d_leccion l
                       WHERE  l.secuencia_unidad IS NULL)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_descripcion_unidad' AS reason
                       FROM   d_leccion l
                       WHERE  l.descripcion_unidad IS NULL
                              OR l.seccion::text = ''::character varying::text)
    				UNION ALL
                       SELECT l.id_leccion,
                              'missing_indicador' AS reason
                       FROM   d_leccion l
                       WHERE  l.indicador_fila_actual IS NULL
                              OR l.indicador_fila_actual::text = ''::character varying::text)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_id_materia' AS reason
                       FROM   d_leccion l
                       WHERE  l.id_materia_sustituto IS NULL)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_materia' AS reason
                       FROM   d_leccion l
                       WHERE  l.materia IS NULL
                              OR l.materia::text = ''::character varying::text)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_secuencia_materia' AS reason
                       FROM   d_leccion l
                       WHERE  l.secuencia_materia IS NULL)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_id_clase' AS reason
                       FROM   d_leccion l
                       WHERE  l.id_clase_sustituto IS NULL)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_clase' AS reason
                       FROM   d_leccion l
                       WHERE  l.clase IS NULL
                              OR l.clase::text = ''::character varying::text)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_secuencia_clase' AS reason
                       FROM   d_leccion l
                       WHERE  l.secuencia_clase IS NULL)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_id_leccion_sustituto' AS reason
                       FROM   d_leccion l
                       WHERE  l.id_leccion_sustituto IS NULL)
                       UNION ALL
                       SELECT l.id_leccion,
                              'missing_anho_lectivo' AS reason
                       FROM   d_leccion l
                       WHERE  l.anho_lectivo IS NULL)
                       UNION ALL
                       SELECT l.id_leccion,
                              'outOfRange_anho_lectivo' AS reason
                       FROM   d_leccion l
                       WHERE  NOT ( l.anho_lectivo >= 2021
                                    AND l.anho_lectivo <= 2041 ))
                       UNION ALL
                       SELECT tablewithcount.id_leccion,
                              'duplicate_row' AS reason
                       FROM   (SELECT d_leccion.id_leccion, d_leccion.id_escuela_sustituto, d_leccion.escuela, d_leccion.id_grado_sustituto, d_leccion.grado, d_leccion.secuencia_grado, d_leccion.id_seccion_sustituto, d_leccion.seccion, d_leccion.secuencia_seccion, d_leccion.id_unidad_sustituto, d_leccion.unidad, d_leccion.secuencia_unidad, d_leccion.descripcion_unidad, d_leccion.id_materia_sustituto, d_leccion.materia, d_leccion.secuencia_materia, d_leccion.id_clase_sustituto, d_leccion.clase, d_leccion.secuencia_clase, d_leccion.id_leccion_sustituto,
                                      d_leccion.leccion_etiqueta, count(*) OVER(  PARTITION BY d_leccion.escuela, d_leccion.grado, d_leccion.secuencia_grado, d_leccion.seccion, d_leccion.secuencia_seccion, d_leccion.unidad, d_leccion.secuencia_unidad, d_leccion.descripcion_unidad, d_leccion.materia, d_leccion.secuencia_materia, d_leccion.clase, d_leccion.secuencia_clase, d_leccion.leccion_etiqueta ROWS BETWEEN UNBOUNDED PRECEDING AND UNBOUNDED FOLLOWING) AS count
                               FROM   d_leccion) tablewithcount
                       WHERE  tablewithcount.count > 1;

```
### Test de calidad sobre las tablas de hechos ###
-- TEST h_desempenho
```sql


CREATE OR REPLACE VIEW test.quality_test_h_desempenho
AS
select id_actividad, id_alumno, id_docente, id_fecha, id_hora, 'missing_IDactividad' as reason
 from h_desempenho  hd where hd.id_actividad is null  

UNION ALL
select id_actividad, id_alumno, id_docente, id_fecha, id_hora, 'missing_IDalumno' as reason
 from h_desempenho hd where hd.id_alumno is null  

UNION ALL
select id_actividad, id_alumno, id_docente, id_fecha, id_hora, 'missing_IDdocente' as reason
 from h_desempenho hd where hd.id_docente is null  

UNION ALL
select id_actividad, id_alumno, id_docente, id_fecha, id_hora, 'missing_IDfecha' as reason
 from h_desempenho hd where hd.id_fecha is null  

UNION ALL
select id_actividad, id_alumno, id_docente, id_fecha, id_hora, 'missing_IDhora' as reason
 from h_desempenho hd where hd.id_hora is null 

UNION ALL
select id_actividad, id_alumno, id_docente, id_fecha, id_hora, 'missinge_totalPuntos' as reason
 from h_desempenho hd  where hd.total_puntos is null 

UNION ALL
select id_actividad, id_alumno, id_docente, id_fecha, id_hora, 'missing_puntoCorrectos' as reason
 from h_desempenho hd where hd.puntos_correctos is null 

UNION ALL
select id_actividad, id_alumno, id_docente, id_fecha, id_hora, 'negative_totalPuntos' as reason
    from h_desempenho hd  where hd.total_puntos < 0 

UNION ALL
select id_actividad, id_alumno, id_docente, id_fecha, id_hora, 'negative_puntoCorrectos' as reason
 from h_desempenho hd where hd.puntos_correctos < 0 
  
UNION ALL
select id_actividad, id_alumno, id_docente, id_fecha, id_hora, 'outOfRange_desempenho' as reason
 from h_desempenho hd where hd.desempenho_porcentaje < 0 or hd.desempenho_porcentaje > 100  ;


```
-- TEST h_participacion
```sql

CREATE OR REPLACE VIEW test.quality_test_h_participacion AS
select id_leccion, id_alumno, id_docente, id_fecha_entrega, id_hora_entrega, 'missing_id_leccion' as reason
from h_participacion  hp where hp.id_leccion is null

UNION ALL
select id_leccion, id_alumno, id_docente, id_fecha_entrega, id_hora_entrega, 'missing_id_alumno' as reason
from h_participacion hp where hp.id_alumno is null

UNION ALL
select id_leccion, id_alumno, id_docente, id_fecha_entrega, id_hora_entrega, 'missing_id_docente' as reason
from h_participacion hp where hp.id_docente is null

UNION ALL
select id_leccion, id_alumno, id_docente, id_fecha_entrega, id_hora_entrega, 'missing_id_fecha' as reason
from h_participacion hp where hp.id_fecha_entrega is null

UNION ALL
select id_leccion, id_alumno, id_docente, id_fecha_entrega, id_hora_entrega, 'missing_id_hora' as reason
from h_participacion hp where hp.id_hora_entrega is null;





```
-- TEST h_presencialidad
```sql
CREATE OR REPLACE VIEW "test"."quality_test_h_presencialidad" 
AS 
      SELECT 
             hp.id_alumno,
             hp.id_fecha,
             hp.total_sesiones,
             'missing_id_alumno' AS reason
     FROM   public.h_presencialidad hp
     WHERE  hp.id_alumno IS NULL
     UNION ALL
     SELECT 
             hp.id_alumno,
             hp.id_fecha,
    		 hp.total_sesiones,
             'missing_id_fecha' AS reason
     FROM   public.h_presencialidad hp
     WHERE  hp.id_fecha IS NULL
     UNION ALL
    SELECT 
             hp.id_alumno,
             hp.id_fecha,
    		 hp.total_sesiones,
             'missing_total_sesiones' AS reason
     FROM   public.h_presencialidad hp
     WHERE  hp.total_sesiones IS NULL
     UNION ALL
     SELECT
	 		hp.id_alumno, 
			hp.id_fecha, 
            hp.total_sesiones,
        	'duplicate_row' AS reason
         FROM "public"."h_presencialidad" hp
         JOIN (SELECT   hp.id_alumno , hp.id_fecha
                      	FROM     "public"."h_presencialidad" hp
                      GROUP BY hp.id_alumno, hp.id_fecha
                      HAVING   
                  		count(*) > 1 
                  ) x
         ON x.id_alumno = hp.id_alumno and hp.id_fecha = hp.id_fecha;






```