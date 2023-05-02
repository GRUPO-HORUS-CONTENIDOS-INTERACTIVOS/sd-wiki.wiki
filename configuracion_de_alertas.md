Un resumen sobre las alertas configuradas se pueden encontrar en [Sistema de monitoreo](https://bitbucket.org/softwarenatura/sd-wiki/wiki/Monitoreo%20del%20sistema).

# Prerequisitos #

## Notificaciones de alertas ##

En Amazon Simple Notification Service (SNS) se tiene configurado un *topic* para ser utilizado como medio de notificación. El *topic* que utilizamos es **SiembraDigitalMonitoringSystem** el cual tiene la subscripción del grupo de correo **sd-infra@softwarenatura.com**.

# Alertas #

## EC2 ##

En la página de las instancias EC2 se pueden configurar las alertas sobre las mismas. Seleccionar la instancia, click en Actions => Monitor and Troubleshot => Managed CloudWatch alarms. Los nombres de las alertas tienen el formato default-name-**NombreDeLaInstancia**, por ejemplo awsec2-i-041e82536624d3127-GreaterThanOrEqualToThreshold-CPUUtilization-**SdProdDevBack**.
Las alertas que configuramos son:

### CPU Utilization ###

![2251905808-console aws amazon com_ec2_v2_home_region=us-east-1](https://user-images.githubusercontent.com/130503134/235757438-57625bfb-d81c-4af7-82bb-13146c6d3441.png)

### Status check failed (either) ###

![2091065241-console aws amazon com_ec2_v2_home_region=us-east-1 (1)](https://user-images.githubusercontent.com/130503134/235757529-7735dccd-3314-4ede-9a2e-bcd51bb41f8d.png)

## Target groups de ELB ##

### UnHealthy Host ###

Se crea desde la página Alarms de CloudWatch. El nombre de la alerta tiene la forma "**NombreDelTarget** UnHealthyHost", por ejemplo "SdProdDevBack UnHealthyHost".
La métrica para la alerta puede ser buscada manualmente. Un ejemplo de *source* de métrica que usamos para este caso de alerta es el siguiente:

```
#!json

{
    "region": "us-east-1",
    "metrics": [
        [ "AWS/ApplicationELB", "UnHealthyHostCount", "TargetGroup", "targetgroup/sd-prod-dev-back-target/75d98f180a9be41b", "LoadBalancer", "app/sd-prod-alb/66d8003109c3b6d2", "AvailabilityZone", "us-east-1b", { "stat": "Average" } ]
    ],
    "view": "timeSeries",
    "stacked": false,
    "period": 300,
    "annotations": {
        "horizontal": [
            {
                "label": "UnHealthyHostCount >= 1 for 1 datapoints within 5 minutes",
                "value": 1
            }
        ]
    },
    "title": "SdProdDevBack UnHealthyHost"
}
```


## RDS ##

Las alertas en la página de RDS, en la sección Logs & events, Create Alarm. Los nombres de alertas podemos dejar con el valor de defecto.
Las alertas que configuramos son:
Uso CPU: 75% de uso en promedio en 15 minuto.
Número de conexiones: 270 conexiones en 1 minuto (aprox. 80% del número máximo de conexiones).
Deadlock: no terminado