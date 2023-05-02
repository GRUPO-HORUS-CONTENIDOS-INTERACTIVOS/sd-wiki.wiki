# Ambientes de Siembra Digital y el MEC #
Actualmente se encuentran activos dos tipos de sitios para el proyecto Siembra Digital, esto son:

* Siembra Digital Cloud
* Contenidos Educativos Digitales Interactivos

---

## Ambientes de Siembra Digital Cloud ##
Los ambientes disponibles para el servicio Cloud son los siguientes:

* Producción
* Entrenamiento
* PreProducción
* Test-Revisión
* Carga
* Testing
* Tanuki
* Turing
* Asimov

---

### Producción ###
El ambiente de Producción cumple la función que se describe en el nombre del mismo. Se compone de servidores EC2 y base de datos en RDS.

| URL | Público | VPN |
| --------|---------|-------|
| www.siembradigital.com.py | **SI** | **NO** |

---

### Entrenamiento ###
El ambiente, réplica del de Producción que contiene datos y usuarios de prueba. Este ambiente es exclusivo de la Editorial En Alianza para el desarrollo de capacitaciones y/o ventas.

| URL | Público | VPN |
| --------|---------|-------|
| entrenamiento.siembradigital.com.py | **SI** | **NO** |

---

### PreProducción ###
El ambiente, réplica del de Producción a nivel de arquitectura y prestaciones. El propósito de este ambiente es **exclusivamente** validar la versión a ser lanzada, aquí se realizan las pruebas de las nuevas funcionalidades, la revisión del contenido modificado o agregado y se certifica que funcionalidades anteriores sigan vigentes. 

| URL | Público | VPN |
| --------|---------|-------|
| preproduccion.siembradigital.com.py | **SI** | **NO** |

---

### Test-Revisión y Carga ###
Ambos ambientes fueron creados para el proceso de carga y validación de contenidos durante la primera etapa de desarrollo del producto Siembra Digital con la Editorial En Alianza.

El ambiente de Carga era utilizado por el equipo de carga para subir contenido e ir validando internamente el funcionamiento.

Test-Revisión era el ambiente en donde el equipo de desarrollo y el equipo de carga subían el contenido a ser validado por las editoras.

| URL | Público | VPN |
| --------|---------|-------|
| carga.siembradigital.com.py | **SI** | **NO** |
| test-revision.siembradigital.com.py | **SI** | **NO** |

---

### Ambientes de Desarrollo ###
El ambiente de desarrollo fue evolucionando desde los inicios del equipo Coyote a los equipos que actualmente cuenta el proyecto, estos son:

* Tanuki
* Turing
* Asimov

Cada ambiente de desarrollo actualmente es independiente para cada equipo de desarrollo, en donde los mismos tienen autonomía de uso.

| URL | Público | VPN |
| --------|---------|-------|
| tanuki.siembradigital.com.py | **NO** | **SI** |
| turing.siembradigital.com.py | **NO** | **SI** |
| asimov.siembradigital.com.py | **NO** | **SI** |

---

### Ambiente de Test ###
El ambiente de Testing cumple el rol el cual describe su nombre, sin embargo, el ambiente es una réplica únicamente válido para Siembra Digital Cloud

| URL | Público | VPN |
| --------|---------|-------|
| testing.siembradigital.com.py | **SI** | **NO** |

---

## Ambientes de Contenidos Educativos Digitales Interactivos ##
Para la integración con el MEC con el proyecto CEDI, los ambientes son los siguientes:

* Producción
* Capacitación
* Test-Contenidos
* mec.siembradigital.com.py
* carga-onpremise.siembradigital.com.py
* validaciones.siembradigital.com.py
* mec-dev.siembradigital.com.py
* Stack del MEC en Cloud

---

### Producción ###
Este ambiente cumple el propósito de soportar la carga en Producción para el proyecto CEDI. El ambiente se encuentra con la arquitectura completa:

* Base de Datos Master/Réplica
* Balanceador de Carga para contenido estático
* 2 Servidores para contenido estático
* Balanceador de Carga para la API
* 4 Servidores para backend

