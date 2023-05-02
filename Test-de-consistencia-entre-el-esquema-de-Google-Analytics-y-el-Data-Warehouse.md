# Test de consistencia entre el esquema de Google Analytics y el Data Warehouse #
Se comparan las tablas Original y Converted para obtener algunas estadisticas sobre las diferencias
Original: datos que provienen de la fuente
Converted: datos transformados que provienen del Data Warehouse

```sql
CREATE OR REPLACE VIEW "test"."consistency_test_h_presencialidad" 
AS   
WITH 
InOriginal AS (
    SELECT  
          da.id_alumno,
          df.id_fecha,
          gapv.sessions   
    FROM google_analytics.presencialidad_virtual gapv
    INNER JOIN public.d_fecha df ON to_char(to_date(gapv.active_date, 'YYYYMMDD'),'DD/MM/YYYY') = df.fecha_abreviada
    INNER JOIN public.d_alumno da on gapv.user_id = da.id_alumno_sustituto
       
  	EXCEPT 
  	SELECT * FROM public.h_presencialidad pv 
),
 
InConverted AS (
    SELECT * FROM public.h_presencialidad pv 
  	EXCEPT 
  	SELECT  
          da.id_alumno,
          df.id_fecha,
          gapv.sessions   
    FROM google_analytics.presencialidad_virtual gapv
    INNER JOIN public.d_fecha df ON to_char(to_date(gapv.active_date, 'YYYYMMDD'),'DD/MM/YYYY') = df.fecha_abreviada
    INNER JOIN public.d_alumno da on gapv.user_id = da.id_alumno_sustituto
),
 
InBoth AS (
    SELECT * FROM public.h_presencialidad pv 
  	INTERSECT 
  	SELECT  
          da.id_alumno,
          df.id_fecha,
          gapv.sessions   
    FROM google_analytics.presencialidad_virtual gapv
    INNER JOIN public.d_fecha df ON to_char(to_date(gapv.active_date, 'YYYYMMDD'),'DD/MM/YYYY') = df.fecha_abreviada
    INNER JOIN public.d_alumno da on gapv.user_id = da.id_alumno_sustituto
)
 
SELECT 
    (SELECT COUNT(*)   
    FROM google_analytics.presencialidad_virtual gapv
    INNER JOIN public.d_fecha df ON to_char(to_date(gapv.active_date, 'YYYYMMDD'),'DD/MM/YYYY') = df.fecha_abreviada
    INNER JOIN public.d_alumno da on gapv.user_id = da.id_alumno_sustituto
    ) AS Original,
    (SELECT COUNT(*) FROM public.h_presencialidad)  AS Converted,
    (SELECT COUNT(*) FROM InOriginal) AS InOriginal,
    (SELECT COUNT(*) FROM InConverted)  AS InConverted,
    (SELECT COUNT(*) FROM InBoth)   AS InBoth;
```