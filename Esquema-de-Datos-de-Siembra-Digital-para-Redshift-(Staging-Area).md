# Esquema de Datos de Siembra Digital para Redshift #

El siguiente esquema de datos es utilizado para las tareas de ELT de Siembra Inteligente. El esquema es utilizado para almacenar los datos que se van creando de manera incremental en la base de datos de Siembra Digital y para dar soporte a las tareas de carga incremental de datos y transformación.

Los datos cargados incrementalmente en este esquema, son posteriormente utilizados para transformarlos al modelo dimensional del data warehouse de Siembra Inteligente, y así poblar las tablas dimensionales y de hechos correspondientes.

```sql


create schema siembra_digital;

CREATE TABLE siembra_digital.activity (
  id int NOT NULL,
  lesson_id int NOT NULL,
  id_tag varchar(100) NOT NULL,
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  UNIQUE (id_tag, lesson_id)
) 
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id, lesson_id);

CREATE TABLE siembra_digital.answer (
  id bigint NOT NULL,
  register_time datetime NOT NULL,
  accomplished smallint,
  available_points smallint ,
  activity_id int NOT NULL,
  correct_points int,
  exercise_type varchar(100) NOT NULL,
  teacher_comments varchar(200),
  teacher_id int ,
  assignment_delivery_id bigint NOT NULL,
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  attempts bigint
 )
 DISTSTYLE all
 COMPOUND SORTKEY (modified_date, id, assignment_delivery_id, activity_id, teacher_id);
 
 
CREATE TABLE siembra_digital.assignment_delivery (
  id bigint NOT NULL,
  activity_status varchar(100) NOT NULL,
  lesson_id int NOT NULL,
  sd_user_id int NOT NULL,
  activity_code varchar(100),
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  UNIQUE (sd_user_id, lesson_id)
 )
 DISTSTYLE all
 COMPOUND SORTKEY (modified_date, id, lesson_id, sd_user_id);
   

CREATE TABLE siembra_digital.available_points (
  id int NOT NULL,
  available_points int NOT NULL,
  section_id int NOT NULL,
  activity_id int NOT NULL,
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  UNIQUE (modified_date, activity_id, section_id)
)
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id, section_id, activity_id);
   

CREATE TABLE siembra_digital.class (
  id int NOT NULL,
  folder varchar(100) NOT NULL,
  name varchar(100) NOT NULL,
  unit_id int,
  sequence_number int NOT NULL,
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  unit_by_subject_id bigint,
  UNIQUE (folder, unit_id),
  UNIQUE (sequence_number, unit_id)
) 
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id, unit_id, unit_by_subject_id);  
  

CREATE TABLE siembra_digital.lesson (
  id int NOT NULL,
  name varchar(100) NOT NULL,
  subject_id int NOT NULL,
  class_id int NOT NULL,
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  UNIQUE (name)
)  
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id, subject_id, class_id);  


CREATE TABLE siembra_digital.school (
  id int NOT NULL,
  name varchar(100) NOT NULL,
  prefix varchar(10),
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  UNIQUE (name)
)
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id);  

CREATE TABLE siembra_digital.school_sd_user (
  id int NOT NULL,
  school_id int NOT NULL,
  sd_user_id int NOT NULL,
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL
)  
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id, school_id, sd_user_id); 

CREATE TABLE siembra_digital.sd_user (
  id int NOT NULL,
  username varchar(100) NOT NULL,
  user_type_id int NOT NULL,
  name varchar(100) NOT NULL,
  lastname varchar(100) NOT NULL,
  document varchar(100),
  email varchar(100),
  phone varchar(100),
  enrollment_number varchar(100),
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  UNIQUE (username)
)
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id, user_type_id); 


CREATE TABLE siembra_digital.section (
  id int NOT NULL,
  school_id int NOT NULL,
  name varchar(100) NOT NULL,
  year_id int,
  label varchar(100) NOT NULL,
  sequence_number int NOT NULL,
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  UNIQUE (school_id, year_id, name),
  UNIQUE (sequence_number, year_id, school_id),
  UNIQUE (school_id, label, year_id)
)
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id, school_id, year_id);
  
  
CREATE TABLE siembra_digital.section_sd_user (
  id int NOT NULL,
  section_id int NOT NULL,
  sd_user_id int NOT NULL,
  created_date datetime,
  modified_date datetime,
  UNIQUE (section_id, sd_user_id)
)
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id, section_id, sd_user_id); 
 

CREATE TABLE siembra_digital.subject (
  id int NOT NULL,
  folder varchar(100) NOT NULL,
  name varchar(100) NOT NULL,
  sequence_number int NOT NULL,
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  UNIQUE (folder),
  UNIQUE (sequence_number)
)
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id); 


CREATE TABLE siembra_digital.subscription (
  id int NOT NULL,
  school_year int NOT NULL,
  section_id int NOT NULL,
  year_id int NOT NULL,
  subject_id int NOT NULL,
  created_date datetime,
  modified_date datetime NOT NULL,
  UNIQUE (school_year, section_id, year_id, subject_id)
)  
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id, section_id, year_id, subject_id); 

  
CREATE TABLE siembra_digital.unit (
  id int NOT NULL,
  name varchar(100) NOT NULL,
  folder varchar(100) NOT NULL,
  year_id int NOT NULL,
  sequence_number int NOT NULL,
  description varchar(100) NOT NULL,
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  UNIQUE (folder, year_id),
  UNIQUE (sequence_number, year_id)
)
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id, year_id); 


CREATE TABLE siembra_digital.unit_by_subject (
  id bigint NOT NULL,
  name varchar(100) NOT NULL,
  folder varchar(100) NOT NULL,
  year_id int NOT NULL,
  subject_id int NOT NULL,
  sequence_number int NOT NULL,
  description varchar(100) NOT NULL,
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  UNIQUE (folder, year_id, subject_id),
  UNIQUE (sequence_number, year_id, subject_id)
)
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id, year_id, subject_id); 


CREATE TABLE siembra_digital.user_type (
  id int NOT NULL,
  name varchar(100) NOT NULL,
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  UNIQUE (name)
) 
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id); 


CREATE TABLE siembra_digital.year (
  id int NOT NULL,
  folder varchar(100) NOT NULL,
  name varchar(100) NOT NULL,
  sequence_number int NOT NULL,
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  UNIQUE (folder),
  UNIQUE (sequence_number)
)
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id); 


CREATE TABLE siembra_digital.year_subject_content (
  id int NOT NULL,
  year_id int NOT NULL,
  subject_id int NOT NULL,
  created_date datetime NOT NULL,
  modified_date datetime NOT NULL,
  UNIQUE (year_id, subject_id)
)
DISTSTYLE all
COMPOUND SORTKEY (modified_date, id, year_id, subject_id);


```