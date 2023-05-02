# Configuración del logs de mysql

## Configuración
Configurar el archivo de configuración de mysql para habilitar los logs con el siguiente comando
```bash

sudo vim /etc/mysql/my.cnf
```

Luego de ingresar al archivo, debemos agregar la siguiente configuración

```bash
[mysqld]

log_error = /var/log/mysql/error.log
slow_query_log=1
long_query_time=1
slow_query_log_file=/var/lib/mysql/slow.log
log_output=FILE
```

Luego de agregar la configuración anterior, se debe reiniciar el servicio de mysql para que surjan efecto

```bash
sudo systemctl restart mysql
```

## Rotación de logs
Para que se puedan rotar los logs debemos de crear un archivo en la carpeta /etc/logrotate.d/ con el nombre de
mysqlgeneral.

```bash

sudo vim /etc/logrotate.d/mysqlgeneral
```
En el archivo anteriormente creado debemos colocar la siguiente configuración

```bash
/var/log/mysql/slow-query.log /var/log/mysql/error.log {
        compress
        dateext
        copytruncate
        maxage 365
        dateformat -%Y%m%d%s
        daily
        rotate 7
        notifempty
	noolddir
}
```

