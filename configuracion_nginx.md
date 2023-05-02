# Configuraciones para Nginx #

## Configurando Balanceador de Carga en Nginx ##

En el servidor utilizado para el balanceo de carga, abrir el archivo de host virtual de nginx correspondiente.
```bash

/etc/nginx/sites-available/archivo-de-configuración
```

Agregar el siguiente parámetro al principio del archivo:
```bash

upstream backend  {
  least_conn; 
  server ${server_content_ip_or_domain_name} weight={weight}; 
  server ${server_content_ip_or_domain_name} weight={weight}; 
}
```

- El módulo **upstream** se utiliza para definir grupos de servidores a los que puede hacer referencia la directiva proxy_pass. Se asigna el nombre "backend" al upstream. 

- La directiva **server** se utiliza para definir servidores en un flujo ascendente, tener en cuenta que, si no se especifica un puerto, el **80** se utiliza de forma predeterminada. 

- La directiva **least_conn**; selecciona qué servidor tiene la menor cantidad de conexiones. Se envía una solicitud al servidor con la menor cantidad de conexiones activas, teniendo en cuenta los pesos del servidor.

- La directiva **weight**, de forma predeterminada las solicitudes se distribuyen entre los servidores utilizando un método de equilibrio de turno rotativo ponderado. Esta directiva configura el peso de carga de un servidor. Por defecto es 1. Ej:
```bash
upstream backend {
    server backend1.example.com       weight=3;
    server backend2.example.com;
    server backend3.example.com;
}
```
De acuerdo con este ejemplo, si llegan 5 solicitudes al upstream, las primeras 3 solicitudes se envían al primer servidor que es backend1.example.com y, en consecuencia, una solicitud para cada uno de los otros dos servidores.

> **Nota:** Si se produce un error durante la comunicación con un servidor, la solicitud pasará al siguiente servidor, y así sucesivamente hasta que se prueben todos los servidores en funcionamiento.

En la directiva **location** realizar el proxy_pass, como se muestra en el siguiente ejemplo:
```bash
location / {
   proxy_pass http://backend;
}
```

## Configuraciones de rendimiento ##
En los servidores utilizados para el contenido estático y Balanceador de carga, abrir el archivo de configuración de nginx.
```bash

/etc/nginx/nginx.conf
```

La configuración a utilizar depende de diversos factores como número de núcleo de CPU, RAM, entre otros, por consiguiente en el siguiente código se muestra un ejemplo básico de implementación:

```bash
user www-data;
worker_processes ${number};
pid /run/nginx.pid;
include /etc/nginx/modules-enabled/*.conf;
worker_rlimit_nofile ${number};
events {
	worker_connections ${number};
	multi_accept on;
}

http {

	##
	# Basic Settings
	##

	sendfile on;
	tcp_nopush on;
	tcp_nodelay on;
	keepalive_timeout 65;
	types_hash_max_size 2048;
	# server_tokens off;

	##
	# Logging Settings
	##

	access_log /var/log/nginx/access.log;
	error_log /var/log/nginx/error.log;

	##
	# Gzip Settings
	##

  gzip             on;
    gzip_comp_level  2;
    gzip_min_length  1000;
    gzip_proxied     expired no-cache no-store private auth;
    gzip_types       text/plain application/x-javascript text/xml text/css application/xml;
}
```

- La directiva **worker_processes** Define el número de procesos de trabajo. El valor óptimo depende de muchos factores que incluyen (pero no se limitan a) la cantidad de núcleos de CPU, la cantidad de unidades de disco duro que almacenan datos y el patrón de carga. En caso de duda, configurarlo en la cantidad de núcleos de CPU disponibles sería un buen comienzo (el valor " auto" intentará detectarlo automáticamente). 

- La directiva **worker_connections** Establece el número máximo de conexiones simultáneas que puede abrir un proceso de trabajo.
Debe tenerse en cuenta que este número incluye todas las conexiones (por ejemplo, conexiones con servidores proxy, entre otros), no solo conexiones con clientes. Otra consideración es que la cantidad real de conexiones simultáneas no puede exceder el límite actual de la cantidad máxima de archivos abiertos, que puede ser cambiado por worker_rlimit_nofile.

- La directiva **worker_rlimit_nofile** Cambia el límite de la cantidad máxima de archivos abiertos (RLIMIT_NOFILE) para los procesos de trabajo. Se utiliza para aumentar el límite sin reiniciar el proceso principal.

- La directiva **multi_accept** Si está deshabilitado, un proceso de trabajo aceptará una nueva conexión a la vez. De lo contrario, un proceso de trabajo aceptará todas las conexiones nuevas a la vez.

# Gzip
Comprimir las respuestas del servidor o descomprímalas para los clientes que no admiten la compresión, para mejorar la velocidad de entrega y reducir la sobrecarga en el servidor.

- **gzip on**; habilita la compresión gzip.

- **gzip_comp_level  2**; Establece una compresión gzip *`level`*de una respuesta. Los valores aceptables están en el rango de 1 a 9.

- **gzip_min_length**; informa a NGINX que no comprima nada más pequeño que el tamaño definido.

- **gzip_proxied**; comprime los datos incluso para los clientes que se conectan a través de proxies (aquí habilitamos la compresión si: un encabezado de respuesta incluye "caducado", "sin caché", "sin almacenamiento", "privado" y "autorización" parámetros).

- **gzip_types**; habilita los tipos de archivos que se pueden comprimir.




Otras directivas interesantes a tener en cuenta:
  - **keepalive** Establece el número máximo de conexiones keepalive inactivas a servidores ascendentes que se conservan en la caché de cada proceso de trabajo.

  - **keepalive_requests** Establece el número máximo de solicitudes que se pueden atender a través de una conexión keepalive. Una vez realizado el número máximo de solicitudes, se cierra la conexión.

  - **keepalive_timeout** Establece un tiempo de espera durante el cual permanecerá abierta una conexión keepalive inactiva a un servidor ascendente.