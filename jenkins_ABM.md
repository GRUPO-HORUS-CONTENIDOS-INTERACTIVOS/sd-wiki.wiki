# Jobs ABM de usuarios (Alta, borrado y modificación)

## Proceso de carga_usuarios 
1. Ya una vez dentro del job **carga_usuarios** o **PROD_carga_usuarios** y dentro de la rama **master**, se ingresa 
en el campo **GDOC_ID** el id del google sheet dentro del link y se ve asi: 
```

docs.google.com/spreadsheets/d/**id_del_sheet**/edit?ts=000000#gid=0
```

2. Luego se coloca el código del colegio, que se encuentra en la hoja llamada: **DatosGenerales** en la columna **Prefijo del Colegio** en la fila 2 Ej: AMARILLITO(nombre solo demostrativo, no es el código de un colegio), en **SCHOOL_PREFIX**
3. De acuerdo a en que tipo de job se encuentra, tendremos SD_ENVIRONMENT, en el cual despliega una opción de en que enviroment se desea ejecutar el job, entre las opciones se encuentran: Carga, Test-Revision, Entrenamiento y PreProduccion, se selecciona el enviroment y se prosigue a la siguiente opcion.
>**Nota:** .Si nos encontramos en PROD_carga_usuarios no aparecerá esta opción mencionada en el punto 3
4. Luego se presiona el boton de Build, para realizar el proceso de carga_usuarios.
>**Nota:** .Si algo sale mal, en los cuadros de proceso se pondrá rojo, y se enviará una notificación correspondiente en el canal de developers. 

## Proceso de PROD_change_user_password
1. Una vez dentro del job PROD_change_user_password se coloca el nombre de usuario en **USERNAME**
2. En la **TEMP_PASSWORD** se coloca la contraseña temporal que se desea colocar al usuario anteriormente mencionado
3. Luego se presiona el botón Build.
>**Nota:** .Si algo sale mal, en los cuadros de proceso se pondrá rojo, y se enviará una notificación correspondiente en el canal de developers. 

## Proceso de PROD_disable_user
1. Una vez dentro del job PROD_change_user_password se coloca el nombre de usuario en **USERNAME**
2. En la **TEMP_PASSWORD** se coloca la contraseña temporal que se desea colocar al usuario anteriormente mencionado
3. Luego se presiona el botón Build.
>**Nota:** .Si algo sale mal, en los cuadros de proceso se pondrá rojo, y se enviará una notificación correspondiente en el canal de developers.