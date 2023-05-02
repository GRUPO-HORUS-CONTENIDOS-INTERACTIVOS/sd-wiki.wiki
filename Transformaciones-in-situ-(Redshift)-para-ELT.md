# Transformaciones in situ (Redshift) para ELT #

~~En este documento se listan los scripts SQL para las transformaciones utilizadas en la actualización incremental de las tablas dimensionales y de hechos. Esto trabajo está aún in-progress al 17 Feb 2022 (https://softwarenatura.atlassian.net/browse/SD-8329) y el script puede aún seguir evolucionando (modularización del código en stored-procedures, manejo de excepciones, logging de errores, etc.).~~ El script se encuentra terminado según el ticket mencionado. 

En los stored procedures presentados a continuación se asumen que las tablas de la BD de Siembra Digital es migrada (mediante un servicio de AWS DMS) al esquema **sd_prod_dev**, a partir del cual se toman las tuplas que se utilizan para la actualización incremental de las tablas dimensionales y de hechos.

## Stored Procedure para ELT incremental de tablas dimensionales ##

```sql

CREATE OR REPLACE PROCEDURE ejecutar_elt_incremental_dimensiones() AS
$$
BEGIN

UPDATE dw_admin_tbl
SET elt_dim_last_started = (SELECT getdate());

-- #########################
-- DIMENSION: d_alumno (Usamos SCD Type 2 (Add new row) para actualizar esta dimensión)
-- #########################

	-- Marcar como 'EXPIRADA' filas que fueron modificadas desde la última carga.      
	UPDATE d_alumno
    SET fecha_expiracion_fila = (SELECT GETDATE()), indicador_fila_actual = 'EXPIRADA'
    WHERE indicador_fila_actual = 'ACTUAL'  
          AND id_alumno_sustituto IN
            (
              SELECT DISTINCT sdu.id
              FROM sd_prod_dev.sd_user sdu
              WHERE sdu.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND sdu.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl)
                    AND sdu.user_type_id = 5
            );

    -- Insertar incrementalmente nuevas filas en modo SCD (Type 2).      
    INSERT INTO d_alumno  
    (id_alumno_sustituto, nombre_alumno, apellido_alumno, documento_alumno, email_alumno, telefono_alumno, 
      matricula_alumno, fecha_efectiva_fila, fecha_expiracion_fila, indicador_fila_actual, nombre_usuario)
    SELECT DISTINCT 
        sdu.id, 
        CASE WHEN sdu.name IS NULL OR TRIM(sdu.name) = '' 
            THEN 'NO DISPONIBLE' ELSE sdu.name END, 
        CASE WHEN sdu.lastname IS NULL OR TRIM(sdu.lastname) = '' 
            THEN 'NO DISPONIBLE' ELSE sdu.lastname END, 
        CASE WHEN sdu.document IS NULL OR TRIM(sdu.document) = '' 
            THEN 'NO DISPONIBLE' ELSE sdu.document END, 
        CASE WHEN sdu.email IS NULL OR TRIM(sdu.email) = '' 
            THEN 'NO DISPONIBLE' ELSE sdu.email END, 
        CASE WHEN sdu.phone IS NULL OR TRIM(sdu.phone) = '' 
            THEN 'NO DISPONIBLE' ELSE sdu.phone END, 
        CASE WHEN sdu.enrollment_number IS NULL OR TRIM(sdu.enrollment_number) = '' 
            THEN 'NO DISPONIBLE' ELSE sdu.enrollment_number END,
        (SELECT GETDATE()) AS fecha_efectiva_fila, 
        to_date('2999-12-31 23:59:59', 'YYYY-MM-DD HH24:MI:SS') AS fecha_expiracion_fila,
         'ACTUAL' AS indicador_fila_actual, 
        CASE WHEN sdu.username IS NULL OR TRIM(sdu.username) = '' 
            THEN 'NO DISPONIBLE' ELSE sdu.username END
    FROM sd_prod_dev.sd_user sdu
    WHERE sdu.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
          AND sdu.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl)
          AND sdu.user_type_id = 5;

-- #########################
-- DIMENSION: d_docente (Usamos SCD Type 2 (Add new row) para actualizar esta dimensión)
-- #########################

    -- Marcar como 'EXPIRADA' filas que fueron modificadas desde la última carga.      
    UPDATE d_docente
    SET fecha_expiracion_fila = (SELECT GETDATE()), indicador_fila_actual = 'EXPIRADA'
    WHERE indicador_fila_actual = 'ACTUAL'  
    	  AND id_docente_sustituto IN
          (
            SELECT DISTINCT sdu.id
            FROM sd_prod_dev.sd_user sdu
            WHERE sdu.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                  AND sdu.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl)
                  AND sdu.user_type_id = 6
          );

    -- Insertar incrementalmente nuevas filas en modo SCD (Type 2).      
    INSERT INTO d_docente  
    (id_docente_sustituto, nombre_docente, apellido_docente, documento_docente, email_docente, telefono_docente, 
        fecha_efectiva_fila, fecha_expiracion_fila, indicador_fila_actual, nombre_usuario)
    SELECT DISTINCT 
        sdu.id, 
        CASE WHEN sdu.name IS NULL OR TRIM(sdu.name) = '' 
            THEN 'NO DISPONIBLE' ELSE sdu.name END, 
        CASE WHEN sdu.lastname IS NULL OR TRIM(sdu.lastname) = '' 
            THEN 'NO DISPONIBLE' ELSE sdu.lastname END, 
        CASE WHEN sdu.document IS NULL OR TRIM(sdu.document) = '' 
            THEN 'NO DISPONIBLE' ELSE sdu.document END, 
        CASE WHEN sdu.email IS NULL OR TRIM(sdu.email) = '' 
            THEN 'NO DISPONIBLE' ELSE sdu.email END, 
        CASE WHEN sdu.phone IS NULL OR TRIM(sdu.phone) = '' 
            THEN 'NO DISPONIBLE' ELSE sdu.phone END, 
        (SELECT GETDATE()) AS fecha_efectiva_fila, 
        to_date('2999-12-31 23:59:59', 'YYYY-MM-DD HH24:MI:SS') AS fecha_expiracion_fila,
         'ACTUAL' AS indicador_fila_actual, 
        CASE WHEN sdu.username IS NULL OR TRIM(sdu.username) = '' 
            THEN 'NO DISPONIBLE' ELSE sdu.username END
    FROM sd_prod_dev.sd_user sdu
    WHERE sdu.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
          AND sdu.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl)
          AND sdu.user_type_id = 6;


-- #########################
-- DIMENSION: d_actividad (Usamos SCD Type 2 (Add new row) para actualizar esta dimensión)
-- #########################

    -- Marcar como 'EXPIRADA' filas que fueron modificadas desde la última carga.      
    UPDATE d_actividad
    SET fecha_expiracion_fila = (SELECT GETDATE()), indicador_fila_actual = 'EXPIRADA'
    WHERE indicador_fila_actual = 'ACTUAL'      	  
    	  AND ( id_escuela_sustituto,
                id_grado_sustituto,
                id_seccion_sustituto,
                id_unidad_sustituto,
                id_materia_sustituto,
                id_clase_sustituto,
                id_leccion_sustituto,
                id_actividad_sustituto,
                anho_lectivo)
    IN (
        SELECT 	DISTINCT 		
                scho.id AS id_escuela_sustituto,
                ye.id AS id_grado_sustituto,			
                sec.id AS id_seccion_sustituto,
                un.id AS id_unidad_sustituto,
                sub.id AS id_materia_sustituto,
                cla.id AS id_clase_sustituto,
                les.id AS id_leccion_sustituto,
                act.id AS id_actividad_sustituto,
                subs.school_year AS anho_lectivo
        FROM sd_prod_dev.activity act
        INNER JOIN sd_prod_dev.lesson les ON les.id = act.lesson_id
        INNER JOIN sd_prod_dev.subject sub ON sub.id = les.subject_id
        INNER JOIN sd_prod_dev.class cla ON cla.id = les.class_id
        INNER JOIN sd_prod_dev.unit un ON un.id = cla.unit_id
        INNER JOIN sd_prod_dev.year ye ON ye.id = un.year_id
        INNER JOIN sd_prod_dev.subscription subs ON subs.subject_id = sub.id AND subs.year_id = ye.id
        INNER JOIN sd_prod_dev.section sec ON sec.id = subs.section_id AND sec.year_id = ye.id
        INNER JOIN sd_prod_dev.school scho ON scho.id = sec.school_id 
        WHERE 	(act.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND act.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (les.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND les.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (sub.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND sub.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (cla.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND cla.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (un.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND un.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (ye.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND ye.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (subs.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND subs.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (sec.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND sec.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (scho.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND scho.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
    );

    -- Insertar incrementalmente nuevas filas en modo SCD (Type 2).      
    INSERT INTO d_actividad (id_escuela_sustituto, escuela, id_grado_sustituto, grado,secuencia_grado, 	
        id_seccion_sustituto, seccion, secuencia_seccion, id_unidad_sustituto, unidad,secuencia_unidad, descripcion_unidad, 
        id_materia_sustituto, materia, secuencia_materia, id_clase_sustituto, clase,secuencia_clase, id_leccion_sustituto,
        leccion_etiqueta, id_actividad_sustituto, actividad_etiqueta, anho_lectivo, fecha_efectiva_fila, fecha_expiracion_fila, indicador_fila_actual)
    SELECT 	DISTINCT 		
            scho.id AS id_escuela_sustituto,
            scho.name AS escuela, 
            ye.id AS id_grado_sustituto,
            ye.name AS grado,
            ye.sequence_number AS secuencia_grado,
            sec.id AS id_seccion_sustituto,
            sec.name AS seccion,
            sec.sequence_number AS secuencia_seccion,
            un.id AS id_unidad_sustituto,
            un.name AS unidad,
            un.sequence_number AS secuencia_unidad,
            un.description AS descripcion_unidad,
            sub.id AS id_materia_sustituto,
            sub.name AS materia,
            sub.sequence_number AS secuencia_materia,
            cla.id AS id_clase_sustituto,
            cla.name AS clase,
            cla.sequence_number AS secuencia_clase,
            les.id AS id_leccion_sustituto,
            les.name AS leccion_etiqueta,
            act.id AS id_actividad_sustituto,
            act.id_tag AS actividad_etiqueta,
            subs.school_year AS anho_lectivo,
            (SELECT GETDATE()) AS fecha_efectiva_fila,
            to_date('2999-12-31 23:59:59', 'YYYY-MM-DD HH24:MI:SS') AS fecha_expiracion_fila,
            'ACTUAL' AS indicador_fila_actual       
    FROM sd_prod_dev.activity act
    INNER JOIN sd_prod_dev.lesson les ON les.id = act.lesson_id
    INNER JOIN sd_prod_dev.subject sub ON sub.id = les.subject_id
    INNER JOIN sd_prod_dev.class cla ON cla.id = les.class_id
    INNER JOIN sd_prod_dev.unit un ON un.id = cla.unit_id
    INNER JOIN sd_prod_dev.year ye ON ye.id = un.year_id
    INNER JOIN sd_prod_dev.subscription subs ON subs.subject_id = sub.id AND subs.year_id = ye.id
    INNER JOIN sd_prod_dev.section sec ON sec.id = subs.section_id AND sec.year_id = ye.id
    INNER JOIN sd_prod_dev.school scho ON scho.id = sec.school_id 
    WHERE (act.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND act.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (les.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND les.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (sub.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND sub.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (cla.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND cla.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (un.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND un.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (ye.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND ye.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (subs.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND subs.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (sec.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND sec.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (scho.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND scho.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl));


-- #########################
-- DIMENSION: d_leccion (Usamos SCD Type 2 (Add new row) para actualizar esta dimensión)
-- #########################

    -- Marcar como 'EXPIRADA' filas que fueron modificadas desde la última carga.      
    UPDATE d_leccion
    SET fecha_expiracion_fila = (SELECT GETDATE()), indicador_fila_actual = 'EXPIRADA'
    WHERE indicador_fila_actual = 'ACTUAL'      	  
    	  AND ( id_escuela_sustituto,
                id_grado_sustituto,
                id_seccion_sustituto,
                id_unidad_sustituto,
                id_materia_sustituto,
                id_clase_sustituto,
                id_leccion_sustituto,
                anho_lectivo)
    IN (
        SELECT 	DISTINCT 		
                scho.id AS id_escuela_sustituto,
                ye.id AS id_grado_sustituto,			
                sec.id AS id_seccion_sustituto,
                un.id AS id_unidad_sustituto,
                sub.id AS id_materia_sustituto,
                cla.id AS id_clase_sustituto,
                les.id AS id_leccion_sustituto,
                subs.school_year AS anho_lectivo
        FROM sd_prod_dev.lesson les
        INNER JOIN sd_prod_dev.subject sub ON sub.id = les.subject_id
        INNER JOIN sd_prod_dev.class cla ON cla.id = les.class_id
        INNER JOIN sd_prod_dev.unit un ON un.id = cla.unit_id
        INNER JOIN sd_prod_dev.year ye ON ye.id = un.year_id
        INNER JOIN sd_prod_dev.subscription subs ON subs.subject_id = sub.id AND subs.year_id = ye.id
        INNER JOIN sd_prod_dev.section sec ON sec.id = subs.section_id AND sec.year_id = ye.id
        INNER JOIN sd_prod_dev.school scho ON scho.id = sec.school_id 
        WHERE 	(les.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND les.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (sub.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND sub.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (cla.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND cla.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (un.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND un.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (ye.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND ye.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (subs.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND subs.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (sec.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND sec.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (scho.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND scho.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
    );


    -- Insertar incrementalmente nuevas filas en modo SCD (Type 2).      
    INSERT INTO d_leccion (id_escuela_sustituto, escuela, id_grado_sustituto, grado,secuencia_grado, 	
        id_seccion_sustituto, seccion, secuencia_seccion, id_unidad_sustituto, unidad, secuencia_unidad, 
        descripcion_unidad, 
        id_materia_sustituto, materia, secuencia_materia, id_clase_sustituto, clase,secuencia_clase, id_leccion_sustituto,
        leccion_etiqueta, anho_lectivo, fecha_efectiva_fila, fecha_expiracion_fila, indicador_fila_actual)
    SELECT 	DISTINCT 		
            scho.id AS id_escuela_sustituto,
            scho.name AS escuela, 
            ye.id AS id_grado_sustituto,
            ye.name AS grado,
            ye.sequence_number AS secuencia_grado,
            sec.id AS id_seccion_sustituto,
            sec.name AS seccion,
            sec.sequence_number AS secuencia_seccion,
            un.id AS id_unidad_sustituto,
            un.name AS unidad,
            un.sequence_number AS secuencia_unidad,
            un.description AS descripcion_unidad,
            sub.id AS id_materia_sustituto,
            sub.name AS materia,
            sub.sequence_number AS secuencia_materia,
            cla.id AS id_clase_sustituto,
            cla.name AS clase,
            cla.sequence_number AS secuencia_clase,
            les.id AS id_leccion_sustituto,
            les.name AS leccion_etiqueta,
            subs.school_year AS anho_lectivo,
            (SELECT GETDATE()) AS fecha_efectiva_fila,
            to_date('2999-12-31 23:59:59', 'YYYY-MM-DD HH24:MI:SS') AS fecha_expiracion_fila,
            'ACTUAL' AS indicador_fila_actual       
    FROM sd_prod_dev.lesson les 
    INNER JOIN sd_prod_dev.subject sub ON sub.id = les.subject_id
    INNER JOIN sd_prod_dev.class cla ON cla.id = les.class_id
    INNER JOIN sd_prod_dev.unit un ON un.id = cla.unit_id
    INNER JOIN sd_prod_dev.year ye ON ye.id = un.year_id
    INNER JOIN sd_prod_dev.subscription subs ON subs.subject_id = sub.id AND subs.year_id = ye.id
    INNER JOIN sd_prod_dev.section sec ON sec.id = subs.section_id AND sec.year_id = ye.id
    INNER JOIN sd_prod_dev.school scho ON scho.id = sec.school_id 
    WHERE   (les.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND les.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (sub.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND sub.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (cla.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND cla.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (un.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND un.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (ye.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND ye.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (subs.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND subs.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (sec.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND sec.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl))
                OR (scho.modified_date > (SELECT elt_dim_last_datetime_loaded FROM dw_admin_tbl)
                    AND scho.modified_date <= (SELECT elt_dim_last_started FROM dw_admin_tbl));
 
-- #########################
-- UPDATES IN ADMINISTRATIVE TABLE dw_admin_tbl
-- #########################

UPDATE dw_admin_tbl
SET elt_dim_last_datetime_loaded = elt_dim_last_started,
	elt_dim_last_ended_successfuly = (SELECT getdate());

EXCEPTION WHEN OTHERS THEN
    RAISE INFO 'Error al procesar el ELT incremental para tablas dimensiones. Para más detalles, verificar tabla errors_incremental_elt';
    
    INSERT INTO errors_incremental_elt 
    VALUES ((SELECT GETDATE()), 'Error al procesar el ELT incremental para tablas dimensiones: ' || SQLERRM);
END;
$$ 
LANGUAGE plpgsql;

```

## Stored Procedure para ELT incremental de tablas de hechos ##


```sql

CREATE OR REPLACE PROCEDURE ejecutar_elt_incremental_hechos() AS
$$
BEGIN

UPDATE dw_admin_tbl
SET elt_fact_last_started = (SELECT getdate());

-- #########################
-- FACT TABLE: h_desempenho (Usamos SCD type 1 - Overwrite, usando UPSERT)
-- #########################

    DELETE FROM h_desempenho
    WHERE (	id_actividad,
            id_docente,
            id_alumno)
    IN (
      SELECT DISTINCT da.id_actividad, 
            ddoc.id_docente, 
            dalu.id_alumno
      FROM d_actividad da
      INNER JOIN
      ( SELECT DISTINCT
                  act.id AS id_actividad_sustituto,	
                  les.id AS id_leccion_sustituto,
                  cla.id AS id_clase_sustituto,
                  sub.id AS id_materia_sustituto,
                  un.id AS id_unidad_sustituto,
                  ye.id AS id_grado_sustituto,
                  sec.id AS id_seccion_sustituto,
                  sec.school_id AS id_escuela_sustituto,
                  ad.sd_user_id AS id_alumno,
                  ans.teacher_id AS id_docente
          FROM sd_prod_dev.answer ans
          INNER JOIN sd_prod_dev.activity act ON ans.activity_id = act.id
          INNER JOIN sd_prod_dev.assignment_delivery ad ON ad.id = ans.assignment_delivery_id 
          INNER JOIN sd_prod_dev.lesson les ON les.id = act.lesson_id
          INNER JOIN sd_prod_dev.class cla ON cla.id = les.class_id
          INNER JOIN sd_prod_dev.subject sub ON sub.id = les.subject_id
          INNER JOIN sd_prod_dev.unit un ON un.id = cla.unit_id
          INNER JOIN sd_prod_dev.year ye ON ye.id = un.year_id
          INNER JOIN sd_prod_dev.section_sd_user su ON su.sd_user_id = ad.sd_user_id
          INNER JOIN sd_prod_dev.section sec ON sec.id = su.section_id AND ye.id = sec.year_id
          WHERE   ad.modified_date > (SELECT elt_fact_last_datetime_loaded FROM dw_admin_tbl)
                  AND ad.modified_date <= (SELECT elt_fact_last_started FROM dw_admin_tbl)
          ) a
      ON 	da.id_actividad_sustituto = a.id_actividad_sustituto
          AND da.id_leccion_sustituto = a.id_leccion_sustituto
          AND da.id_clase_sustituto = a.id_clase_sustituto
          AND da.id_materia_sustituto = a.id_materia_sustituto
          AND da.id_unidad_sustituto = a.id_unidad_sustituto
          AND da.id_grado_sustituto = a.id_grado_sustituto
          AND da.id_escuela_sustituto = a.id_escuela_sustituto
          AND da.id_seccion_sustituto = a.id_seccion_sustituto
      INNER JOIN d_alumno dalu on a.id_alumno = dalu.id_alumno_sustituto
      INNER JOIN d_docente ddoc on a.id_docente = ddoc.id_docente_sustituto 
    );

    INSERT INTO h_desempenho (
            id_actividad, 
            id_fecha, 
            id_hora, 
            id_docente, 
            id_alumno, 
            total_puntos,
            puntos_correctos, 
            desempenho_porcentaje)
    SELECT 	da.id_actividad, 
            df.id_fecha, 
            dh.id_hora, 
            ddoc.id_docente, 
            dalu.id_alumno,
            a.total_puntos, 
            a.puntos_correctos, 
            a.desempenho_porcentaje
    FROM d_actividad da
    INNER JOIN
        ( SELECT DISTINCT
                act.id AS id_actividad_sustituto,	
                les.id AS id_leccion_sustituto,
                cla.id AS id_clase_sustituto,
                sub.id AS id_materia_sustituto,
                un.id AS id_unidad_sustituto,
                ye.id AS id_grado_sustituto,
                sec.id AS id_seccion_sustituto,
                sec.school_id AS id_escuela_sustituto,
                TO_CHAR(ad.modified_date, 'DD/MM/YYYY') AS fecha_abreviada,
                TO_CHAR(ad.modified_date, 'HH24:MI:SS') AS hora_sql,
                ad.sd_user_id AS id_alumno,
                ans.available_points AS total_puntos,
                ans.correct_points AS puntos_correctos,
                ans.teacher_id AS id_docente,
                CASE 
                	WHEN ans.available_points=0 THEN NULL 
                    WHEN ans.correct_points is NULL THEN 0 
                    ELSE (CAST(ans.correct_points AS FLOAT) / CAST(ans.available_points AS FLOAT) * 100) END AS 
                    desempenho_porcentaje
        FROM sd_prod_dev.answer ans
        INNER JOIN sd_prod_dev.activity act ON ans.activity_id = act.id
        INNER JOIN sd_prod_dev.assignment_delivery ad ON ad.id = ans.assignment_delivery_id 
        INNER JOIN sd_prod_dev.lesson les ON les.id = act.lesson_id
        INNER JOIN sd_prod_dev.class cla ON cla.id = les.class_id
        INNER JOIN sd_prod_dev.subject sub ON sub.id = les.subject_id
        INNER JOIN sd_prod_dev.unit un ON un.id = cla.unit_id
        INNER JOIN sd_prod_dev.year ye ON ye.id = un.year_id
        INNER JOIN sd_prod_dev.section_sd_user su ON su.sd_user_id = ad.sd_user_id
        INNER JOIN sd_prod_dev.section sec ON sec.id = su.section_id AND ye.id = sec.year_id
        WHERE  	ans.available_points >= 0 
                AND activity_status='REVISADO'
                AND ad.modified_date > (SELECT elt_fact_last_datetime_loaded FROM dw_admin_tbl)
                AND ad.modified_date <= (SELECT elt_fact_last_started FROM dw_admin_tbl)
        ) a
    ON 	da.id_actividad_sustituto = a.id_actividad_sustituto
        AND da.id_leccion_sustituto = a.id_leccion_sustituto
        AND da.id_clase_sustituto = a.id_clase_sustituto
        AND da.id_materia_sustituto = a.id_materia_sustituto
        AND da.id_unidad_sustituto = a.id_unidad_sustituto
        AND da.id_grado_sustituto = a.id_grado_sustituto
        AND da.id_escuela_sustituto = a.id_escuela_sustituto
        AND da.id_seccion_sustituto = a.id_seccion_sustituto
        AND da.indicador_fila_actual = 'ACTUAL'
    INNER JOIN d_fecha df ON a.fecha_abreviada = df.fecha_abreviada
    INNER JOIN d_hora dh ON a.hora_sql = dh.hora_sql
    INNER JOIN d_alumno dalu on a.id_alumno = dalu.id_alumno_sustituto
    INNER JOIN d_docente ddoc on a.id_docente = ddoc.id_docente_sustituto;
  
  
-- #########################
-- FACT TABLE: h_participacion (Usamos SCD type 1 - Overwrite, usando UPSERT)
-- #########################  
  
    DELETE FROM h_participacion
    WHERE (	id_leccion,
            id_docente,
            id_alumno)
    IN (
        SELECT dl.id_leccion,
            ddoc.id_docente,
            dalu.id_alumno
        FROM (
            SELECT DISTINCT 
                sec.id AS id_seccion_sustituto,
                scho.id AS id_escuela_sustituto, 
                ye.id AS id_grado_sustituto,		
                un.id AS id_unidad_sustituto,
                sub.id AS id_materia_sustituto,        
                cla.id AS id_clase_sustituto,
                les.id AS id_leccion_sustituto,
                ad.sd_user_id AS id_alumno_sd
            FROM sd_prod_dev.assignment_delivery ad
            INNER JOIN sd_prod_dev.lesson les ON les.id = ad.lesson_id
            INNER JOIN sd_prod_dev.subject sub ON sub.id = les.subject_id
            INNER JOIN sd_prod_dev.class cla ON cla.id = les.class_id
            INNER JOIN sd_prod_dev.unit un ON un.id = cla.unit_id
            INNER JOIN sd_prod_dev.year ye ON ye.id = un.year_id
            INNER JOIN sd_prod_dev.section_sd_user ssu ON ssu.sd_user_id = ad.sd_user_id
            INNER JOIN sd_prod_dev.section sec ON sec.id = ssu.section_id AND sec.year_id = ye.id 
            INNER JOIN sd_prod_dev.school scho ON scho.id = sec.school_id
            INNER JOIN sd_prod_dev.sd_user su ON su.id = ssu.sd_user_id
            INNER JOIN sd_prod_dev.subscription subsc ON subsc.section_id = ssu.section_id
            WHERE 	ad.modified_date > (SELECT elt_fact_last_datetime_loaded FROM dw_admin_tbl)
                    AND ad.modified_date <= (SELECT elt_fact_last_started FROM dw_admin_tbl)
              ) A
        INNER JOIN (
            SELECT su.id AS id_docente_sd, ssu.section_id AS B_section_id
            FROM sd_prod_dev.sd_user su 
            INNER JOIN sd_prod_dev.section_sd_user ssu ON su.id = ssu.sd_user_id
            WHERE su.user_type_id = 6
        ) B ON A.id_seccion_sustituto = B.B_section_id
        INNER JOIN d_alumno dalu on A.id_alumno_sd = dalu.id_alumno_sustituto
        INNER JOIN d_docente ddoc on B.id_docente_sd = ddoc.id_docente_sustituto
        INNER JOIN d_leccion dl 
            ON 	dl.id_leccion_sustituto = A.id_leccion_sustituto
                AND dl.id_clase_sustituto = A.id_clase_sustituto
                AND dl.id_materia_sustituto = A.id_materia_sustituto
                AND dl.id_unidad_sustituto = A.id_unidad_sustituto
                AND dl.id_grado_sustituto = A.id_grado_sustituto
                AND dl.id_escuela_sustituto = A.id_escuela_sustituto
                AND dl.id_seccion_sustituto = A.id_seccion_sustituto
    );

    INSERT INTO h_participacion (
            id_docente, 
            id_alumno, 
            id_leccion,
            id_fecha_entrega,
            id_hora_entrega)
    SELECT 	ddoc.id_docente,
            dalu.id_alumno,
            dl.id_leccion,
            df.id_fecha,
            dh.id_hora    
    FROM (
        SELECT DISTINCT 
                sec.id AS id_seccion_sustituto,
                scho.id AS id_escuela_sustituto, 
                ye.id AS id_grado_sustituto,		
                un.id AS id_unidad_sustituto,
                sub.id AS id_materia_sustituto,        
                cla.id AS id_clase_sustituto,
                les.id AS id_leccion_sustituto,
                TO_CHAR(ad.modified_date, 'DD/MM/YYYY') AS fecha_abreviada,
                TO_CHAR(ad.modified_date, 'HH24:MI:SS') AS hora_sql,
                ad.sd_user_id AS id_alumno_sd
        FROM sd_prod_dev.assignment_delivery ad
        INNER JOIN sd_prod_dev.lesson les ON les.id = ad.lesson_id
        INNER JOIN sd_prod_dev.subject sub ON sub.id = les.subject_id
        INNER JOIN sd_prod_dev.class cla ON cla.id = les.class_id
        INNER JOIN sd_prod_dev.unit un ON un.id = cla.unit_id
        INNER JOIN sd_prod_dev.year ye ON ye.id = un.year_id
        INNER JOIN sd_prod_dev.section_sd_user ssu ON ssu.sd_user_id = ad.sd_user_id
        INNER JOIN sd_prod_dev.section sec ON sec.id = ssu.section_id AND sec.year_id = ye.id 
        INNER JOIN sd_prod_dev.school scho ON scho.id = sec.school_id
        INNER JOIN sd_prod_dev.sd_user su ON su.id = ssu.sd_user_id
        INNER JOIN sd_prod_dev.subscription subsc ON subsc.section_id = ssu.section_id
        WHERE 	activity_status IN ('REVISADO', 'ENTREGADO', 'REHACER')
                AND ad.modified_date > (SELECT elt_fact_last_datetime_loaded FROM dw_admin_tbl)
                AND ad.modified_date <= (SELECT elt_fact_last_started FROM dw_admin_tbl)
      ) A
    INNER JOIN (
        SELECT su.id AS id_docente_sd, ssu.section_id AS B_section_id
        FROM sd_prod_dev.sd_user su 
        INNER JOIN sd_prod_dev.section_sd_user ssu ON su.id = ssu.sd_user_id
        WHERE su.user_type_id = 6
    ) B ON A.id_seccion_sustituto = B.B_section_id
    INNER JOIN d_fecha df ON A.fecha_abreviada = df.fecha_abreviada
    INNER JOIN d_hora dh ON A.hora_sql = dh.hora_sql
    INNER JOIN d_alumno dalu on A.id_alumno_sd = dalu.id_alumno_sustituto
    INNER JOIN d_docente ddoc on B.id_docente_sd = ddoc.id_docente_sustituto
    INNER JOIN d_leccion dl 
        ON 	dl.id_leccion_sustituto = A.id_leccion_sustituto
            AND dl.id_clase_sustituto = A.id_clase_sustituto
            AND dl.id_materia_sustituto = A.id_materia_sustituto
            AND dl.id_unidad_sustituto = A.id_unidad_sustituto
            AND dl.id_grado_sustituto = A.id_grado_sustituto
            AND dl.id_escuela_sustituto = A.id_escuela_sustituto
            AND dl.id_seccion_sustituto = A.id_seccion_sustituto
            AND dl.indicador_fila_actual = 'ACTUAL';  

-- #########################
-- FACT TABLE: h_presencialidad (Usamos SCD type 1 - Overwrite, usando INSERT)
-- #########################     

INSERT INTO public.h_presencialidad (
        id_alumno, 
    	id_fecha,
  		total_sesiones)
SELECT  
   		da.id_alumno,
        df.id_fecha,
        gapv.sessions   
FROM google_analytics.presencialidad_virtual gapv
INNER JOIN public.d_fecha df ON to_char(to_date(gapv.active_date, 'YYYYMMDD'),'DD/MM/YYYY') = df.fecha_abreviada
INNER JOIN public.d_alumno da on gapv.user_id = da.id_alumno_sustituto
    	AND da.indicador_fila_actual = 'ACTUAL'
where NOT EXISTS (
        SELECT id_alumno, id_fecha, total_sesiones FROM public.h_presencialidad hp 
  			WHERE id_alumno = da.id_alumno
  				AND id_fecha = df.id_fecha
  				AND total_sesiones= gapv.sessions
    );
 
-- #########################
-- UPDATES IN ADMINISTRATIVE TABLE dw_admin_tbl
-- #########################

UPDATE dw_admin_tbl
SET elt_fact_last_datetime_loaded = elt_fact_last_started,
	elt_fact_last_ended_successfuly = (SELECT getdate());

EXCEPTION WHEN OTHERS THEN
    RAISE INFO 'Error al procesar el ELT incremental para tablas de hechos. Para más detalles, verificar tabla errors_incremental_elt';
    
    INSERT INTO errors_incremental_elt 
    VALUES ((SELECT GETDATE()), 'Error al procesar el ELT incremental para tablas de hechos: ' || SQLERRM);
END;
$$ 
LANGUAGE plpgsql;



```