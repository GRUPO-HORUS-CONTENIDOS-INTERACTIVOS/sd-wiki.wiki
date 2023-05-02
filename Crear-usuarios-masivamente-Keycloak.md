# HOW TO: crear usuarios masivos en Keycloak #
Documentación adicional [aquí](https://documenter.getpostman.com/view/7294517/SzmfZHnd#intro)

Para esto, es necesario acceder a la consola de administración web del Keycloak mediante las credenciales de administración. Posteriormente:

1. Ir a Usuarios
2. Listar usuarios
3. Seleccionar un usuario y editar
4. Ir a **Role Mappings**
5. Seleccionar **realm-management** en **Client Roles**
6. Asignar el rol **realm-admin**
7. Cambiar las credenciales si es que fuera necesario

Posteriormente es necesario extraer el token mediante:

```bash

curl --location --request POST 'http://URL-DE-KEYCLOAK/auth/realms/sd-realm/protocol/openid-connect/token' \
--header 'Content-Type: application/x-www-form-urlencoded' \
--data-urlencode 'client_id=admin-cli' \
--data-urlencode 'username=<USERNAME>' \
--data-urlencode 'password=<PASSWORD>' \
--data-urlencode 'grant_type=password'
```

Finalmente es posible crear usuarios mediante la siguiente petición:
> **OBS:** Cambiar las credenciales y parametrizar si es necesario

```bash

curl --location --request POST 'http://URL-DE-KEYCLOAK/auth/admin/realms/sd-realm/users' \
--header 'Authorization: Bearer TOKEN' \
--header 'Content-Type: application/json' \
--data-raw '{
    "createdTimestamp": 1588880747548,
    "username": "NOMBRE-DE-USUARIO",
    "enabled": true,
    "totp": false,
    "emailVerified": true,
    "firstName": "NOMBRE",
    "lastName": "APELLIDO",
    "email": "",
    "disableableCredentialTypes": [],
    "requiredActions": [],
    "notBefore": 0,
    "credentials":[{"type":"password","value":"PASSWORD","temporary":false}],
    "access": {
        "manageGroupMembership": true,
        "view": true,
        "mapRoles": true,
        "impersonate": true,
        "manage": true
    },
    "realmRoles": [
        "default-roles-sd-realm"
    ]
}'
```