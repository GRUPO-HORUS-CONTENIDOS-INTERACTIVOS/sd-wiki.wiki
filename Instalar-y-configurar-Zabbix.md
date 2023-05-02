# Instalar Servidor Zabbix #
La guía de instalación oficial es autosuficiente, referirse a: [Documentación](https://www.zabbix.com/download)


---

# Configuraciones en los objetivos de monitoreo #
Instalar el agente de Zabbix

```bash

sudo apt install zabbix-agent
```

Configurar Zabbix modificando el archivo de configuración: ***vim /etc/zabbix/zabbix_agentd.conf***
```bash

...
Server=<NOMBRE O IP DEL SERVIDOR>
...
ServerActive=<NOMBRE O IP DEL SERVIDOR>
...

```

Configurar para que el servicio se inicie al arrancar el equipo y reiniciar el agente:
```bash

sudo systemctl enable zabbix-agent
sudo systemctl restart zabbix-agent
```

---
# Configurar en la interfaz web #
1.  Ir a **Configuration ---> Hosts**
2.  **Create Host**
3.  Completar:
    *  Hostname
    *  Groups (Seleccionar o crear un grupo)
    *  Interfaces (IP o DNS)
4.  En la pestaña Templates y seleccionar el template de acuerdo a la necesidad.
    *  Template OS Linux by Zabbix agent
    *  Template JVM Generic
    *  Template DB MySQL by Zabbix agent
    *  Template App Nginx by Zabbix agent

Para configuraciones de **MySQL** ver: [Documentación](https://www.zabbix.com/la/integrations/mysql)

Para configuraciones de **Nginx** ver: [Documentación](https://www.zabbix.com/la/integrations/nginx)

Para configuraciones de **JVM** agregar en el archivo de servicio:
```bash

-Dcom.sun.management.jmxremote -Dcom.sun.management.jmxremote.rmi.port=<PUERTO> -Dcom.sun.management.jmxremote.port=<PUERTO> -Dcom.sun.management.jmxremote.authenticate=false -Dcom.sun.management.jmxremote.ssl=false -Dcom.sun.management.jmxremote.registry.ssl=false -Djava.rmi.server.hostname=<NOMBRE O IP DEL SERVIDOR>
```