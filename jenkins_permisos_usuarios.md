# Permisos de usuarios para los Jobs en Jenkins

La presente guía fue redactada para establecer el conjunto de pasos necesarios para la creación de permisos de usuarios, esto es necesario para restringir el acceso a algunos Jobs a ciertos usuarios.

# Creación de usuarios

- En su panel de navegación de la izquierda en Jenkins, haga clic en **_Administrar Jenkins_**.
- Haga clic en **_Gestión de usuarios_** y luego haga click en **_Crear usuario_**. Ingrese los datos requeridos para culminar la creación.

## Permisos Basado en Roles.

1. En su panel de navegación de la izquierda en Jenkins, haga clic en **_Administrar Jenkins_**.
2. Busque la sección **_Configuración global de seguridad_**.
3. Buscar la sección **_Authorization_**. Allí, utilizar la opción **_Project-based Matrix Authorization Strategy_**.
4. En **_Administrar Jenkins_**, buscar la sección **_Manage And Assign Roles_**.

> **Nota:** la opción _Manage And assign Roles_ solo será visible luego de habilitarse como se indica en el paso 3.

5. En **_Manage And Assign Roles_**, ingresar en la opción **_Manage roles_**.
6. Para crear un nuevo rol se dispone de 3 opciones, Global, Item(proyecto) y Agente. Agregar inicialmente un nuevo rol con el nombre deseado en la sección Item roles y asignarle los permisos correspondientes. **Ejemplo:** Crear un rol con el nombre **dev** y asignarle los permisos Tarea > Build, Read, View status, cancel. Luego guardar los cambios.

> **Nota:** Para los roles de item(proyecto) y agente, puede establecer un patrón de expresión regular para elementos coincidentes. La expresión regular destinada a hacer coincidir el nombre completo del elemento. Por ejemplo, si configura el campo en dev-.*, el rol coincidirá con todos los trabajos cuyo nombre comience con dev-.

7. Luego, se debe asignar el rol creado a los usuarios correspondientes. En _Administrar Jenkins_, buscar la sección _Manage And Assign Roles_, allí ingresar en la opción _Assign roles_.
8. Asignar un usuario en la sección Item roles con el nombre deseado y asignarle los roles correspondientes.

## Permisos Para Proyectos

1. En  **_Administrar Jenkins_**, buscar la sección **_Manage And Assign Roles_**.
2. En **_Manage And Assign Roles_**, ingresar en la opción **_Manage roles_**.
3. Para poder asignar permisos para acceder solo a un proyecto necesitamos crear un rol que tenga permisos solo para acceder a la carpeta y a sus archivos los cuales están contenidos en él. Primeramente colocaremos el nombre del rol(**Ejemplo: Visualizar_carpeta**) el cual deseamos crear, seguidamente debemos colocar la carpeta a la cual deseamos que ese rol tenga acceso, para esto usamos el símbolo ^ seguido del nombre de la carpeta. **Ejemplo:** ^Carpeta_de_prueba. Luego le damos adherir.
4. Ahora para poder tener acceso a los archivos dentro de la carpeta debemos de colocar un permiso parecido al anterior, pero combinando con una expresión regular para los elementos coincidentes a los archivos que deseamos que se vea. Entonces colocamos el nombre del rol (**Ejemplo: Visualizar_archivos_de_carpeta**) y posteriormente colocamos la expresión ^carpeta y luego la expresión de los archivos que se desean visualizar finalizado con .* . **Ejemplo:** ^Carpeta_de_test/archivo.*
5. Posteriormente se debe asignar ambos roles en la sección de Items al usuario que deseamos que visualize el proyecto, es decir se asigna el rol: **Visualizar_carpeta y el de Visualizar_archivos_de_carpeta**
