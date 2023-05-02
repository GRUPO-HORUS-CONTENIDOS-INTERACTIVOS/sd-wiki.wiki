# Configuración de la VPN

Los recursos creados en AWS se crean en la VPC `sd`. Para acceder a las mismas se debe conectar a través de una VPN.

## Configuración

1. Crear servidor con recursos mínimos, configurar que Security Group permita el tráfico del tipo UDP.

2. Crear registro en Route53 del tipo A con valor `openvpn.siembradigital.com.py`.

3. Configurar el servidor basado en https://github.com/kylemanna/docker-openvpn.

    3.1 Instalar Docker.
   
    - https://docs.docker.com/engine/install/ubuntu/#install-using-the-repository
    - https://docs.docker.com/engine/install/linux-postinstall/#manage-docker-as-a-non-root-user
   
    3.2. Crear volumen.

    `docker volume create --name ovpn-data-sd`

    3.3. Configurar el container.

    `docker run -v ovpn-data-sd:/etc/openvpn --log-driver=none --rm kylemanna/openvpn ovpn_genconfig -N -d -n 10.0.0.2 -u udp://openvpn.siembradigital.com.py -d -s 10.0.250.0/24 -p "dhcp-option DOMAIN siembradigital.com.py" -p "route 10.0.0.0 255.255.0.0" -p "route 172.17.0.0 255.255.0.0" -z -C 'AES-256-CBC' -a 'SHA384'`

    Algunos datos:

    - La VPC tiene IPv4 CIDR con los valores `10.0.0.0/16`.
    - La IP `10.0.0.2` corresponde al DNS de la VPC (la red del VPC más dos) [Fuente](https://aws.amazon.com/premiumsupport/knowledge-center/route-53-fix-dns-resolution-issues/).
    - `172.17.0.0`: este valor no cambia.

    3.4. Iniciar el container, ingresar usuario y passphrase.

    - `docker run -v ovpn-data-sd:/etc/openvpn --rm -it kylemanna/openvpn ovpn_initpki`
   
    - Datos: `swnat - usaToday1!`

    - `docker run -v ovpn-data-sd:/etc/openvpn -d -p 1194:1194/udp --cap-add=NET_ADMIN kylemanna/openvpn`

    3.5. Crear usuarios de la VPN.
   
    - `docker run -v ovpn-data-sd:/etc/openvpn --rm -it kylemanna/openvpn easyrsa build-client-full sd-usuario nopass`

    - `docker run -v ovpn-data-sd:/etc/openvpn --rm kylemanna/openvpn ovpn_getclient sd-usuario > sd-usuario.ovpn`

    - Para copiar en la computadora local: `scp -i sd-new-dev-nv.pem ubuntu@openvpn.siembradigital.com.py:/home/ubuntu/sd-usuario.ovpn .`

    3.6. Para eliminar usuario.
   
    - `docker run --rm -it -v ovpn-data-elumen:/etc/openvpn kylemanna/openvpn ovpn_revokeclient client remove`
   
    - Limpiar manualmente algunos archivos: `docker exec -it hash /bin/sh`

4. Configurar Security Groups de los recursos permitiendo tráfico desde `10.0.0.0/16`.

# Referencia

- https://github.com/kylemanna/docker-openvpn
- https://aws.amazon.com/premiumsupport/knowledge-center/route-53-fix-dns-resolution-issues/