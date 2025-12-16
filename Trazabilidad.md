La trazabilidad del proyecto tiene como objetivo mantener una relación clara y verificable entre los requisitos del sistema, los casos de uso, las iteraciones del Proceso Unificado de Desarrollo (PUD), las versiones del software, los artefactos de diseño, la implementación y las pruebas realizadas.

Para garantizar esta trazabilidad, el proyecto se ha estructurado siguiendo un enfoque iterativo e incremental, donde cada iteración da lugar a una o varias versiones identificables del sistema, tanto en el componente cliente como en el servidor.  

# Control de versiones.  

La información detallada de esta relación puede consultarse en el apartado específico de Gestión de la Configuración de la wiki, en el apartado final de gestión de versiones, donde se documenta iteración a iteración la correspondencia entre versiones, diagramas, implementación y pruebas.

## Relación Iteración – Versión.  

Cada iteración (It1, It2, …) genera versiones específicas del sistema, identificadas mediante un esquema de versionado coherente. Estas versiones quedan reflejadas en el apartado Control de versiones, donde se puede observar:

- La iteración a la que pertenece cada versión.

- Los sistemas involucrados (cliente y servidor).

- Los diagramas de análisis y diseño asociados.

- La versión concreta de la implementación.

- Las pruebas ejecutadas sobre dicha versión.

Esto permite conocer en todo momento qué versión implementa qué funcionalidad y en qué iteración fue desarrollada.  

## Relación Casos de Uso – Versiones.

Cada caso de uso definido en el proyecto se implementa en una o varias iteraciones concretas, quedando asociado a una versión determinada del sistema.
De esta forma, es posible trazar un camino completo desde:

Caso de Uso → Iteración → Versión → Código → Pruebas

Esta relación facilita la validación del cumplimiento de requisitos y la localización de cambios cuando se detecta un error o una mejora necesaria.  

## Relación Documentación – Código.  

Los diagramas de análisis y diseño se encuentran vinculados a la iteración correspondiente y reflejan el estado del sistema en ese momento.
La implementación y las pruebas referencian dichas versiones, garantizando que la documentación esté alineada con el código desarrollado.  

## Beneficios de la trazabilidad.  

Gracias a este enfoque:

- Se asegura la coherencia entre planificación, diseño, implementación y pruebas.

- Se facilita la gestión del cambio.

- Se mejora el control de versiones y la mantenibilidad del sistema.

- Se permite auditar el proyecto de forma clara y ordenada.
# Plan de errores.  

Este apartado recoge los principales errores, desajustes y decisiones incorrectas detectadas durante el desarrollo del proyecto, así como las acciones llevadas a cabo para corregirlos.
Los errores se presentan de forma cronológica y reflejan el proceso de aprendizaje del equipo a lo largo del trabajo.

Este apartado comenzó a documentarse a partir del mes de noviembre de 2025, por lo que algunos errores iniciales pueden no tener una fecha exacta.  

## Ajustes en la planificación de iteraciones.  

Durante las primeras semanas del proyecto, el equipo interpretó incorrectamente el número de iteraciones necesarias. Inicialmente se plantearon menos iteraciones de las realmente requeridas, ya que se consideró que la iteración inicial (It0) formaba parte del cómputo general.

Tras una revisión en clase y la consulta del enunciado, se detectó que debía realizarse una iteración por cada integrante del grupo, lo que obligó a rehacer la planificación, el calendario y la distribución de horas para ajustarse correctamente al PUD.  

## Organización inicial del repositorio.  

En las primeras fases del proyecto no se estructuraron correctamente las ramas del repositorio Git.
Se crearon varias ramas con contenido duplicado, lo que dificultó el seguimiento de cambios y la trazabilidad entre versiones.

Tras detectar este problema y consultar las recomendaciones del profesor, se decidió no eliminar las ramas existentes y comenzar a trabajar con una estructura más ordenada a partir de ese momento, aplicando un flujo de trabajo más coherente.  

## Gestión de diagramas y documentación.  

En las primeras iteraciones, los diagramas de análisis y diseño se subieron únicamente a la wiki, sin estar presentes en la rama correspondiente a la iteración.

Este desajuste provocó que la fecha de subida de algunos diagramas no coincidiera con la planificación original. Aunque este error no pudo corregirse para esas iteraciones, se tuvo en cuenta en las siguientes, subiendo simultáneamente documentación y código según la planificación establecida.  

## Organización de reuniones.  

Inicialmente se creó una página independiente para cada reunión del equipo. Tras recibir recomendaciones en clase, se decidió centralizar toda la información en una única página de reuniones, facilitando así el seguimiento del proyecto y evitando duplicidades.  

## Horas no planificadas inicialmente.  

Durante el desarrollo del proyecto, algunos miembros realizaron tareas de apoyo o asistencia en actividades que no estaban asignadas originalmente en la planificación.
Estas horas se han contabilizado como horas extra, justificadas por la necesidad de colaboración puntual para garantizar el avance del proyecto.