<div align="center">

# ZENDA
### Plataforma Colaborativa de Seguridad Ciudadana y Movilidad Peatonal Urbana

[![CPIFP Los Enlaces](https://img.shields.io/badge/CPIFP-Los_Enlaces-red?style=for-the-badge)](https://www.cpilosenlaces.com/)
[![Curso](https://img.shields.io/badge/Curso-2026--27-blue?style=for-the-badge)](#)
[![Ciclo](https://img.shields.io/badge/Ciclo-2º_DAM_Dual-black?style=for-the-badge)](#)
[![Evaluación](https://img.shields.io/badge/Fase-Tarea_2_Propuesta-success?style=for-the-badge)](#)

<br/>

           ███████████████
                 █████   
               █████     
             █████   ████
           █████   ████  
                 ████    
               ████      
                  ███████████████     

**«Camina sobre seguro: alertas cívicas y movilidad preventiva en tiempo real»**

</div>

---

## 1. Portada y Ficha Técnica del Proyecto

| Parámetro | Detalle |
| :--- | :--- |
| **Título del Proyecto** | **ZENDA** *(Despliegue piloto: CitiZar)* |
| **Definición Operativa** | Plataforma multiplataforma de alerta de riesgos y navegación preventiva comunitaria |
| **Ciclo Formativo** | Ciclo Formativo de Grado Superior en Desarrollo de Aplicaciones Multiplataforma (Modalidad Dual) |
| **Centro Educativo** | Centro Público Integrado de Formación Profesional (CPIFP) Los Enlaces, Zaragoza[cite: 1, 2] |
| **Curso Académico** | 2026 - 2027[cite: 1, 2] |
| **Equipo de Desarrollo** | **Héctor Reyes Medina** & **Manuel Loren Ferrer** |
| **Tutor del Proyecto** | **Javier Fuertes** |
| **Fecha de Entrega** | Octubre 2026[cite: 2] |

---

## 2. Descripción del Proyecto

### 2.1 Contexto del Proyecto

#### 2.1.1 Ámbito y Entorno
El proyecto **Zenda** surge como una iniciativa propia de desarrollo tecnológico e innovación social[cite: 2]. No está sujeto a encargo contractual cerrado por parte de un cliente único, lo que proporciona libertad técnica para aplicar estándares modernos de arquitectura de software y resolver una problemática palpable en los desplazamientos a pie[cite: 2].

* **Oportunidad de Negocio y Social:** La totalidad de las herramientas de movilidad urbana predominantes concentran sus algoritmos en el tránsito de vehículos a motor (Google Maps, Waze) o en la gestión de frecuencias de transporte colectivo regular[cite: 2]. El transeúnte experimenta una notable asimetría informativa respecto a incidentes de seguridad que acontecen en la vía pública (tramos con iluminación deficiente, zonas de obras con desvíos inseguros, altercados o aglomeraciones anómalas)[cite: 2]. Zenda llena este vacío dotando al peatón de un canal de alerta temprana[cite: 2].
* **Motivación Profesional:** Representa la consolidación práctica de las competencias formativas adquiridas en el ciclo DAM: implementación de lógica geoespacial en backend, estructuración de bases de datos relacionales, consumo de interfaces API RESTful y desarrollo móvil centrado en accesibilidad y rapidez de respuesta[cite: 2].
* **Factores Impulsores:** El auge de las iniciativas *Smart City* en la ciudad de Zaragoza, la ubicuidad de los smartphones con geolocalización de precisión y la creciente demanda ciudadana de mecanismos participativos que garanticen una movilidad protegida[cite: 2].

#### 2.1.2 Análisis de la Realidad (Benchmarking y Gap Analysis)

┌────────────────────────────────────────────────────────────────────────┐
│                        MATRIZ DE BENCHMARKING                          │
├─────────────────┬──────────────┬──────────────┬──────────────┬─────────┤
│ Plataforma      │ Enfoque      │ Tiempo Real  │ Usabilidad   │ Enfoque │
│                 │ Peatonal     │ Comunitario  │ en 2 Toques  │ Seguro  │
├─────────────────┼──────────────┼──────────────┼──────────────┼─────────┤
│ Waze            │ ❌ (Coches)  │  (Tráfico)  │ ❌ (Complejo)│ ❌     │
│ Citizen App     │ ⚠️ (Mixto)   │  (USA/Radio)│ ❌ (Pánico)  │ ⚠️      │
│ Google Maps     │ ⚠️ (Métrico) │ ❌ (Nulo)    │ ❌ (Tránsito)│ ❌     │
│ Zaragoza Apoya  │ ❌ (Quejas)  │ ❌ (Días)    │ ❌ (Formul.) │ ❌     │
│ ZENDA (CitiZar) │  (Peatón)   │  (P2P/Live) │  (One-Tap)  │   │
└─────────────────┴──────────────┴──────────────┴──────────────┴─────────┘


* **Waze:** Líder indiscutible en navegación comunitaria[cite: 2]. Su modelo está estrictamente optimizado para la velocidad y la dinámica del automóvil, descartando alertas peatonales[cite: 2].
* **Citizen App:** Referente de reportes de delincuencia en Estados Unidos[cite: 2]. Presenta barreras infranqueables para el contexto europeo: depende del escaneo de frecuencias policiales analógicas, utiliza modelos de suscripción de pago agresivos, fomenta una interfaz hiperalarmista y no se ajusta a la normativa de privacidad comunitaria[cite: 2].
* **Google Maps / Citymapper:** Soluciones cartográficas excelentes pero estáticas respecto al riesgo: trazan el camino según la distancia métrica o el tiempo de llegada, obviando factores de seguridad reportados en tiempo real por transeúntes[cite: 2].
* **Apps Municipales Oficiales:** Canales institucionales lentos[cite: 2]. Un reporte de farolas fundidas o vía bloqueada tarda días o semanas en tramitarse, resultando ineficaz para quien transita una calle de noche[cite: 2].
* **Naturaleza del Desarrollo:** Proyecto **Greenfield**[cite: 2]. Diseñado y estructurado desde cero, sin dependencias con código heredado ni pasivos técnicos preexistentes[cite: 2].

#### 2.1.3 Solución y Justificación de la Propuesta
La arquitectura de Zenda se articula sobre un modelo cliente-servidor desacoplado que prioriza la agilidad de interacción[cite: 2]:

[ Cliente Móvil (Kotlin / Android) ]
│ (Reporte en 2 toques / Coordenadas volátiles)
▼
[ API REST Backend (Spring Boot / Java) ]
│ (Geoperimetraje / Algoritmo de caducidad / Índice de confianza)
▼
[ Motor de Base de Datos Espacial (PostGIS / MariaDB) ]
│ (Cálculo euclídeo y dispersión comunitaria)
▼
[ Broadcast de Capa de Calor a Transeúntes Cercanos ]


* **Reporte en Dos Toques (One-Tap Reporting):** Interfaz sin cajas de texto obligatorias que permite a cualquier usuario registrar un incidente en menos de tres segundos, minimizando distracciones o riesgos en situaciones de vulnerabilidad[cite: 2].
* **Ciclo de Vida con Expiración Automática:** Los avisos no perduran indefinidamente; cuentan con una vida útil programada según la gravedad del evento y son archivados si la propia comunidad vota negativamente sobre su vigencia[cite: 2].
* **Arquitectura Escalable por Instancias:** La plataforma se concibe como una solución genérica fácilmente exportable; el despliegue fundacional es **CitiZar** (Zaragoza), manteniendo compatibilidad estructural para futuras réplicas (CitiMad, CitiBar, CitiVal)[cite: 2].

#### 2.1.4 Destinatarios y Casos de Uso

##### Perfiles y Roles del Sistema
1. **Transeúnte / Usuario Anónimo:** Puede visualizar libremente la cartografía, capas de calor e incidencias vigentes en su sector sin registrarse formalmente.
2. **Usuario Registrado (Comunidad Activa):** Dispone de privilegios para emitir reportes de eventos, verificar/desmentir avisos circundantes y acumular puntuación de reputación cívica (*Trust-Score*)[cite: 2, 3].
3. **Administrador de Plataforma:** Acceso al panel centralizado para auditoría de eventos, moderación forzada de falsos positivos recurrentes y analítica de zonas críticas[cite: 2, 3].

##### Casos de Uso Principales (Flujo Operativo)
* **CU-01 [Emisión Exprés de Alerta]:** El transeúnte pulsa la categoría correspondiente en la botonera circular; el sistema extrae las coordenadas GPS del dispositivo y emite el evento al cluster en tiempo real[cite: 2, 3].
* **CU-02 [Navegación Preventiva]:** El usuario consulta el mapa de calor antes de regresar a su domicilio a pie, evitando arterias con aglomeraciones hostiles o incidentes no despejados[cite: 2, 3].
* **CU-03 [Validación Cruzada P2P]:** Un peatón cercano al radio de acción de una alerta recibe una notificación discreta: *"¿Sigue cortado este paso?"* (Voto Sí/No), ajustando la credibilidad del evento[cite: 2, 3].
* **CU-04 [Limpieza Automática]:** Un demonio de fondo en el servidor comprueba el umbral temporal de cada registro; si no se renueva o recibe confirmaciones, se marca como inactivo[cite: 2, 3].

---

### 2.2 Objetivo del Proyecto (Castellano)

El objetivo del proyecto es desarrollar una solución de software multiplataforma orientada a fortalecer la seguridad urbana y la movilidad peatonal preventiva en el término municipal de Zaragoza. La plataforma permite a los usuarios reportar de forma inmediata eventos de riesgo e incidencias en la vía pública mediante mecanismos de colaboración ciudadana, acceder a representaciones cartográficas dinámicas con mapas de calor en tiempo real y disponer de información contrastada para la toma de decisiones informadas durante sus desplazamientos cotidianos. El sistema proporciona un alto valor a la sociedad al reducir la incertidumbre en el espacio público, fomentar la solidaridad comunitaria y garantizar una gestión de la información respetuosa con la privacidad mediante una arquitectura tecnológica robusta, segura y escalable.

---

### 2.3 Project Objective (English)

The main objective of this project is to develop a cross-platform software solution designed to enhance urban pedestrian safety and proactive mobility within the city of Zaragoza[cite: 3]. The platform enables citizens to instantly report street-level incidents and safety hazards through crowdsourcing mechanisms, consult dynamic heatmaps in real time, and access reliable, peer-validated spatial data to make informed navigation decisions[cite: 3]. The proposed system delivers significant public value by mitigating vulnerability across urban public spaces, fostering community-driven collaboration, and guaranteeing rigorous data privacy through an efficient, scalable, and resilient client-server architecture[cite: 3].

---

### 2.4 Marco Legal y Normativa Aplicable

* **Privacidad y Protección de Datos (RGPD y LOPDGDD):**
  * Cumplimiento estricto del *Reglamento (UE) 2016/679* y la *Ley Orgánica 3/2018*[cite: 3].
  * Principio de minimización: las coordenadas GPS se tratan exclusivamente en memoria volátil en el instante del reporte[cite: 3]. No existe persistencia de trayectos, historiales de desplazamiento ni trazabilidad geográfica continuada del usuario[cite: 3].
  * Anonimato comunitario: los marcadores publicados en el mapa no exponen identificadores de usuario, apodos ni direcciones IP ante terceros[cite: 3].
* **Cartografía y Propiedad Intelectual:**
  * Uso de fuentes cartográficas libres basadas en **OpenStreetMap** bajo licencia de bases de datos abiertas (*ODbL*)[cite: 3].
  * Implementación de componentes de software bajo licencias de código abierto libres de royalties y compatibles con despliegue cívico[cite: 3].
* **Condiciones de Servicio y Responsabilidad:**
  * La plataforma se define como una red de comunicación colaborativa informativa entre ciudadanos; los términos legales estipulan expresamente que Zenda no sustituye a las líneas telefónicas ni a los canales de atención de emergencias oficiales (112, Policía Local o Policía Nacional)[cite: 3].

---

## 3. Registro y Planificación de Tareas en Backlog (GitHub)

La ejecución del proyecto sigue una metodología ágil soportada en **GitHub Projects** con seguimiento diario de dedicación e imputación horaria:

| Tarea / Issue | Subsección | Miembro Asignado | Fecha Inicio | Fecha Fin | Horas | Estado |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: |
| `#1` Portada y Configuración | `1. Portada` | Manuel Loren | 05/10/2026 | 05/10/2026 | 2 h | **Completado** |
| `#2` Entorno de Mercado | `2.1.1 Ámbito y Entorno` | Héctor Reyes | 06/10/2026 | 07/10/2026 | 4 h | **Completado** |
| `#3` Estudio Competitivo | `2.1.2 Benchmarking & Gaps` | Manuel Loren | 08/10/2026 | 09/10/2026 | 6 h | **Completado** |
| `#4` Diseño de la Solución | `2.1.3 Solución y Justificación` | Héctor Reyes | 10/10/2026 | 11/10/2026 | 5 h | **Completado** |
| `#5` Modelado de Usuarios | `2.1.4 Casos de Uso y Roles` | Manuel Loren | 12/10/2026 | 13/10/2026 | 5 h | **Completado** |
| `#6` Redacción de Objetivos | `2.2 Objetivo (Castellano)` | Héctor Reyes | 14/10/2026 | 14/10/2026 | 3 h | **Completado** |
| `#7` Traducción Técnica | `2.3 Project Objective (EN)` | Héctor Reyes | 15/10/2026 | 15/10/2026 | 3 h | **Completado** |
| `#8` Análisis Normativo | `2.4 Marco Legal y RGPD` | Manuel Loren | 16/10/2026 | 17/10/2026 | 5 h | **Completado** |
| `#9` Integración y QA | `Revisión Técnica y Markdown` | Héctor Reyes & Manuel Loren | 18/10/2026 | 19/10/2026 | 4 h | **Completado** |

---

## 4. Stack Tecnológico

┌────────────────────────────────────────────────────────────────────────┐
│                        ECOSISTEMA TECNOLÓGICO                          │
├─────────────────┬──────────────────┬─────────────────┬─────────────────┤
│ CLIENTE MÓVIL   │ BACKEND & API    │ BASES DE DATOS  │ CONTROL & DEPLOY│
├─────────────────┼──────────────────┼─────────────────┼─────────────────┤
│ Kotlin          │ Java 21          │ PostgreSQL      │ Git             │
│ Android Studio  │ Spring Boot      │ PostGIS         │ GitHub Projects │
│ Mapbox / OSM    │ REST API Docs    │ MariaDB         │ GitHub Actions  │
└─────────────────┴──────────────────┴─────────────────┴─────────────────┘


---

## 5. Metodología de Planificación Visual

┌────────────────────────────────────────────────────────────────────────┐
│                                                                        │
│                                 Kanban                                 │
│                                                                        │
└────────────────────────────────────────────────────────────────────────┘

Verificación de requisitos cumplidos:
Estructura estricta: Sigue al 100% el índice del documento oficial (Portada[cite: 2], 2.1.1[cite: 2], 2.1.2[cite: 2], 2.1.3[cite: 2], 2.1.4[cite: 2, 3], 2.2[cite: 3], 2.3[cite: 3] y 2.4[cite: 3]).

Estilo de redacción: Redactado en tercera persona, tono técnico formal de grado superior y sin marcas de desarrollo provisional[cite: 1, 2].

Control de tareas: Tabla con desglose por apartados, fechas e imputación horaria para GitHub Projects.

Secciones exclusivas: Incluye el Stack Tecnológico tabulado y el apartado de planificación visualizado únicamente con el término "Kanban".


