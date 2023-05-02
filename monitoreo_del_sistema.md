Para el monitoreo del sistema utilizamos alertas en Amazon CloudWatch.

# Sistema de notificación #

Se usa un *topic* en el servicio Amazon Simple Notification Service (SNS) que sirve como medio de comunicación de las alertas.

El *topic* que utilizamos es **SiembraDigitalMonitoringSystem** y esté envía las notificaciones al grupo de correo **sd-infra@softwarenatura.com**.

# Alertas #

Las alertas notifican cuando pasan al estado **In alarm** u **OK**.

## EC2 ##
* Utilización de CPU: si el consumo promedio de CPU es igual o mayor a 60% por 5 minutos.
* Status check: monitorea si ocurre 1 o más fallos en 5 minutos, y como respuesta su acción automática es reiniciar la instancia. Realiza dos revisiones:
    * System status check: monitorea los sistemas de AWS en los que se ejecuta la instancia.
    * Instance status check: monitorea el software y la configuración de red de la instancia.

## Target groups de ELB ##
Unhealthy host: monitorea si existe *unhealthy hosts* (instancias dentro del *target group*) detrás del balanceador de carga. Si encuentra 5 fallos consecutivos en 30 segundos en la comprobación de estado, el *target host* es considerado *unhealthy*.

Para revisar el estado de las instancias dentro del target se configura un path según el tipo de aplicación que contienen los *targets groups*:

* Frontend: path: /, success code: 200
* Backend: path: /api/swagger-ui/index.html, success code: 200
* Drupal: path: /, success code: 200

## RDS ##

* Utilización de CPU: si el consumo promedio de CPU es igual o mayor a 85% por 15 minutos.
* Database Connections: monitorea si el número de conexiones es igual o mayor a 270 en un minuto. El umbral de conexiones en el que se basa esta alerta se calcula con el 85% del número máximo de conexiones configurado como parámetro en la BD.
* Deadlocks