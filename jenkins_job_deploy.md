# Jenkins job: Deploy

Los jobs se encuentran disponibles en el sitio de Jenkins en la carpeta `Deploy > [ambiente]_deploy > backend-deploy / frontend-deploy`.

La solución planteada para el deploy es construir los artefactos de deploy en el servidor Jenkins y enviar estos al servidor web a través de [AWS Command Line Interface (CLI)](https://aws.amazon.com/cli/), específicamente usando el servicio [AWS CodeDeploy](https://aws.amazon.com/codedeploy/).

## Stages del pipeline

### Empaquetamiento de los archivos que se usan para el deploy

#### Archivos de configuración de CodeDeploy

CodeDeploy necesita ciertos archivos de configuración para realizar el deploy. Estos archivos se encuentran en el repo del proyecto `sd-jenkins`, dentro de la carpeta del job en la subcarpeta `deploy-files` (por ejemplo: `sd-jenkins/backend-deploy/deploy-files/`).

Así, los archivos de configuración son los siguientes:

* `deploy-files/appspec.yml`: El archivo AppSpec (_application specification_) se utiliza para administrar cada deployment como una serie de eventos de ciclo de vida (_lifecycles events_).

  * La sección `files` especifica los nombres de los archivos que se deben copiar en la instancia durante el ciclo de vida “instalación” del deployment.

  * La sección `hooks` especifica los scripts que se ejecutarán en eventos específicos de ciclos de vida del deployment.

```yml
version: 0.0
os: linux
files:
  - source: ./sd-backend.jar
    destination: /opt/
hooks:
  BeforeInstall:
    - location: scripts/before_install.sh
      timeout: 180
  ApplicationStart:
    - location: scripts/application_start.sh
      timeout: 180
```

#### Empaquetamiento de los archivos

En este stage se prepara el paquete para CodeDeploy y se envía en el bucket de S3. CodeDeploy llama a este paquete _revision_.

Una revisión contiene los archivos del proyecto que se van a hacer deploy en las instancias y scripts que CodeDeploy ejecutará en estas instancias.

La estructura de la revisión debe ser como sigue: en la raíz debe estar el archivo `AppSpec` y en el mismo nivel debe ser ubicado la carpeta `scripts`.

```
/revision/
  |--app/ (build del proyecto frontend)
  |   |--subfolder1/
  |   |--subfolder2/
  |   |--file1
  |   |--file2
  |--scripts/
  |   |--before_install.sh
  |   |--application_start.sh
  |--appspec.yml
```

Una vez preparado la revisión, se envía al bucket de S3. Este paso se realiza mediante el comando de AWS CLI `deploy push`.

### Ejecución del deploy

Luego de subir la revisión al S3 con éxito, ya se puede hacer el deploy con el comando de AWS CLI `deploy create-deployment`. Este comando tiene como salida un identificador de operación de deploy (`deploymentId`).

Para pausar la ejecución del job hasta que el deploy termine se usa el comando `wait deployment-successful` pasando como parámetro `deploymentId`. Solo si el deploy falla este comando retorna un código de error.

Luego se revisa si el deploy fue exitoso con el comando `deploy get-deployment` pasando de nuevo el parámetro `deploymentId`. Este comando retorna información sobre el deploy, pero nosotros solo usamos la información de `status`.

## Configuraciones necesarias para usar AWS CodeDeploy

### IAM
 
Roles creados en IAM:

* Service role para CodeDeploy: `CodeDeployServiceRole`.
    * _Permissions policies_: AWSCodeDeployRole.
    * Permite a CodeDeploy acceder a otros recursos.
    * Aplicado en los _deployment groups_.

* Instance profile del EC2: `CodeDeploy-EC2-Instance-Profile`.
    * _Permissions policies_: `CodeDeploy-EC2-Permissions`, este _policy_ es creado con los accesos List y Read S3.  
    * Otorga a la instancia acceso al S3.
    * Este rol luego es configurado en las instancias EC2.

### EC2

En las instancias target de los deploy se realizan las siguientes configuraciones:

* Agregar el IAM instance profile `CodeDeploy-EC2-Instance-Profile` a la instancia.
* Instalar el agente CodeDeploy en la instancia. [Ver documentación](https://docs.aws.amazon.com/codedeploy/latest/userguide/codedeploy-agent-operations-install-ubuntu.html).

### S3

El nombre del bucket creado es `sd-deployment`, en la misma región que la instancia.

Tiene configurado el siguiente policy en la sección _Permissions_ del bucket, el cual permite que el bucket sea accesible dentro del VPC de SD:
  
```json
{
  "Version": "2012-10-17",
  "Id": "Policy1",
  "Statement": [
    {
      "Sid": "Access-to-Trusted-VPC-only",
      "Effect": "Allow",
      "Principal": "*",
      "Action": "s3:GetObject*",
      "Resource": "arn:aws:s3:::sd-deployment/*",
      "Condition": {
        "StringEquals": {
          "aws:sourceVpc": "vpc-057d49b0c51a05a20"
        }
      }
    }
  ]
}
```

### CodeDeploy

Crear aplicación y configurar grupos de deploy.

* _Application_: tenemos configurado una sola aplicación `sd-app`. Contiene los _deployment groups_.

* _Deployment group_: grupos para backend y frontend, por cada entorno. Contiene la información de las instancias a hacer deploy y otras configuraciones.
    * Estructura de los nombres de los _deployment groups_ creados:
        * Grupos para PROD: `sd-prod-dev-frontend` y `sd-prod-dev-backend`.
        * Grupos para resto de los entornos: `sd-[entorno]-dev-[backend|frontend]`. Ejemplos: sd-entrenamiento-dev-backend y sd-carga-dev-backend.
    * Configuraciones para realizar las operaciones de deploy.
        * Service role: `CodeDeployServiceRole`.
        * Deployment type: In-place.
        * Environment configuration: EC2, tags: Name - sd-[entorno]-dev-[backend|frontend].
        * Agent configuration with AWS Systems Manager: Never.
        * Deployment settings: OneAtATime. [Ver documentación](https://docs.aws.amazon.com/codedeploy/latest/userguide/deployment-configurations.html).
        * Todas las demás opciones deshabilitadas.

# Referencias

* What is CodeDeploy? - AWS CodeDeploy
  https://docs.aws.amazon.com/codedeploy/latest/userguide/welcome.html
* AWS CLI 2 Command Reference - deploy
  https://awscli.amazonaws.com/v2/documentation/api/latest/reference/deploy/index.html