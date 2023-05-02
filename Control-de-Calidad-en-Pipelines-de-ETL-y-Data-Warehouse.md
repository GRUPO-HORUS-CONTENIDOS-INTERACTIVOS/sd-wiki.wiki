# Control de Calidad en Pipelines de ETL y Data Warehouse #
Siembra Inteligente - 12 Octubre 2021 

## Resumen ##
Este reporte tiene el propósito de documentar los resultados de las tareas de exploración (spike) sobre el control de calidad en pipelines de ETL y Data warehouse. Esta tarea está relacionada al ticket  SD-7432 (Control de calidad en el pipeline del ETL) en Jira. Los resultados reportados en este informe serán utilizados para la toma de decisiones sobre los mecanismos de control de calidad a ser utilizados en el proyecto Siembra Inteligente. Este documento presenta un resumen de la referencia [1] (fuente primaria de esta exploración), enriquecida con fuentes de información adicionales.

## Introducción ##
*“Seemingly small data quality issues are, in reality, important indications of broken business processes.”* Michael Hammer.

El principal objetivo de las iniciativas de control de calidad es el de proveer un marco/framework para la limpieza de datos, captura de eventos relacionados a la calidad de datos, y la medición y el control de la calidad de datos en el data warehouse (DW) [1]. 

El framework de trabajo para el control de calidad debería tener en consideración las siguientes metas:

* Diagnóstico temprano y triaje de problemas de calidad de datos
* Requisitos para los sistemas fuentes y la integración de esfuerzos para proveer mejores datos
* Proveer descripciones específicas de errores de datos que podrían encontrarse en el proceso de Extract-Transform-Load (ETL)
* Captura de todos los errores de calidad y utilización de métricas de calidad de datos a lo largo del tiempo
* Creación de métricas de confianza sobre la calidad de datos
Lo mencionado anteriormente es una iniciativa grande y desafiante, e implica un gran esfuerzo que involucra no solamente al equipo de Business Intelligence (BI) y Data Warehousing, sino a toda la organización. Sin embargo, es natural preguntarse en etapas tempranas “¿qué es lo mínimo a realizar para el control de calidad de datos?”, y la respuesta es comenzar con un buen data profiling analysis.

## Data Profiling Analysis ##
En el ámbito de BI y Data Warehousing, data profiling analysis se refiere a la tarea de revisar la fuente de datos, analizar su estructura, contenido e interrelaciones [2]. Existen tres grandes categorías de data profiling:

* **Descubrimiento estructural**: consiste en validar que los datos son consistentes y que están formateados correctamente. Ayuda a comprender qué tan bien estructurados están los datos, por ejemplo, qué porcentaje de números de teléfonos no contienen el número de dígitos correctos.
* **Descubrimiento de contenido**: consiste en verificar registros de datos para detectar errores. Esta categoría se enfoca en detectar, por ejemplo, qué filas en una tabla contiene problemas, y qué problemas ocurren sistemáticamente en los datos (por ejemplo, número de teléfonos sin prefijos)
* **Descubrimiento de relaciones**: descubre cómo diferentes partes de los datos están interrelacionados (por ejemplo, claves foráneas). Éste es un paso importante para la construcción de dimensiones y tablas de hechos en el DW.

La tarea de data profiling analysis involucra, concretamente, cuanto sigue:

* Recolectar estadísticas descriptivas sobre el contenido de las fuentes de datos, tales como valores mínimos, máximos, conteos, sumas, promedios, etc.
* Recolectar tipos de datos, longitud de datos y patrones recurrentes
* Etiquetar datos con palabras claves, descripciones y categorías
* Descubrir metadatos y evaluar su precisión
* Identificar claves primarias, candidatas, foráneas, dependencias funcionales, y análisis de interrelaciones entre tablas.

## Tests de Calidad de Datos ##
El núcleo principal del control de calidad de datos radica en los tests de calidad de datos. Si los tests realizados sobre los datos no arrojan señales de error, entonces no se producirán efectos secundarios en los sistemas de información dependientes. Sin embargo, si se detectan señales de error, se debe registrar el error en un log de eventos, y decidir si (i) detener el proceso, (ii) suspender el procesamiento del dato erróneo, o (iii) simplemente etiquetar el dato erróneo.

Los tests de calidad de datos pueden ser clasificados en tres grupos:

* **Tests de columnas**: los tests de columna realizan pruebas sobre una única columna. Estas pruebas suelen ser sencillas, tales como verificar si poseen valores nulos, si los valores almacenados salen del rango prescrito, y si los valores respetan el formato predefinido.
* **Tests de estructura**: los tests de estructura prueban las relaciones entre columnas. Dos o más atributos podrían ser inspeccionados para verificar si implementan una jerarquía (tales como una  serie de relaciones uno-a-muchos). Este tipo de tests verifican también las relaciones del tipo clave primaria / clave foránea entre dos tablas. 
* **Tests de reglas de negocio**: estos tests realizan pruebas más complejas que no pueden ser abordadas con simples tests de columnas y estructuras. Por ejemplo, un perfil de cliente podría ser dependiente de restricciones de tiempo, tales como clientes platinum de una línea aérea, a quién se le impone el requisito de haber sido miembro en los últimos 5 años y haber volado más de 3 millones de kilómetros.
Las señales de error arrojadas por los tests introducidos arriba pueden resultar en una serie de acciones de respuestas que son resumidas en la última sección de este documento (ver Respuestas a Eventos de Error de Calidad de Datos)

## Escenarios de Pruebas y Casos de Prueba ##
A continuación, se presenta un checklist que puede ser utilizado para considerar diferentes escenarios de pruebas (o categorías) y casos de pruebas concretos [3]: 

