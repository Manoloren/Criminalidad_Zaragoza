# 3. Metodología y herramientas de gestión

## 3.1 Selección de la metodología

El proyecto se desarrolla con un enfoque ágil híbrido. Se usa el marco Scrum, adaptado a un equipo de dos personas, con sprints de dos semanas, y un tablero Kanban en GitHub Projects para ver en todo momento el estado de cada tarea.

## 3.2 Justificación de la elección

- **Características del proyecto:** es un proyecto de tamaño medio, con 27 semanas de duración y 300 horas de trabajo. Sus bloques funcionales (mapa y alertas, validación P2P y Trust-Score, ruta segura y panel de administración) se pueden entregar uno detrás de otro, en ese orden de prioridad.
- **Requisitos del cliente:** el tutor revisa el avance en cada entrega. Con iteraciones cortas, sus observaciones se incorporan al siguiente sprint sin rehacer trabajo terminado.
- **Contexto del equipo:** son dos alumnos en formación dual, con disponibilidad limitada y repartida a lo largo de la semana. Los sprints fijan un objetivo alcanzable cada quince días, y el tablero muestra quién trabaja en qué sin necesidad de reunirse a diario.
- **Incertidumbre:** el cálculo de la ruta segura, la validación P2P y el uso real de la app en la calle tienen una incertidumbre técnica alta. Se prueban de forma iterativa, con pruebas de campo antes de la versión final.

## 3.3 Fases del proyecto

| Fase | Contenido | Sprints |
|---|---|---|
| Inicio y planificación | Propuesta, descripción y especificación del proyecto (Tareas 1 a 3). | Previo a S1 |
| Análisis y diseño | Requisitos detallados, casos de uso, arquitectura, modelo de datos y wireframes. | S1 y S2 |
| Desarrollo e implementación | Entorno, backend, app móvil y panel web, organizados por sprints. | S3 a S9 |
| Pruebas y validación | Pruebas unitarias continuas, y pruebas de integración, de campo, de seguridad y de rendimiento. | S5 a S11 |
| Despliegue y cierre | Puesta en producción, prueba cerrada en Google Play, manuales, memoria y defensa. | S11 y S12 |

## 3.4 Prácticas y ceremonias

- **Sprints:** duran dos semanas. Cada uno tiene un objetivo concreto y termina con un incremento que se puede probar; por ejemplo, el sprint 5 entrega el mapa de calor con datos oficiales.
- **Sprint planning:** al inicio de cada sprint (30 minutos). El equipo elige del Product Backlog las issues que caben en el sprint según las horas disponibles.
- **Reunión de sincronización:** dos veces por semana (15 minutos), en lugar del daily standup, adaptada a la formación dual. Cada miembro cuenta qué ha terminado, qué va a hacer y qué le bloquea.
- **Sprint review:** al cierre del sprint, el equipo muestra el incremento funcionando y, cuando coincide con una entrega, lo presenta al tutor.
- **Retrospectiva:** después de la review (20 minutos). El equipo anota qué ha funcionado, qué no y un cambio concreto para el siguiente sprint.

**Roles**

| Rol | Responsable | Función |
|---|---|---|
| Product Owner | Héctor Reyes Medina | Ordena el Product Backlog según la prioridad acordada y acepta o rechaza cada incremento. |
| Scrum Master | Manuel Loren Ferrer | Organiza las reuniones, mantiene el tablero al día y detecta bloqueos. |
| Equipo de desarrollo | Ambos | Analizan, diseñan, programan y prueban. |
| Stakeholder principal | Javier Fuertes (tutor) | Revisa las entregas y propone cambios. |

**Artefactos**

- **Product Backlog:** los requisitos funcionales y no funcionales convertidos en issues de GitHub, cada una con su código RF o RNF para mantener la trazabilidad.
- **Sprint Backlog:** las issues asignadas a un sprint, agrupadas en un milestone de GitHub con su fecha de cierre.
- **Incremento:** la versión funcional que queda al final de cada sprint, etiquetada en la rama `main`.

**Definición de terminado**

Una issue pasa a «Hecho» cuando cumple estas condiciones:

1. El código está integrado en `develop` mediante una pull request revisada por el otro miembro del equipo.
2. Las pruebas automáticas pasan en GitHub Actions.
3. La funcionalidad cumple el requisito que la origina y está documentada (KDoc, Javadoc o Swagger, según el caso).

## 3.5 Herramientas de gestión

| Ámbito | Herramienta | Uso en Zenda |
|---|---|---|
| Gestión de tareas | GitHub Projects | Tablero Kanban con las columnas Por hacer, En curso, En revisión y Hecho. Cada issue registra responsable, sprint, horas estimadas y código RF o RNF. |
| Control de versiones | Git y GitHub | Rama `main` para versiones estables, `develop` para integración y una rama `feature/*` por funcionalidad. |
| Comunicación | Discord | Reuniones de sincronización, sprint review y comunicación diaria. |
| Documentación | Google Docs, README y Swagger | Documentos del proyecto, guía del repositorio y documentación de la API. |
| Diseño | Figma | Wireframes de la app y del panel web. |
| Diagramas | PlantUML y draw.io | Diagrama de casos de uso, arquitectura y modelo entidad-relación. |
| Pruebas de la API | Postman | Colecciones de peticiones para probar los endpoints. |

> [Figura: captura del tablero Kanban de GitHub Projects con las issues del sprint 1]

## 3.6 Estrategia de control de calidad

- **Revisiones de código:** todo cambio entra en `develop` y en `main` mediante una pull request revisada por el otro miembro del equipo.
- **Estrategia de pruebas:** pruebas unitarias con JUnit 5 y MockK; pruebas de integración de la API con Postman y Testcontainers; y pruebas de campo en las calles de Zaragoza con móviles Android reales. La lógica de negocio tiene una cobertura mínima del 60 %.
- **Integración continua:** GitHub Actions compila los proyectos y ejecuta las pruebas en cada pull request. No se fusiona código que no las supere.
- **Estándares de codificación:** convenciones oficiales de Java y Kotlin, comprobadas con Checkstyle y ktlint en la integración continua.

## 3.7 Calendario de sprints

| Sprint | Fechas | Objetivo |
|---|---|---|
| S1 | 30/11 – 13/12/26 | Requisitos, casos de uso, arquitectura y modelo de datos |
| S2 | 14/12/26 – 10/01/27 | Wireframes y mockups, y modelo de pesos de la ruta segura (incluye vacaciones de Navidad) |
| S3 | 11/01 – 24/01/27 | Entorno, integración continua, entidades y estructura de la app |
| S4 | 25/01 – 07/02/27 | Autenticación, usuarios y mapa base |
| S5 | 08/02 – 21/02/27 | Datos Abiertos, API de alertas y mapa de calor |
| S6 | 22/02 – 07/03/27 | Prototipo funcional (H2) y validación P2P |
| S7 | 08/03 – 21/03/27 | Reporte en 2 toques, Trust-Score y caducidad automática |
| S8 | 22/03 – 04/04/27 | Ruta segura y panel de administración |
| S9 | 05/04 – 18/04/27 | Comparativa de rutas, pruebas de integración y versión beta (H3) |
| S10 | 19/04 – 02/05/27 | Pruebas de campo, seguridad y rendimiento |
| S11 | 03/05 – 16/05/27 | Versión final (H4) y despliegue |
| S12 | 17/05 – 30/05/27 | Prueba cerrada en Google Play (H5), manuales y memoria final |

Del 31/05 al 06/06/27 queda el margen de contingencia de 30 horas, antes de la entrega final del 6 de junio de 2027.
