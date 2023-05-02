# Issuer #
El issuer es Certigo para acceder a la consola de manejo de certificados se utiliza la siguiente [url](https://certpanel.com/comodo/client/orders.aspx), el luis@softwarenatura.com con la contraseña de siempre

# Solicitar certificado #
* Para soliciatar un certificado necesitamos generar un request (csr) para esto desde un ambiente linux ejecutamos:
```shell
openssl req -nodes -newkey rsa:2048 -keyout siembradigital.com.py.key -out siembradigital.com.py.csr
```
* E introducimos la informacion necesaria como sigue:
```shell
Country Name (2 letter code) [AU]: US
State or Province Name (full name) [Some-State]: Georgia
Locality Name (eg, city) []: Valdosta
Organization Name (eg, company) [Internet Widgits Pty Ltd]: Softdreams SRL
Organizational Unit Name (eg, section) []: IT Department
Common Name (eg, YOUR name) []: *.siembradigital.com.py
Email Address []: luis@softwarenatura.com
A challenge password []:
An optional company name []:
```
* Esto nos genera en .csr y un .key guardar ambos porque seran necesarios.
* En la consola de manejo de certificados elegimos "Re-issue" si esta disponible o ver de comprar uno nuevo si ya vencio la orden de compra
* Subimos en .csr y en las opciones de validacion de dominio elegimo CNAME
* Generamos el certificado, este quedara pendiente de validacion
* En la pantalla luego de generar deberia aparecer la informacion del CNAME para validar
* Crear una entrada en AWS en Route 53 con esta informacion, suele tardar como 10 mins en validar
* Una vez este validado descargar el certificado, este vendra en un .zip con varios arvhicos que luego utilizaremos

# Subir a AWS #
* Descomprimir el .zip del certificado
* AWS requiere el certificado en formato PEM asi que convertiremos los archivos, utilizaremos los archivos .crt de la capreta "CER - CRT Files" del comprido y ejecutamos los siguientes comandos
```shell
openssl x509 -in ./USERTrustRSAAAACA.crt -outform pem -out ./USERTrustRSAAAACA.pem
openssl x509 -in ./AAACertificateServices.crt -outform pem -out ./AAACertificateServices.pem
openssl x509 -in ./SectigoRSADomainValidationSecureServerCA.crt -outform pem -out ./SectigoRSADomainValidationSecureServerCA.pem
openssl x509 -in ./STAR_siembradigital_com_py.crt -outform pem -out ./STAR_siembradigital_com_py.pem
cat SectigoRSADomainValidationSecureServerCA.pem > ./CAChain.pem
cat USERTrustRSAAAACA.pem >> ./CAChain.pem
cat AAACertificateServices.pem >> ./CAChain.pem
```
* Tambien necesitamos el .key de cuando generamos en request
```shell
openssl rsa -in ./siembradigital.com.py.key -outform PEM -out private.key.pem
```
* En AWS en el ACM ubicamos la entrada para el certificado de *.siembradigital.com.py e ingresamos
* Entre las opciones en la parte superior tenemos re importar el certificado. Realizamos esto en vez de generar una nueva entrada en el ACM para no tener que modificar los recursos asociados al certificado
* Al darle re importar nos va a pedir que pegemos el contedio de los archivos .pem STAR_siembradigital_com_py.pem, private.key.pem y CAChain.pem
* Luego en la sieguiente mantalla validamos que el certificado sea para el mismo dominio y finalizamos la importaicon
* Importar el certificado en us-west-2 y us-east-1
* Verficiar en los loadbalancers y desde el sitio web