**Escenario de Prueba: Validación**

**Caso de Prueba**

1. Validar la estructura de las tablas fuente y destino teniendo en cuenta el mapeo entre las mismas
2. El tipo de datos en la fuente debe ser el mismo que en el destino
3. La longitud de los tipos de datos deben ser la misma en la fuente y destino (verificar que la longitud en el destino no sea menor que en la fuente)
4. Verificar que los formatos y tipos de los atributos sea explícitamente especificados
5. Validar el nombre de las columnas en la tabla destino teniendo en cuenta el mapeo entre la tabla destino y la fuente

**Escenario de Prueba: Validación de restricciones**

**Caso de Prueba**

1. Asegurar que las restricciones aplicadas a las tablas fuentes y destino sean tenidas en cuenta (particularmente restricciones referentes al dominio/negocio)

**Escenario de Prueba: Problemas de consistencia de datos**

**Caso de Prueba**

1. El tipo de dato y longitud para un atributo en particular puede variar entre archivos y tablas, aun cuando la definición semántica del atributo objetivo sea idéntica
2. Verificar uso incorrecto de restricciones de integridad (p.ej., integridad referencial)

**Escenario de Prueba: Problemas de completitud**

**Caso de Prueba**

1. Asegurar que todos los datos previstos/esperados sean cargados en las tablas destino
2. Comparar el conteo de registros entre la fuente y el destino
3. Verificar cada registro rechazado/fallido durante el ETL
4. Verificar que los datos no sean truncados en la tabla destino
5. Realizar un análisis de valores extremos para los atributos (p.ej. valores mínimos y máximos)
6. Comparar valores únicos de atributos claves entre los datos cargados en el DW y la fuente de datos
7. Verificar los datos para calcular el  “número de registros en el destino, menos número de registros en la fuente” y viceversa (para detectar diferencias en la cantidad de registros)
8. Verificar el matching entre fuente y destino mediante operaciones de intersección

**Escenario de Prueba: Problemas de correctitud**

**Caso de Prueba**

1. Verificar datos con “typos” y/o registrados incorrectamente
2. Detectar valores nulos, no únicos o fuera de rango

**Escenario de Prueba: Calidad de datos**

**Caso de Prueba**

1. Verificar los datos numéricos y validarlos (p.ej., edad de una persona no puede ser negativa)
2. Verificar fechas: se debe seguir el formato de fecha predefinido 
3. Verificar precisión de datos (p.ej., número de dígitos después de la coma)
4. Verificar datos nulos (p.ej., investigar si los nulos fueron generados inadvertidamente durante el proceso de ETL)

**Escenario de Prueba:Validación de nulos** 

**Caso de Prueba**

1. Verificar la existencia de nulos cuando se especifica que un atributo debe ser “NOT NULL”

**Escenario de Prueba: Verificación de duplicados**

**Caso de Prueba**

1. Verificar atributos del tipo clave única, clave primaria y cualquier otra columna que por restricción del dominio/negocio deba tener valores únicos
2. Verificar duplicación de valores, particularmente cuando los valores de un atributo son creados a partir de múltiples fuentes

**Escenario de Prueba: Limpieza de los datos**

**Caso de Prueba**

1. Las columnas innecesarias deben ser eliminadas antes de cargarlas al DW

## Respuestas a Eventos de Error de Calidad de Datos ##
Una vez detectadas las señales de error de calidad de datos utilizando uno de los tests de columnas, estructura o reglas de negocios, se deben tomar acciones de respuestas para poder abordar dichos problemas. Las opciones de respuesta son las siguientes:

1. Detener todo el proceso
2. Enviar el registro de datos con problemas a un archivo “de suspensión” para un procedimiento y abordaje posterior
3. Simplemente etiquetar el dato con error y pasar al siguiente paso en el pipeline

La tercera respuesta es considerada, en la mayoría de los casos, como la más apropiada. Detener el proceso puede resultar complicado ya que involucra intervención manual para diagnosticar el problema, reiniciar el proceso o abortarlo completamente. Enviar el error a un archivo de suspensión es considerada muchas veces una solución pobre ya que no siempre resulta claro cuando el mismo será solucionado, o si será siquiera tenido en cuenta. Se recomienda no enviar un error a suspensión para transgresiones de datos menores. La tercera opción generalmente funciona bastante bien, y permiten seguir procesando los datos y luego abordar los problemas con un visión global de resultados del proceso.

Cada error de calidad de datos debe, posteriormente, ser abordado de acuerdo a la naturaleza del error, la fuente, y el nivel de calidad deseado. En términos generales, no existe una “fórmula única” para abordar esos errores, y los mismos deben ser típicamente mitigados de acuerdo a las necesidades y requisitos de calidad. Por ejemplo, si un campo es cargado por los usuarios del sistema fuente con cadenas (strings) vacíos, siendo que las reglas del negocio requieren que dicho dato sea proveído, el abordaje debe realizarse en la fuente, siendo una opción de abordaje del problema la implementación de controles de entrada de datos y entrenamiento de usuarios. En otros casos, los errores son introducidos durante el proceso de ETL, en cuyo caso se necesitará realizar tareas de debugging del ETL y la corrección del problema.

## Referencias ##
Kimball, R., & Ross, M. (2013). The data warehouse toolkit: The definitive guide to dimensional modeling. Wiley.

Data Profiling. https://panoply.io/analytics-stack-guide/data-profiling-best-practices/

Hamilton, T. “The ultimate guide to ETL and Data warehouse testing”  https://www.guru99.com/utlimate-guide-etl-datawarehouse-testing.html