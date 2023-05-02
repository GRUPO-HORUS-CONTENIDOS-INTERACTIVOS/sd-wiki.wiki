# Configuración del Servidor #
Para la instalación de los paquetes se utilizó el siguiente script:


```bash
Proceso de instalación de BareOS

Para la instalación se utilizó el script:

#!/bin/sh

# See https://download.bareos.org/bareos/release/
# for applicable releases and distributions

DIST=xUbuntu_20.04
# or
# DIST=Debian_10
# DIST=Debian_9.0
# DIST=xUbuntu_20.04
# DIST=xUbuntu_18.04

RELEASE=release/21
# or
# RELEASE=experimental/nightly

URL=https://download.bareos.org/bareos/$RELEASE/$DIST

# add the Bareos repository
wget -O /etc/apt/sources.list.d/bareos.list $URL/bareos.list

# add package key
wget -q $URL/Release.key -O- | apt-key add -

# install Bareos packages
apt-get update
apt-get install bareos bareos-database-postgresql

```

---

Posteriormente, es necesario:

1. Modificar de acuerdo al hostname o IP

```bash
/etc/bareos/bareos-fd.d/client/myself.conf
/etc/bareos/bareos-dir.d/storage/File.conf
```

2. Configurar para ejecutar al inicio e iniciar el servicio

```bash
systemctl enable bareos-dir
systemctl enable bareos-sd
systemctl enable bareos-fd
systemctl start bareos-dir
systemctl start bareos-sd
systemctl start bareos-fd
```

---
## Configuraciones de BareOS ##

Es necesario crear las configuraciones de BareOS para la interfaz web. En el primer archivo, se establecen las credenciales para el usuario administrador de la interfaz web:

```bash
vim /etc/bareos/bareos-dir.d/console/admin.conf
Console {
  Name = "admin"
  Password = "secret"
  Profile = "webui-admin"
  TlsEnable = false
}
```

Posteriormente, resulta necesario modificar el archivo ***/etc/bareos-webui/directors.ini*** en donde se debe cambiar ***diraddress*** por la dirección IP.

---
## Configuraciones del Job de File Uploads ##

### Instalación del cliente###
En el servidor que será objetivo del job del backup, o cliente, se debe instalar los componentes de BareOS necesarios:


```bash
vim install-bareos-client.sh
#!/bin/sh

# See https://download.bareos.org/bareos/release/
# for applicable releases and distributions

DIST=xUbuntu_20.04
# or
# DIST=Debian_10
# DIST=Debian_9.0
# DIST=xUbuntu_20.04
# DIST=xUbuntu_18.04

RELEASE=release/21
# or
# RELEASE=experimental/nightly

URL=https://download.bareos.org/bareos/$RELEASE/$DIST

# add the Bareos repository
wget -O /etc/apt/sources.list.d/bareos.list $URL/bareos.list

# add package key
wget -q $URL/Release.key -O- | apt-key add -

# install Bareos packages
apt-get update
apt install bareos-filedaemon
```

Posterior a la instalación, se requiere ajustar los archivos de configuración en ***/etc/bareos/bareos-fd.d/client/myself.conf***

En el **servidor** es necesario ejecutar el comando **bconsole** y ejecutar:

```bash
configure add client name=file-server address={IP} password={PASSWORD}
```

De esta salida se debe configurar en el **cliente** de acuerdo al output ***/etc/bareos/bareos-fd.d/director/bareos-dir.conf***

---

### Configuraciones BareOS para FileUploads ###

1. Primero es necesario crear la configuración del file set, en donde se describe qué se hará backup y cómo (plugin).

```bash
vim /etc/bareos/bareos-dir.d/fileset/file-upload.conf
FileSet {
  Name = "File-Upload"
  Description = "Archivos de FileUpload"
  Include {
    Options {
      Compression=GZIP
      signature=SHA1
    }
    File = /mnt/file_upload_cedi
  }
}
```