El ambiente se encuentra configurado con un Keycloak en cluster.

| URL | Público | VPN |
| --------|---------|-------|
| aprendizaje.mec.edu.py/cedi | **SI** | **NO** |

---

### Capacitación ###
El ambiente cumple la misma función que el ambiente de Entrenamiento en Siembra Digital Cloud. El mismo es utilizado por los componentes del consorcio como también el MEC para realizar capacitaciones acerca del funcionamiento de CEDI.

El ambiente no cuenta con la misma arquitectura que Producción, ya que la misma se encuentra disminuida. Por lo general, siempre se encuentra en la misma versión que Producción.


| URL | Público | VPN |
| --------|---------|-------|
| capacitacion.mec.gov.py/cedi | **SI** | **NO** |

---

### Test-Contenidos ###
Test-Contenidos es un ambiente similar a PreProducción dentro de Siembra Digital Cloud, pero en este caso para el Proyecto CEDI. Aquí se realizan las validaciones de las funcionalidades y el contenido a ser entregado para el ambiente de Producción y Capacitación.

Eventualmente, aquí se realizan entregas parciales para evaluaciones previas.


| URL | Público | VPN |
| --------|---------|-------|
| testcontenidos.mec.gov.py/cedi | **SI** | **NO** |

---

### mec.siembradigital.com.py ###
En principio, el ambiente fue creado como ambiente de Demo en las etapas iniciales del proyecto. Actualmente cumple una función de alternativa al ambiente de **testcontenidos**.

P.O. es owner de este ambiente, pues es utilizado en conjunto con miembros del consorcio para eventos/demostraciones u otros usos considerados necesarios.

Aquí pueden realizarse versiones RC para validaciones finales como ambiente de preproducción, la arquitectura es all-in-one por lo que los recursos son limitados.

Este ambiente siempre permanece en la misma versión que Producción.

| URL | Público | VPN |
| --------|---------|-------|
| mec.siembradigita.com.py | **SI** | **NO** |

---

### carga-onpremise.siembradigital.com.py ###
El ambiente es exclusivo para los equipos de carga. Los líderes de carga tienen acceso a los recursos para gestionar el ambiente y utilizarlo para validar contenidos o funcionalidades desarrolladas.

| URL | Público | VPN |
| --------|---------|-------|
| carga-onpremise.siembradigital.com.py | **SI** | **NO** |

---

### validaciones.siembradigital.com.py ###
El objetivo del ambiente de validaciones es que desde carga se pueda realizar una evaluación final previa al PR. El ambiente es más estable que carga-onpremise.

| URL | Público | VPN |
| --------|---------|-------|
| validaciones.siembradigital.com.py | **SI** | **NO** |

---

### Ambientes de desarrollo ###
El primer ambiente de desarrollo para el proyecto CEDI fue inicialmente utilizado para demo. Por lo tanto la URL que posee es demo.siembradigital.com.py o también se lo conoce por la IP Interna 10.0.75.97.

Posteriormente un ambiente montado para unas evaluaciones del MEC dentro del proceso licitatorio fue redestinado al equipo de desarrollo, este ambiente fue denominado mec-dev.

Ambos ambientes son de recursos limitados, de tipo all-in-one, es decir que todos los componentes se encuentran en el mismo servidor. Estos ambientes **no** son accesibles de manera pública.

| URL | Público | VPN |
| --------|---------|-------|
| demo.siembradigital.com.py | **NO** | **SI** |
| mec-dev.siembradigital.com.py | **NO** | **SI** |

---

### Stack del MEC ###
El ambiente Stack del MEC o también conocido como MEC Performance Testing, fue generado con el fin de replicar la arquitectura propuesta al MEC. En este ambiente, se realizan las validaciones de configuraciones de los servidores y servicios que se ejecutan para el funcionamiento del proyecto CEDI.

Actualmente, se usa de manera principal como ambiente de pruebas de estrés de la plataforma, pues es con lo más cercano que contamos del ambiente de Producción en el MEC.

| URL | Público | VPN |
| --------|---------|-------|
| 10.0.33.147 | **NO** | **SI** |