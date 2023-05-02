# REPLICACIÓN DE BASE DE DATOS #
Guía simple para configurar replicación de Base de Datos y estrategias de Failover Mysql y JDBC URL para los servidores Backend. Para más detalles, utilizar el siguiente [tutorial](https://www.digitalocean.com/community/tutorials/how-to-set-up-replication-in-mysql).




# Configuraciones en la Base de Datos de origen #
Para que su base de datos MySQL de origen comience a replicar datos, debe realizar algunos cambios en su configuración.

1- Abrir el archivo de configuración del servidor MySQL.

```bash

sudo vim /etc/mysql/mysql.conf.d/mysqld.cnf
```

2- Buscar la directiva **bind-address**, reemplazar 127.0.0.1 con la dirección IP del servidor de origen. 

```bash

bind-address            = ${source_server_ip}
```

3- Buscar la directiva **server-id**, descomentar y establecer el valor en **1**. 

```bash

server-id               = 1
```

> **Nota:** Cada servidor en un entorno de replicación, incluido el origen y todas sus réplicas, debe tener su propio server-id único.

4- Buscar la directiva **log_bin**. Esto define el nombre base y la ubicación del archivo de registro binario de MySQL. Descomentar la línea para habilitar el registro binario.

```bash

log_bin                       = /var/log/mysql/mysql-bin.log
```

5- Por último, buscar la directiva **binlog_do_db**. Descomentar y reemplazar por el nombre de la base de datos que desea replicar.

```bash

binlog_do_db          = db
```
6- Reiniciar el servicio de Mysql.

```bash

sudo systemctl restart mysql
```

## Crear un usuario de replicación ##

1- Aplicar la siguiente configuración:

```bash

CREATE USER 'replica_user'@'replica_server_ip' IDENTIFIED WITH mysql_native_password BY 'password';
```
```bash

GRANT REPLICATION SLAVE ON *.* TO 'replica_user'@'replica_server_ip';
```
```bash

FLUSH PRIVILEGES;
```

### Posición y nombre del registro binario ###

Aún con el shell MySQL abierto, ejecutar lo siguiente:
```bash
FLUSH TABLES WITH READ LOCK;
```
```bash
SHOW MASTER STATUS;
```

Salida de ejemplo:
```bash
Output
+------------------+----------+--------------+------------------+-------------------+
| File             | Position | Binlog_Do_DB | Binlog_Ignore_DB | Executed_Gtid_Set |
+------------------+----------+--------------+------------------+-------------------+
| mysql-bin.000001 |      899 | db           |                  |                   |
+------------------+----------+--------------+------------------+-------------------+
1 row in set (0.00 sec)
```

> **Nota:** Esta es la posición desde la que la réplica comenzará a copiar los eventos de la base de datos. Registre el nombre File y el valor Position.


##### Si la fuente no tiene ningún dato existente para migrar #####
- Desbloquear las tablas.
- Crear una nueva base de datos.

##### Si la fuente tiene datos existentes para migrar #####
- Ejecutar un dump desde la fuente.
- Desbloquear tablas.
- Realizar un restore del dump anterior, en el servidor de réplica.

# Configuración de la base de datos réplica #

1- Abrir el archivo de configuración del servidor MySQL.
```bash

sudo vim /etc/mysql/mysql.conf.d/mysqld.cnf
```

2- Buscar la directiva **bind-address**, reemplazar 127.0.0.1 con la dirección IP del servidor de réplica. 
```bash

bind-address            = ${replica_server_ip}
```

> **Nota:** Esto es necesario aplicarlo aquí para que el failover JDBC en el application properties pueda funcionar.

3- Buscar la directiva **server-id**, descomentar y establecer el valor en **2**. 
```bash

server-id               = 2
```

4- A continuación, actualizar los valores de **log_bin** y **binlog_do_db** para que se alineen con los valores que se estableció en el archivo de configuración de la máquina de origen: 
```bash

log_bin                       = /var/log/mysql/mysql-bin.log
binlog_do_db          = db
```

5- Por último, agregar una directiva **relay-log** que defina la ubicación del archivo de registro de retransmisión de la réplica.
```bash

relay-log               = /var/log/mysql/mysql-relay-bin.log
```

6- Reiniciar el servicio de Mysql.
```bash

sudo systemctl restart mysql
```

7- Ingresar al shell de Mysql nuevamente y ejecutar el siguiente comando:
```bash
CHANGE REPLICATION SOURCE TO
SOURCE_HOST='source_server_ip',
SOURCE_USER='nombre del usuario de replica creado',
SOURCE_PASSWORD='password',
SOURCE_LOG_FILE='mysql-bin.000001',
SOURCE_LOG_POS=899;
```

> **Nota:** Reemplazar source_server_ip con la dirección IP de su servidor de origen, replica_user y password debe alinearse con el usuario de replicación que creó y mysql-bin.000001 y 899 debe reflejar las coordenadas de registro binario que se obtuvo con el comando SHOW MASTER STATUS;.

8- A continuación, activar el servidor de réplica y ver el estado:
```bash
START REPLICA;

SHOW REPLICA STATUS\G
```

## Configuración en servidores Backend ##
En los servidores BE, en la configuración del `application.properties` se debe agregar la dirección IP del servidor de réplica en el siguiente parámetro:

```bash
spring.datasource.url=jdbc:mysql://{ip_master_server}:{port},{ip_replica_server}:{port}/{db_name}?failOverReadOnly=true
```

Esta configuración es necesaria para que el servidor de BE pueda utilizar el servidor de réplica Mysql para hacer consultas en caso que el servidor master de Mysql esté inactivo.

## Recomendación: Estrategias de FAILOVER en MYSQL ##
Con la configuración utilizada en esta documentación, donde `master: read/write` y `replica: read-only` se recomienda: 
### Cuando cae master ###
- Es posible utilizar la app (login, navegación, listar clases) pero no realizar entrega de actividades o cualquier acción similar de escritura.
- Se emite alerta del fallo del master por el sistema de monitoreo.
- Se evaluá si se arregla el master manualmente o se le convierte a la replica en master.

### Convertir replica en master ###
Ingresar a la [documentación oficial](https://dev.mysql.com/doc/refman/5.7/en/replication-solutions-switch.html) para los detalles técnicos paso a paso.

- Cambiar la configuración del servidor replica para que no siga replicando y se convierta en master.
- Cambiar el `application.properties` para invertir los direcciones IP de master y replica respectivamente.
> **Nota:** Se debe realizar este paso puesto que la estrategia de JDBC failover utiliza la primera dirección ip asignada como master.

- Utilizar blue/green deployment.
- La app puede volver a realizar escrituras en BD.
- Analizar el Mysql origen para determinar la falla y se lo vuelve a poner operativo.
- Se convierte el Mysql origen en replica para su sincronización.
