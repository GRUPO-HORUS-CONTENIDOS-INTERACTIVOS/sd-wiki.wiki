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
        * Ingresar a la parte de credenciales: ![3383957600-image4](https://user-images.githubusercontent.com/130503579/236023482-47906e19-99b1-4b8d-9557-9c40038eaaf0.png)


        * Ingresar a las variables creadas solo para el job. Ej: Variables de entorno para el deploy del FE de carga:

        
           ![2283794084-image9](https://user-images.githubusercontent.com/130503579/236023544-3af33345-d11f-4704-8ae1-8a1099051e3c.png)

       
        * Ingresamos a la carpeta de las credenciales globales del job:
        
         
           ![3307338515-image1](https://user-images.githubusercontent.com/130503579/236023594-edc47e8b-eeb9-49ee-bc5f-a8143630309e.png)
 

        * A partir de aquí podemos tomar 2 caminos:
            * **Opción 1**: Seleccionamos si deseamos crear una credencial nueva:
                * Elegir el tipo de variable a utilizar.
                * Y seleccionar Save.
            * **Opción 2**: Seleccionamos una credencial que deseamos modificar:
                * Actualizamos los datos.
                * Seleccionamos Save.
            
               ![2865392108-image11](https://user-images.githubusercontent.com/130503579/236023708-658bb0ca-0b62-4a5f-a400-b29716bd32b6.png)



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
        ![2522563838-image2](https://user-images.githubusercontent.com/130503579/236023804-022cd1f3-510c-40ce-9c69-11132e31739c.png)

    

    * Si se desea actualizar las variables de entorno del Front End debemos actualizar un archivo utilizado para la creación del contenedor de docker. Para actualizar debemos:
        * Entrar a SD-Frontend.
        * Ingresar a la parte de credenciales:
          ![3383957600-image4](https://user-images.githubusercontent.com/130503579/236024025-360a7875-b31f-432d-967e-3682da7a0113.png)


        * Entrar en :
          ![1725943854-image12](https://user-images.githubusercontent.com/130503579/236024102-d5c3de33-8862-460c-ae6f-3f5079d12066.png)



        * Debemos ingresar a:

         ![1269451974-image1](https://user-images.githubusercontent.com/130503579/236024267-9ec0cd37-fb58-4366-afad-a4c5433c5780.png)
       

        * Luego ingresamos al archivo del ambiente donde deseamos cambiar las variables de entorno:
        
      
          ![3972766524-image3](https://user-images.githubusercontent.com/130503579/236024461-9866fd52-62e8-4a1f-b9a1-93168c8a2c40.png)


        * Seleccionamos `Update`:
       
          ![1761659438-image8](https://user-images.githubusercontent.com/130503579/236024584-44d998a9-7de6-4212-a572-e393bf4e8ccb.png)

        
        * Luego seleccionamos `Replace` y subimos el archivo .env cambiado con sus nuevos valores:

      
          ![2287416790-image5](https://user-images.githubusercontent.com/130503579/236024712-5c0c16d4-a53c-4187-abee-7f0412ffae95.png)
 

    * Luego de actualizar las variables podemos realizar la construcción  del contenedor colocando el tag y el ambiente a crear.


          ![1591738707-image10](https://user-images.githubusercontent.com/130503579/236024829-57d5c4e2-c91d-4098-b39b-869ae9a684d1.png)

   
    * Una vez finalizada la creación del tag, se procede a ingresar a la VPN para poder entrar a los servidores:
         ![3350729886-image7](https://user-images.githubusercontent.com/130503579/236024945-256930d3-09ef-41c5-8ff8-297aa1440a45.png)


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