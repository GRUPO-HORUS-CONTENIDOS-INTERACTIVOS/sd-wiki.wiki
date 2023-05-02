# Siembra Digital from scratch
La presente guía fue redactada para establecer el conjunto de pasos necesarios para montar un ambiente nuevo de Siembra Digital en caso de ser necesario.
Existen detalles que se obvian, asumiendo de que el ambiente será montado dentro de la infraestructura de AWS de Software Natura ya utilizada y no dentro de una cuenta completamente nueva.

## Despliegue del entorno
Mediante **AWS CloudFormation** es posible generar la infraestructura básica para el proyecto, esto incluye un **EC2 Application Load Balancer** y las instancias **EC2** necesarias para tanto para las ramas **Dev** y **Prototype**.

Las configuraciones necesarias de realizar en el script de CloudFormation básicamente consiste en cambiar el tamaño de la instancia de manera a generar la infraestructura del tamaño adecuado para el ambiente.

Podrían cambiarse otros aspectos como Región, Zona o redes. Pero a efectos prácticos todos los ambientes actualmente se encuentran sin discriminación de estos aspectos sobre una misma VPC.

## Configuración de nombre de dominio
Para la configuración de los endpoints públicos del sistema Siembra Digital, los mismos deben configurarse en **AWS Route 53**. Allí las configuraciones pasan por agregar un subdominio al dominio hosteado dentro del servicio DNS y vincularlo con el Aplication Load Balancer anteriormente creado.

## Creación de esquema de Base de Datos
Probablemente resulte necesaria la creación de una nueva instancia del motor de Base de Datos sobre **AWS RDS**. En caso afirmativo, entonces los pasos son sencillos, pues principalmente es necesario establecer el tamaño de la instancia puesto que el Motor de Base de Datos ya se encuentra definido que es MySQL a nivel del proyecto.

En cualquier caso, es necesario de igual forma crear los esquemas de base de datos para los servicios que se encuentran activos, por lo tanto, son necesarios los siguientes tres esquemas:

* siembradigital
* sd_[AMBIENTE]_prototype
* sd_[AMBIENTE]_dev

## Configuración de Gestión de Usuarios
De la gestión de usuarios se encuentra a cargo **AWS Cognito** es por tal motivo que es necesario generar un nuevo *User Pool* para el nuevo ambiente.

Para ello es necesario definir:

* Autenticación por **nombre de usuario**
* Deshabilitar atributos requeridos
* Actualmente sólamente contraseñas de 8 caracteres como mínimo y todos los opcionales habilitados
* Permitir que sólo los administradores generen contraseñas
* Expirar contraseñas en 60 días
* Generar el App Client ID

## Configuraciones de almacenamiento
Por defecto ya se encuentran creadas las instancias de S3 con los respectivos path para cada ambiente generado y con las políticas de acceso ya de manera preconfigurada sobre los buckets.

Es por ello, que lo necesario refiere únicamente generar el directorio sobre **sd-upload-files**.

## Configuraciones finales
Una vez configurados todos los servicios correspondientes, es posible acceder a los servidores anteriormente generados con CloudFormation. En ellos dependiendo de si son backend o frontend deben configurarse los archivos **.env-cmdrc** o **application.properties**.

Finalizadas estas configuraciones y habiendo desplegado las aplicaciones empaquetadas, el ambiente debería quedar funcional.


