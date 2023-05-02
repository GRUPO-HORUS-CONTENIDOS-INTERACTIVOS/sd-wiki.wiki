Se comparan las tablas Original y Converted para obtener algunas estadisticas sobre las diferencias Original: datos que provienen de la fuente Converted: datos transformados que provienen del Data Warehouse


```sql

-- #########################
-- DIMENSION: d_alumno
-- #########################

CREATE OR REPLACE VIEW "test"."consistency_test_d_alumno" 
AS 
  SELECT
  
  (SELECT count(*) AS count
    FROM  sd_asimov_dev.sd_user  WHERE user_type_id = 5)  AS original,

  (SELECT count(*) AS count
    FROM  public.d_alumno  WHERE indicador_fila_actual like 'ACTUAL')  AS converted,

  (SELECT count(*) AS count
    FROM  
		(SELECT 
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
            THEN 'NO DISPONIBLE' ELSE sdu.enrollment_number END
        FROM sd_asimov_dev.sd_user sdu
        WHERE sdu.user_type_id = 5
         
          EXCEPT 
         
          SELECT 
          da.id_alumno_sustituto,
          da.nombre_alumno,
          da.apellido_alumno,
          da.documento_alumno,
          da.email_alumno,
          da.telefono_alumno,
          da.matricula_alumno
         FROM  public.d_alumno AS da 
          WHERE 
          	da.indicador_fila_actual = 'ACTUAL' ) ) AS inoriginal, 
   
  (SELECT count(*) AS count
    FROM  
		( SELECT 
          da.id_alumno_sustituto,
          da.nombre_alumno,
          da.apellido_alumno,
          da.documento_alumno,
          da.email_alumno,
          da.telefono_alumno,
          da.matricula_alumno
         FROM  public.d_alumno AS da 
          WHERE 
          	da.indicador_fila_actual = 'ACTUAL'
         
          EXCEPT 
          
        SELECT 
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
            THEN 'NO DISPONIBLE' ELSE sdu.enrollment_number END
        FROM sd_asimov_dev.sd_user sdu
        WHERE sdu.user_type_id = 5 ) )AS inconverted,
            
   ( SELECT count(*) AS count
    FROM  
		( SELECT 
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
            THEN 'NO DISPONIBLE' ELSE sdu.enrollment_number END
        FROM sd_asimov_dev.sd_user sdu
        WHERE sdu.user_type_id = 5
         
          INTERSECT 
         
          SELECT 
          da.id_alumno_sustituto,
          da.nombre_alumno,
          da.apellido_alumno,
          da.documento_alumno,
          da.email_alumno,
          da.telefono_alumno,
          da.matricula_alumno
         FROM  public.d_alumno AS da 
          WHERE 
          	da.indicador_fila_actual = 'ACTUAL' ) ) AS inboth;

-- #########################
-- DIMENSION: d_docente
-- #########################


CREATE OR REPLACE VIEW "test"."consistency_test_d_docente" 
AS 
  SELECT
  
  (SELECT count(*) AS count
    FROM  sd_asimov_dev.sd_user  WHERE user_type_id = 6)  AS original,

  (SELECT count(*) AS count
    FROM  public.d_docente WHERE indicador_fila_actual like 'ACTUAL')  AS converted,

  (SELECT count(*) AS count
    FROM  
	(SELECT 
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
              THEN 'NO DISPONIBLE' ELSE sdu.phone END
          FROM  sd_asimov_dev.sd_user AS sdu
            WHERE 
           sdu.user_type_id = 6
         
          EXCEPT 
         
          SELECT 
          ddo.id_docente_sustituto,
          ddo.nombre_docente,
          ddo.apellido_docente,
          ddo.documento_docente,
          ddo.email_docente,
          ddo.telefono_docente
         FROM  public.d_docente AS ddo 
          WHERE 
          	ddo.indicador_fila_actual = 'ACTUAL' ) ) AS inoriginal, 
   
  (SELECT count(*) AS count
    FROM  
	 (  SELECT 
          ddo.id_docente_sustituto,
          ddo.nombre_docente,
          ddo.apellido_docente,
          ddo.documento_docente,
          ddo.email_docente,
          ddo.telefono_docente
         FROM  public.d_docente AS ddo 
          WHERE 
          	ddo.indicador_fila_actual = 'ACTUAL' 
         
          EXCEPT 
          
         SELECT 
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
              THEN 'NO DISPONIBLE' ELSE sdu.phone END
          FROM  sd_asimov_dev.sd_user AS sdu
            WHERE 
           sdu.user_type_id = 6 ) )AS inconverted,
            
   ( SELECT count(*) AS count
    FROM  
	( SELECT 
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
              THEN 'NO DISPONIBLE' ELSE sdu.phone END
          FROM  sd_asimov_dev.sd_user AS sdu
            WHERE 
           sdu.user_type_id = 6
         
          INTERSECT 
         
          SELECT 
          ddo.id_docente_sustituto,
          ddo.nombre_docente,
          ddo.apellido_docente,
          ddo.documento_docente,
          ddo.email_docente,
          ddo.telefono_docente
         FROM  public.d_docente AS ddo 
          WHERE 
          	ddo.indicador_fila_actual = 'ACTUAL'  ) ) AS inboth;

-- #########################
-- DIMENSION: d_leccion
-- #########################
CREATE OR REPLACE VIEW "test"."consistency_test_d_leccion" 
AS 
  SELECT
  
  (SELECT count(*) AS count
    FROM  (SELECT 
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
            subs.school_year AS anho_lectivo
          FROM sd_asimov_dev.lesson les 
            INNER JOIN sd_asimov_dev.subject sub ON sub.id = les.subject_id
            INNER JOIN sd_asimov_dev.class cla ON cla.id = les.class_id
            INNER JOIN sd_asimov_dev.unit un ON un.id = cla.unit_id
            INNER JOIN sd_asimov_dev.year ye ON ye.id = un.year_id
            INNER JOIN sd_asimov_dev.subscription subs ON subs.subject_id = sub.id AND subs.year_id = ye.id
            INNER JOIN sd_asimov_dev.section sec ON sec.id = subs.section_id AND sec.year_id = ye.id
            INNER JOIN sd_asimov_dev.school scho ON scho.id = sec.school_id ))  AS original,
    
  (SELECT count(*) AS count
    FROM  public.d_leccion WHERE indicador_fila_actual like 'ACTUAL')  AS converted,
    
  (SELECT count(*) AS count
    FROM  
		(SELECT 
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
            subs.school_year AS anho_lectivo
          FROM sd_asimov_dev.lesson les 
            INNER JOIN sd_asimov_dev.subject sub ON sub.id = les.subject_id
            INNER JOIN sd_asimov_dev.class cla ON cla.id = les.class_id
            INNER JOIN sd_asimov_dev.unit un ON un.id = cla.unit_id
            INNER JOIN sd_asimov_dev.year ye ON ye.id = un.year_id
            INNER JOIN sd_asimov_dev.subscription subs ON subs.subject_id = sub.id AND subs.year_id = ye.id
            INNER JOIN sd_asimov_dev.section sec ON sec.id = subs.section_id AND sec.year_id = ye.id
            INNER JOIN sd_asimov_dev.school scho ON scho.id = sec.school_id 

          EXCEPT 
         
          SELECT 
            dl.id_escuela_sustituto,
            dl.escuela,
            dl.id_grado_sustituto,
            dl.grado,
            dl.secuencia_grado,
            dl.id_seccion_sustituto,
            dl.seccion,
            dl.secuencia_seccion,
            dl.id_unidad_sustituto,
            dl.unidad,
            dl.secuencia_unidad,
            dl.descripcion_unidad,
            dl.id_materia_sustituto,
            dl.materia,
            dl.secuencia_materia,
            dl.id_clase_sustituto,
            dl.clase,
            dl.secuencia_clase,
            dl.id_leccion_sustituto,
            dl.leccion_etiqueta,
            dl.anho_lectivo
         FROM  public.d_leccion AS dl        
          WHERE 
          	dl.indicador_fila_actual = 'ACTUAL' ) ) AS inoriginal, 
            
            
(SELECT count(*) AS count
    FROM  
		(SELECT 
            dl.id_escuela_sustituto,
            dl.escuela,
            dl.id_grado_sustituto,
            dl.grado,
            dl.secuencia_grado,
            dl.id_seccion_sustituto,
            dl.seccion,
            dl.secuencia_seccion,
            dl.id_unidad_sustituto,
            dl.unidad,
            dl.secuencia_unidad,
            dl.descripcion_unidad,
            dl.id_materia_sustituto,
            dl.materia,
            dl.secuencia_materia,
            dl.id_clase_sustituto,
            dl.clase,
            dl.secuencia_clase,
            dl.id_leccion_sustituto,
            dl.leccion_etiqueta,
            dl.anho_lectivo
         FROM  public.d_leccion AS dl        
          WHERE 
          	dl.indicador_fila_actual = 'ACTUAL'
          
           EXCEPT 
          
          SELECT 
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
            subs.school_year AS anho_lectivo
          FROM sd_asimov_dev.lesson les 
            INNER JOIN sd_asimov_dev.subject sub ON sub.id = les.subject_id
            INNER JOIN sd_asimov_dev.class cla ON cla.id = les.class_id
            INNER JOIN sd_asimov_dev.unit un ON un.id = cla.unit_id
            INNER JOIN sd_asimov_dev.year ye ON ye.id = un.year_id
            INNER JOIN sd_asimov_dev.subscription subs ON subs.subject_id = sub.id AND subs.year_id = ye.id
            INNER JOIN sd_asimov_dev.section sec ON sec.id = subs.section_id AND sec.year_id = ye.id
            INNER JOIN sd_asimov_dev.school scho ON scho.id = sec.school_id ) ) AS inconverted,

  (SELECT count(*) AS count
    FROM  
		(SELECT 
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
            subs.school_year AS anho_lectivo
          FROM sd_asimov_dev.lesson les 
            INNER JOIN sd_asimov_dev.subject sub ON sub.id = les.subject_id
            INNER JOIN sd_asimov_dev.class cla ON cla.id = les.class_id
            INNER JOIN sd_asimov_dev.unit un ON un.id = cla.unit_id
            INNER JOIN sd_asimov_dev.year ye ON ye.id = un.year_id
            INNER JOIN sd_asimov_dev.subscription subs ON subs.subject_id = sub.id AND subs.year_id = ye.id
            INNER JOIN sd_asimov_dev.section sec ON sec.id = subs.section_id AND sec.year_id = ye.id
            INNER JOIN sd_asimov_dev.school scho ON scho.id = sec.school_id 

          INTERSECT 
         
          SELECT 
            dl.id_escuela_sustituto,
            dl.escuela,
            dl.id_grado_sustituto,
            dl.grado,
            dl.secuencia_grado,
            dl.id_seccion_sustituto,
            dl.seccion,
            dl.secuencia_seccion,
            dl.id_unidad_sustituto,
            dl.unidad,
            dl.secuencia_unidad,
            dl.descripcion_unidad,
            dl.id_materia_sustituto,
            dl.materia,
            dl.secuencia_materia,
            dl.id_clase_sustituto,
            dl.clase,
            dl.secuencia_clase,
            dl.id_leccion_sustituto,
            dl.leccion_etiqueta,
            dl.anho_lectivo
         FROM  public.d_leccion AS dl        
          WHERE 
          	dl.indicador_fila_actual = 'ACTUAL' ) ) AS inboth;

-- #########################
-- DIMENSION: d_actividad
-- #########################

CREATE OR REPLACE VIEW "test"."consistency_test_d_actividad" 
AS 
  SELECT
  
   (SELECT count(*) AS count
    FROM  (SELECT 
          	 	scho.id AS id_escuela_sustituto,
                ye.id AS id_grado_sustituto,            
                sec.id AS id_seccion_sustituto,
                un.id AS id_unidad_sustituto,
                sub.id AS id_materia_sustituto,
                cla.id AS id_clase_sustituto,
                les.id AS id_leccion_sustituto,
                act.id AS id_actividad_sustituto,
                subs.school_year AS anho_lectivo
      		FROM sd_asimov_dev.activity act
              INNER JOIN sd_asimov_dev.lesson les ON les.id = act.lesson_id
              INNER JOIN sd_asimov_dev.subject sub ON sub.id = les.subject_id
              INNER JOIN sd_asimov_dev.class cla ON cla.id = les.class_id
              INNER JOIN sd_asimov_dev.unit un ON un.id = cla.unit_id
              INNER JOIN sd_asimov_dev.year ye ON ye.id = un.year_id
              INNER JOIN sd_asimov_dev.subscription subs ON subs.subject_id = sub.id AND subs.year_id = ye.id
              INNER JOIN sd_asimov_dev.section sec ON sec.id = subs.section_id AND sec.year_id = ye.id
              INNER JOIN sd_asimov_dev.school scho ON scho.id = sec.school_id  ))  AS original,
    
  	(SELECT count(*) AS count
    	FROM  public.d_actividad WHERE indicador_fila_actual like 'ACTUAL')  AS converted,
        
(SELECT count(*) AS count
    FROM  
		(SELECT 
          	 	scho.id AS id_escuela_sustituto,
                ye.id AS id_grado_sustituto,            
                sec.id AS id_seccion_sustituto,
                un.id AS id_unidad_sustituto,
                sub.id AS id_materia_sustituto,
                cla.id AS id_clase_sustituto,
                les.id AS id_leccion_sustituto,
                act.id AS id_actividad_sustituto,
                subs.school_year AS anho_lectivo
      		FROM sd_asimov_dev.activity act
              INNER JOIN sd_asimov_dev.lesson les ON les.id = act.lesson_id
              INNER JOIN sd_asimov_dev.subject sub ON sub.id = les.subject_id
              INNER JOIN sd_asimov_dev.class cla ON cla.id = les.class_id
              INNER JOIN sd_asimov_dev.unit un ON un.id = cla.unit_id
              INNER JOIN sd_asimov_dev.year ye ON ye.id = un.year_id
              INNER JOIN sd_asimov_dev.subscription subs ON subs.subject_id = sub.id AND subs.year_id = ye.id
              INNER JOIN sd_asimov_dev.section sec ON sec.id = subs.section_id AND sec.year_id = ye.id
              INNER JOIN sd_asimov_dev.school scho ON scho.id = sec.school_id 

          EXCEPT 
         
          SELECT 
            da.id_escuela_sustituto,
            da.id_grado_sustituto,            
            da.id_seccion_sustituto,
            da.id_unidad_sustituto,
            da.id_materia_sustituto,
            da.id_clase_sustituto,
            da.id_leccion_sustituto,
            da.id_actividad_sustituto,
            da.anho_lectivo
         FROM  public.d_actividad AS da        
          WHERE 
          	da.indicador_fila_actual = 'ACTUAL' ) ) AS inoriginal, 
            
            
(SELECT count(*) AS count
    FROM  
		( SELECT 
            da.id_escuela_sustituto,
            da.id_grado_sustituto,            
            da.id_seccion_sustituto,
            da.id_unidad_sustituto,
            da.id_materia_sustituto,
            da.id_clase_sustituto,
            da.id_leccion_sustituto,
            da.id_actividad_sustituto,
            da.anho_lectivo
         FROM  public.d_actividad AS da        
          WHERE 
          	da.indicador_fila_actual = 'ACTUAL'
          
           EXCEPT 
          
          SELECT 
          	 	scho.id AS id_escuela_sustituto,
                ye.id AS id_grado_sustituto,            
                sec.id AS id_seccion_sustituto,
                un.id AS id_unidad_sustituto,
                sub.id AS id_materia_sustituto,
                cla.id AS id_clase_sustituto,
                les.id AS id_leccion_sustituto,
                act.id AS id_actividad_sustituto,
                subs.school_year AS anho_lectivo
      		FROM sd_asimov_dev.activity act
              INNER JOIN sd_asimov_dev.lesson les ON les.id = act.lesson_id
              INNER JOIN sd_asimov_dev.subject sub ON sub.id = les.subject_id
              INNER JOIN sd_asimov_dev.class cla ON cla.id = les.class_id
              INNER JOIN sd_asimov_dev.unit un ON un.id = cla.unit_id
              INNER JOIN sd_asimov_dev.year ye ON ye.id = un.year_id
              INNER JOIN sd_asimov_dev.subscription subs ON subs.subject_id = sub.id AND subs.year_id = ye.id
              INNER JOIN sd_asimov_dev.section sec ON sec.id = subs.section_id AND sec.year_id = ye.id
              INNER JOIN sd_asimov_dev.school scho ON scho.id = sec.school_id ) ) AS inconverted,

  (SELECT count(*) AS count
    FROM  
		(SELECT 
          	 	scho.id AS id_escuela_sustituto,
                ye.id AS id_grado_sustituto,            
                sec.id AS id_seccion_sustituto,
                un.id AS id_unidad_sustituto,
                sub.id AS id_materia_sustituto,
                cla.id AS id_clase_sustituto,
                les.id AS id_leccion_sustituto,
                act.id AS id_actividad_sustituto,
                subs.school_year AS anho_lectivo
      		FROM sd_asimov_dev.activity act
              INNER JOIN sd_asimov_dev.lesson les ON les.id = act.lesson_id
              INNER JOIN sd_asimov_dev.subject sub ON sub.id = les.subject_id
              INNER JOIN sd_asimov_dev.class cla ON cla.id = les.class_id
              INNER JOIN sd_asimov_dev.unit un ON un.id = cla.unit_id
              INNER JOIN sd_asimov_dev.year ye ON ye.id = un.year_id
              INNER JOIN sd_asimov_dev.subscription subs ON subs.subject_id = sub.id AND subs.year_id = ye.id
              INNER JOIN sd_asimov_dev.section sec ON sec.id = subs.section_id AND sec.year_id = ye.id
              INNER JOIN sd_asimov_dev.school scho ON scho.id = sec.school_id

          INTERSECT 
         
           SELECT 
            da.id_escuela_sustituto,
            da.id_grado_sustituto,            
            da.id_seccion_sustituto,
            da.id_unidad_sustituto,
            da.id_materia_sustituto,
            da.id_clase_sustituto,
            da.id_leccion_sustituto,
            da.id_actividad_sustituto,
            da.anho_lectivo
         FROM  public.d_actividad AS da        
          WHERE 
          	da.indicador_fila_actual = 'ACTUAL' ) ) AS inboth;
```