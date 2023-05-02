Los archivos de script de migración DML (data manipulation language) y DDL (data definition language) deben ir por separado.


## El proceso ##

Cada archivo de script será ejecutado por la herramienta flyway.

Si un archivo lanza un error, este será manejado por flyway.

Un error en un archivo DML, genera un rollback para ese archivo.

El log del proceso de migración, será utilizado para ubicación y corrección del error.


## Ejemplo de ejecución ##

Script 1 - archivo ok

Script 2 - archivo con error

Script 3 - archivo ok

El script 2 tuvo error, entonces el proceso se detiene ahí.

Luego de la corrección, la siguiente migración correrá con los archivos (2 y 3).



## DML ##

- INSERTS o UPDATES

No agregar capturas de error, o "ignore" para los inserts. 

Se deben dispar los errores para que sean manejados por flyway.


## DDL ## 

Tener en cuenta que para estos casos, no se genera un rollback, solo se detiene en el error. Toda sentencia previa al error en el mismo archivo es ejecutado.


## En caso de error en la migración ##

El error queda registrado en logs de deploy de la instancia. Se verificará ahí para correcciones.


## Ejemplo de datos del error ## 

SQL State  : 23000

Error Code : 1062

Message    : (conn=232) Duplicate entry 'a' for key 'schemaname.uq_test_name'

Location   : sql\V1_2__insert_no_ok.sql (V1_2__insert_no_ok.sql)

Line       : 2

Statement  : INSERT INTO test (name, subject_id) VALUES ('a', 4)

----------------------------------------

Message 	: mensaje del error.

Location 	: nombre del script sql que contiene el error.

Line      	: número de linea del error.

Statement 	: sentencia que contiene el error.


## Para MEC ## 

- La migración flyway corre con maven. Se agrega el goal "**repair**" previo al goal "**migrate**".


## Para Cloud ## 

- La migración flyway corre con script *bash*. Ejecuta **repair** previo al **migrate**.