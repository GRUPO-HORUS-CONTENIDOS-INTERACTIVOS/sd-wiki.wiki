# Caso de uso #
Correr el front end en la maquina local del desarrollador y conectarse a un back end y keycloak en AWS

# Pre-requisitos #
* Tener la rama master como base

# Configuracion #
Modificar el archivo package.json para que diga lo siguiente
```json
"proxy": "http://carga-onpremise.siembradigital.com.py",
```

Modificar el archivo .env con los siguientes atributos
```
REACT_APP_IS_MEC=true
REACT_APP_AUTH_PROVIDER=oauth
REACT_APP_API_URL= http://carga-onpremise.siembradigital.com.py/api
REACT_APP_AUTHORITY= http://carga-onpremise.siembradigital.com.py/auth/realms/sd-realm/
REACT_APP_CLIENT_ID= sd-backend
```