# Post Actions: Notificaciones en Slack

## Slack Notification Plugin

Paso simple para enviar un mensaje de Slack al canal especificado.

#### Configuración de Jenkins CI en Slack.

- Busque la aplicación llamada Jenkins CI en Slack.
- Luego debe añadir al Slack el complemento de Jenkins CI. Aparecerá seguidamente una ventana emergente en la que debe seleccionar el canal de Slack deseado.
- Pasará a la página de configuración de integración, donde podrá encontrar el TOKEN.
  
> **Nota:** el TOKEN proveído en Slack será necesario al momento de agregar _Slack Notification plugin_ a Jenkins.

#### Instale el complemento de **Slack Notification** para Jenkins.

- En su panel de navegación de la izquierda en Jenkins, haga clic en _Administrar Jenkins_.
- Haga clic en _Administrar Plugins_ y busque _Slack Notification_ en la pestaña _Available_. Haga clic en la casilla de verificación e instale el complemento.

#### Configure Slack en Jenkins.

Se debe agregar el **TOKEN** a la configuración del plugin de Slack Notification, para eso es necesario crear una credencial de Jenkins. Elegir la opción de texto secreto en el menú desplegable.

Utilice su **TOKEN** de CI de Jenkins en el campo secreto. Otorgar un nombre significativo para identificar la credencial.

#### Utilizando Slack Notification en un pipeline.

Syntax utilizada actualmente en proyectos de deploy automatizados con Jenkins. Las variables dentro de *message* pueden variar dependiendo del Job de Jenkins.

```groovy   
   success{
      slackSend channel: 'sd-dev', color: '#00FF00', failOnError: true, message: "*${currentBuild.currentResult}:*\n Environment: `${env.SD_ENVIRONMENT}`\n Job: `${env.SD_JOB}`\n Build: `${currentBuild.getBuildCauses()[0].shortDescription}`\n Branch used: `${params.BRANCH}`\n More info at: ${env.BUILD_URL}\n Time: ${currentBuild.durationString.minus(' and counting')}", notifyCommitters: true, teamDomain: 'softwarenatura',tokenCredentialId: 'Slack_Notification'
   }
```
#### Channel

Permite escoger el canal de Slack donde será enviada la notificación. Se pueden proporcionar varios canales.

> **Nota:** también se puede configurar el canal en las **_Configuraciones globales de Jenkins_**, para dar un mejor enfoque, en esta guía se abordará únicamente la configuración en pipeline.

#### Color

Un valor opcional que puede ser necesario para diferenciar si el job se ejecutó como SUCCESS, WARNING, FAILURE. Se puede utilizar cualquier código de color hexadecimal (por ejemplo, ##00FF00). Este valor se usa para colorear el borde a lo largo del lado izquierdo del adjunto del mensaje recibido en Slack.

#### failOnError (Opcional)

Si se establece en verdadero, el paso cancelará la ejecución del flujo de trabajo si hay un mensaje de error al enviar.

#### message

Este es el texto principal en un archivo adjunto de mensaje y puede contener marcado de mensaje estándar. El mensaje puede incluir variables globales, por ejemplo, variables de entorno y variables currentBuild.

> **currentBuild**
Puede usarse para descubrir información sobre el Pipeline actualmente en ejecución, con propiedades como **currentBuild.result, currentBuild.projectName**, etc. Consultar la referencia de variable global incorporada en ${YOUR_JENKINS_URL}/pipeline-syntax/globals para obtener una lista completa y actualizada de las propiedades disponibles en currentBuild.

#### teamDomain

Permite establecer nombre de dominio del equipo de su canal de Slack.

#### tokenCredentialId

El ID de la Credencial creada anteriormente con el **TOKEN** que se utilizará para enviar notificaciones a Slack.