2. Posteriormente se define el schedule con el que se ejecutará el proceso de backup.


```bash
vim /etc/bareos/bareos-dir.d/schedule/FileUploadCycle.conf
Schedule {
  Name = "FileUploadCycle"
  Run = Level=Full sun at 2:05
  Run = Level=Incremental mon-sat at 2:05
}
```

3. Luego se realiza el JobDef, en donde se describe todo el proceso del Job.


```bash
vim /etc/bareos/bareos-dir.d/jobdefs/FileUpload.conf
JobDefs {
  Name = "FileUploadJobDef"
  Type = Backup
  Level = Incremental
  Client = bareos-fd
  FileSet = "File-Upload"                     # selftest fileset
  Schedule = "FileUploadCycle"
  Storage = File
  Messages = Standard
  Pool = Incremental
  Priority = 10
  Write Bootstrap = "/var/lib/bareos/%c.bsr"
  Full Backup Pool = Full                  # write Full Backups into "Full" Pool
  Differential Backup Pool = Differential  # write Diff Backups into "Differential" Pool
  Incremental Backup Pool = Incremental    # write Incr Backups into "Incremental" Pool
}
```

4. Finalmente se define el Job en el archivo de configuración


```bash
vim /etc/bareos/bareos-dir.d/job/
Job {
  Name = "file-upload-files"
  JobDefs = "FileUploadJobDef"
  Client = "172.17.0.12"
}
```

---

## Configuraciones para MySQL ##

Actualmente en el servidor de backup se encuentra configurado un cron-job de MySQL para realizar el backup remoto al servidor. Se detalla a continuación:

```bash
crontab -e
0 0 * * * /usr/bin/mysqldump --defaults-file=/root/.my.cnf -h 172.17.0.10 sd_mec_prod | gzip -9 -c > /mnt/file_upload_backup_contenido_prod/mysql/sd_mec_prod-`date +"%d-%m-%Y"`.sql.gz
0 3 * * * /usr/bin/rm -f /mnt/file_upload_backup_contenido_prod/mysql/*.gz
```

### Configuraciones en de BareOS para MySQL ###


1. Primero es necesario crear la configuración del file set, en donde se describe qué se hará backup y cómo (plugin).

```bash
vim /etc/bareos/bareos-dir.d/fileset/mysql-prod-db.conf
FileSet {
  Name = "mysql-prod-db"
  Description = "MYSQL Dumps"
  Include {
    Options {
      Compression=GZIP
      signature=SHA1
    }
    File = /mnt/file_upload_backup_contenido_prod/mysql/
  }
}
```

2. Posteriormente se define el schedule con el que se ejecutará el proceso de backup.


```bash
vim /etc/bareos/bareos-dir.d/schedule/MySQLProdCycle.conf
Schedule {
  Name = "MySQLProdCycle"
  Run = Level=Full sun-sat at 1:35
}
```

3. Luego se realiza el JobDef, en donde se describe todo el proceso del Job.


```bash
vim /etc/bareos/bareos-dir.d/jobdefs/MySQLProd.conf
JobDefs {
  Name = "MySQLProdJobDef"
  Type = Backup
  Level = Full
  Client = bareos-fd
  FileSet = "mysql-prod-db"                     # selftest fileset
  Schedule = "MySQLProdCycle"
  Storage = File
  Messages = Standard
  Pool = Full
  Priority = 10
  Write Bootstrap = "/var/lib/bareos/%c.bsr"
  Full Backup Pool = Full                  # write Full Backups into "Full" Pool
  Differential Backup Pool = Differential  # write Diff Backups into "Differential" Pool
  Incremental Backup Pool = Incremental    # write Incr Backups into "Incremental" Pool
}
```

4. Finalmente se define el Job en el archivo de configuración


```bash
vim /etc/bareos/bareos-dir.d/job/mysql-prod.conf
Job {
  Name = "mysql-prod"
  JobDefs = "MySQLProdJobDef"
  Client = "bareos-fd"
}
```