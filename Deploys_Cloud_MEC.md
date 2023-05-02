# Ejecutar deploys tanto en Siembra Digital como en Contenidos Digitales interactivos. #

## Deploy: CLOUD ##

* Requisitos:

    * Acceso a la VPN de SD cloud.
    * Credenciales en Jenkins.
    * Permisos para acceder a los jobs.
    * Permisos para agregar credenciales a los jobs.

* Pasos a seguir:
    * Leer la documentación del Release del Tag a ser deployado (Si es que lo hubiere).
        * Realizar los cambios en los **FF** (Feature Flags) si los hubiere en las Bases de Datos correspondientes. Este paso puede realizarse al comienzo o al final del deploy.
        * Verificar si hay pasos adicionales y coordinar con los desarrolladores en que momento deberían realizarse dichos pasos.
    * Actualizar credenciales de variables de entorno en los Jobs correspondientes:
        * Ingresar al Nombre del Job. 
        * Ingresar a la parte de credenciales: ![image4.png](https://bitbucket.org/repo/AXy6RAB/images/3383957600-image4.png)

        * Ingresar a las variables creadas solo para el job. Ej: Variables de entorno para el deploy del FE de carga:

        ![image9.png](https://bitbucket.org/repo/AXy6RAB/images/2283794084-image9.png)
       
        * Ingresamos a la carpeta de las credenciales globales del job:
        
         ![image1.png](https://bitbucket.org/repo/AXy6RAB/images/3307338515-image1.png)        

        * A partir de aquí podemos tomar 2 caminos:
            * **Opción 1**: Seleccionamos si deseamos crear una credencial nueva:
                * Elegir el tipo de variable a utilizar.
                * Y seleccionar Save.
            * **Opción 2**: Seleccionamos una credencial que deseamos modificar:
                * Actualizamos los datos.
                * Seleccionamos Save.
            ![image11.png](https://bitbucket.org/repo/AXy6RAB/images/2865392108-image11.png)



    * Ejecutar el deploy correspondiente con el Tag.
    * De haber realizado un cambio en el `application properties` en el BE, debemos ir al servidor de Back End, ir a la carpeta `“/etc/sd/”` y abrir el archivo de `application.properties` con vim o nano. Y se agrega las variables nuevas al servicio de BE.
    * Luego de modificar el `application.properties` se reinicia el servicio utilizando: `“systemctl restart sd.service”`.












# Deploy: MEC #


* Requisitos:

    * Credenciales para acceder la VPN del MEC.
    * Tener FortiClient (https://www.fortinet.com/support/product-downloads).
    * Credenciales en Jenkins.
    * Permisos para acceder a los jobs.
    * Permisos para agregar credenciales a los jobs.

* Pasos a seguir:
    * Leer la documentación del Release del Tag a ser deployado (Si es que lo hubiere).
        * Realizar los cambios en los **FF** (Feature Flags) si los hubiere en las Bases de Datos correspondientes. Este paso puede realizarse al comienzo o al final del deploy.
        * Verificar si hay pasos adicionales y coordinar con los desarrolladores en que momento deberían realizarse dichos pasos.
    * Una vez obtenido el tag se debe acceder al job de deploy:

    ![image2.png](https://bitbucket.org/repo/AXy6RAB/images/2522563838-image2.png)

    * Si se desea actualizar las variables de entorno del Front End debemos actualizar un archivo utilizado para la creación del contenedor de docker. Para actualizar debemos:
        * Entrar a SD-Frontend.
        * Ingresar a la parte de credenciales:
        ![image4.png](https://bitbucket.org/repo/AXy6RAB/images/3383957600-image4.png)

        * Entrar en :

        ![image12.png](https://bitbucket.org/repo/AXy6RAB/images/1725943854-image12.png)

        * Debemos ingresar a:

        ![image1.png](https://bitbucket.org/repo/AXy6RAB/images/1269451974-image1.png)

        * Luego ingresamos al archivo del ambiente donde deseamos cambiar las variables de entorno:
        
        ![image3.png](https://bitbucket.org/repo/AXy6RAB/images/3972766524-image3.png)


        * Seleccionamos `Update`:
       
        ![image8.png](https://bitbucket.org/repo/AXy6RAB/images/1761659438-image8.png)


        * Luego seleccionamos `Replace` y subimos el archivo .env cambiado con sus nuevos valores:

        ![image5.png](https://bitbucket.org/repo/AXy6RAB/images/2287416790-image5.png)

    * Luego de actualizar las variables podemos realizar la construcción  del contenedor colocando el tag y el ambiente a crear.

    ![image10.png](https://bitbucket.org/repo/AXy6RAB/images/1591738707-image10.png)![image10.png](https://bitbucket.org/repo/AXy6RAB/images/1958042836-image10.png)

    * Una vez finalizada la creación del tag, se procede a ingresar a la VPN para poder entrar a los servidores:

    ![image7.png](https://bitbucket.org/repo/AXy6RAB/images/3350729886-image7.png)


    * Una vez conectado a la VPN debemos ir a la instancia(Backend o Frontend). Obs:
        * Testcontenidos tiene credenciales diferentes a la VPN de producción en donde se encuentran Producción Mec y Capacitación.
        * Producción MEC tiene 2 FE y 4 BE. Por ende se debe hacer deploy en cada una de esas instancias.
        * Capacitacion y Testcontenidos solo tienen 1 BE y 1 FE.

    * Los scripts de deploy se utilizan de la siguiente forma:
        * Primeramente debemos cambiarnos a root usando:
             `sudo su`
        * Luego debemos ir a la carpeta raíz del root usando:
            `cd`
        * Posteriormente podemos ejecutar el siguiente script dependiendo de que ambiente estamos:


            `./cedi-update tag-a-ser-deployado (en testcontenidos)`


            `./update-cedi tag-a-ser-deployado (en capacitaciones y prod-mec)`

        * Estos scripts tienen los mismos nombres para BE y FE.
        * Posteriormente de ejecutar el deploy debemos esperar hasta que finalice y la sincronización del FE para realizar un smoke test.


    * Para el smoke test se puede entrar a las cuentas del usuario y probar ingresar a:

         * `https://siembradigital.com.py/`
         * `https://aprendizaje.mec.edu.py/aprendizaje/login`