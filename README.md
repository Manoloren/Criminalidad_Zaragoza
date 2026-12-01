<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/branding/logotipo_oscuro.svg">
  <img src="docs/branding/logotipo_claro.svg" alt="zenda." width="280">
</picture>

<h3>Seguridad peatonal en Zaragoza</h3>
<p>Avisos de la comunidad, mapa de riesgo y ruta segura.<br>Despliegue piloto: <b>CitiZar</b></p>

<p>
  <img src="https://img.shields.io/badge/CPIFP-Los_Enlaces-E60026?style=flat-square" alt="CPIFP Los Enlaces">
  <img src="https://img.shields.io/badge/Curso-2026--27-52525B?style=flat-square" alt="Curso 2026-27">
  <img src="https://img.shields.io/badge/Ciclo-2.º_DAM_Dual-52525B?style=flat-square" alt="2.º DAM Dual">
  <img src="https://img.shields.io/badge/Fase-Análisis_y_diseño-52525B?style=flat-square" alt="Fase: análisis y diseño">
</p>

</div>

---

## Qué es Zenda

Zenda es una aplicación Android para moverse a pie por Zaragoza con más información. Los usuarios publican avisos sobre incidencias en la calle (falta de iluminación, pasos cortados, aglomeraciones conflictivas, altercados, hurtos y agresiones), la comunidad los confirma o los descarta, y la app los muestra en un mapa de riesgo por barrios.

Al calcular una ruta, Zenda enseña a la vez la más rápida y la más segura, explica por qué recomienda una u otra (minutos extra y alertas que evita) y deja decidir al usuario. En trayectos nocturnos largos con riesgo sugiere también transporte público, taxi o Uber.

Zenda no sustituye al 112, a la Policía Local ni a la Policía Nacional.

### Qué la distingue de otras aplicaciones

- Está pensada solo para peatones. No es una aplicación de tráfico rodado.
- Se limita a Zaragoza: el mapa no sale de la ciudad y el servidor rechaza avisos fuera de su término municipal.
- Se reporta en dos toques: se elige una categoría y se envía. La ubicación y la hora se toman de forma automática.
- Los avisos caducan solos según su categoría, y se archivan o se ocultan sin borrarse, para conservar el histórico estadístico.

## Estado del proyecto

El proyecto está en la fase de análisis y diseño. Hasta ahora se han entregado:

| Entrega | Contenido | Documento |
|---|---|---|
| Tarea 2 | Propuesta del proyecto | — |
| Tarea 3 | Acuerdo y especificación | — |
| T3.2 | Arquitectura de software y base de datos | [`docs/entregas`](docs/entregas) |
| T3.3 | Wireframes, casos de uso, metodología y herramientas de gestión | [`docs/entregas`](docs/entregas) |

Siguiente paso: modelo entidad-relación y entorno de desarrollo.

## Orden de desarrollo

1. Mapa y alertas.
2. Validación entre usuarios y Trust-Score.
3. Ruta segura y aviso de transporte.
4. Panel web de administración.

## Documentación

Toda la documentación está en [`docs/`](docs):

| Carpeta | Contenido |
|---|---|
| [`docs/entregas`](docs/entregas) | PDF de las entregas. |
| [`docs/wireframes`](docs/wireframes) | Pantallas de la app y del panel web. |
| [`docs/casos-de-uso`](docs/casos-de-uso) | Actores, diagrama y fichas de los casos de uso. |
| [`docs/metodologia`](docs/metodologia) | Metodología, herramientas y calendario de sprints. |
| [`docs/branding`](docs/branding) | Logotipo e isotipo. |

Diseño de las pantallas en [Figma](https://www.figma.com/design/1mGydD8isaBRuSR6Zsq7Be) y seguimiento de tareas en el [tablero de GitHub Projects](https://github.com/users/Manoloren/projects/4).

## Arquitectura

Cliente-servidor desacoplado:

```
App Android (Kotlin)  ─┐
                       ├─►  API REST (Spring Boot)  ─►  PostgreSQL + PostGIS
Panel web (React)     ─┘          │
                                  ├─►  Firebase Authentication / AWS Cognito
                                  ├─►  Firebase Cloud Messaging
                                  └─►  Datos Abiertos del Ayuntamiento de Zaragoza
```

Las contraseñas las gestiona un servicio externo (Firebase Authentication o AWS Cognito). La base de datos solo guarda un perfil mínimo con el identificador externo, el alias, el rol, el Trust-Score y el estado de bloqueo.

## Stack tecnológico

| Ámbito | Tecnología |
|---|---|
| App móvil | Kotlin 2.2, Jetpack Compose, Android 8.0 o superior (API 26) |
| Mapas | MapLibre Native 11.x con datos de OpenStreetMap |
| Backend | Java 21, Spring Boot 3.5, Spring Security 6.5 |
| Base de datos | PostgreSQL 16 con PostGIS 3.4 |
| Autenticación y avisos push | Firebase Authentication o AWS Cognito, y Firebase Cloud Messaging |
| Panel web | React 18 y Vite |
| Despliegue | Docker, Nginx y GitHub Actions |
| Pruebas | JUnit 5 y MockK |
| Diseño | Figma |

Versiones y licencias completas en la entrega T3.2.

## Privacidad

- La ubicación del usuario se trata solo en memoria. No se guarda ningún historial de trayectos ni direcciones IP.
- Los avisos públicos son anónimos y no identifican a ninguna persona.
- Cartografía de © colaboradores de OpenStreetMap, bajo licencia ODbL.

## Metodología

Scrum adaptado a dos personas, con sprints de dos semanas (doce entre el 30/11/2026 y el 30/05/2027, más una semana de margen), y un tablero Kanban en GitHub Projects. Detalle en [`docs/metodologia`](docs/metodologia).

## Equipo

| Nombre | Rol |
|---|---|
| Héctor Reyes Medina | Product Owner y desarrollo |
| Manuel Loren Ferrer | Scrum Master y desarrollo |

Tutor del proyecto: Javier Fuertes. CPIFP Los Enlaces, Zaragoza.
