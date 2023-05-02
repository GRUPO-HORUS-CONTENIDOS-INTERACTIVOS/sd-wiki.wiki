Un resumen sobre la [documentación oficial de AWS](https://docs.aws.amazon.com/AmazonCloudWatch/latest/monitoring/install-CloudWatch-Agent-commandline-fleet.html).


# Descargar el paquete del agente de CloudWatch #

Debe instalar el agente en **cada servidor** donde ejecutará el agente. 

## Pasos para descargar el agente ##
En todos los sistemas operativos compatibles, puede descargar e instalar el agente de CloudWatch mediante la línea de comandos con un enlace de descarga de Amazon S3. En las instancias de Siembra Digital se utilizó el comando según **region de S3**, aunque cualquiera de los siguientes comandos son válidos; más detalles a continuación:

| Arquitectura | Plataforma | Enlace de descarga |
| --- | --- | --- |
| x86-64 | Ubuntu | https://s3.amazonaws.com/amazoncloudwatch-agent/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb  |
| | | https://s3.**REGIÓN**.amazonaws.com/amazoncloudwatch-agent-region/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb|

Donde **REGIÓN** corresponde a la región de la instancia. Ejemplo: https://s3.**us-east-1**.amazonaws.com/amazoncloudwatch-agent-us-east-1/ubuntu/amd64/latest/amazon-cloudwatch-agent.deb

> Si ha descargado un paquete DEB en un servidor Linux, cambie al directorio que contiene el paquete y escriba lo siguiente: 

    sudo dpkg -i -E ./amazon-cloudwatch-agent.deb



# ROL DE IAM #

También debe asegurarse de que el rol de IAM adjunto a la instancia tenga adjunta CloudWatchAgentServerPolicy, o **SD-EC2-IAM-Role**; rol creado para instancias de Siembra Digital, el cual también posee roles de CodeDeploy, entre otros.

# Instalación del agente #
## Archivo de configuración ##
Se debe crear un archivo de configuración con las métricas a ser tenidas en cuenta para el agente con el nombre de **config.json**, como ejemplo se muestra la métrica para obtener datos de uso de memoria ram:

```

{
        "agent": {
                  "metrics_collection_interval": 60,
                 "run_as_user": "root"
         },
          "metrics": {
                  "append_dimensions": {
                          "InstanceId": "${aws:InstanceId}"
                  },
                  "metrics_collected": {
                          "mem": {
                                  "measurement": [
                                          "mem_used_percent"
                                  ],      
                                  "metrics_collection_interval": 60
                          }       
                  }
          }
  }
```

Este archivo debe estar ubicado en la ruta: 

    /opt/aws/amazon-cloudwatch-agent/bin/config.json 

## Inicie el agente de CloudWatch con la línea de comandos ##
Para utilizar la línea de comandos para iniciar el agente de CloudWatch en un servidor

1. Copie el archivo de configuración del agente que desea utilizar en el servidor donde va a ejecutar el agente. Anote el nombre de la ruta donde lo va a copiar.

2. En este comando, **-a fetch-config** provoca que el agente cargue la última versión del archivo de configuración del agente de CloudWatch y **-s** inicia el agente.

3. Ejecute el siguiente comando en la consola: 
        
        sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -a fetch-config -m ec2 -s -c file:configuration-file-path


 Reemplace **configuration-file-path** por la ruta al archivo de configuración del agente (la ruta mencionada más arriba).

4. Puedes verificar el estado del servicio/agente con el comando:
        sudo /opt/aws/amazon-cloudwatch-agent/bin/amazon-cloudwatch-agent-ctl -m ec2 -a status


## Agregar un widget explorador con la nueva métrica a un panel de CloudWatch ##
Para agregar un widget explorador de métricas a un panel

1. Abra la consola de CloudWatch en https://console.aws.amazon.com/cloudwatch/.

2. En el panel de navegación, elija Dashboards (Paneles).

3. Elija el nombre del panel al que desea agregar el widget explorador de métricas.

4. Elija Acciones.

5. Seleccione Ver o editar origen.
        
    ```
    Se abrirá una ventana con unas configuraciones en formato .json
    ```

6. Puedes actualizar las configuraciones directamente, agregando los datos de la instancia de la cual se quiere medir el uso de la memoria RAM. **Se debe agregar en la métrica correspondiente**.

    A continuación, se muestra la métrica de uso de memoria RAM:
    
        ...//Métricas anteriores//...
            ...
            {   
                "height": 6,
                "width": 6,
                "y": 24,
                "x": 6,
                "type": "metric",
                "properties": {
                    "view": "timeSeries",
                    "stacked": false,
                    "metrics": [
                        [ "CWAgent", "mem_used_percent", "InstanceId", "aquí va el id de la instancia", { "label": "aquí va el nombre de la instancia" } ],
                        [ "...", "aquí va el id de la instancia", { "label": "aquí va el nombre de la instancia" } ],
                        [ "...", "aquí va el id de la instancia", { "label": "aquí va el nombre de la instancia" } ],
                        [ "...", "i-1234567890", { "label": "Jenkins Server" } ]
                    ],
                    "region": "us-east-1",
                    "title": "RAM Memory Usage"
                }
            }

> Los **"..."** al frente de los **id de instancias** significan que se utilizará los parámetros que se especifican inicialmente, es decir, **"CWAgent", "mem_used_percent", "InstanceId"**, esto para no repetir en cada instancia a agregar en la métrica.

7. Clicar en actualizar.
8. La información de la instancia agregada en el json anterior (Jenkins server) será visible en el widget de uso de memoria RAM. 

![widget_memoria_ram](https://user-images.githubusercontent.com/130503134/235758069-e8526b50-c360-4613-aebd-39a484aff218.png)

9. Si está satisfecho con el widget explorador y el panel, elija Save dashboard (Guardar panel).