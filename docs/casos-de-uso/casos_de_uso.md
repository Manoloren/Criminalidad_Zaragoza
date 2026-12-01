# Zenda (CitiZar) · Casos de uso (T3.3)

## 1.1 Actores

| Actor | Descripción | Permisos principales |
|---|---|---|
| Usuario invitado | Persona que usa la app sin cuenta. | Ver el mapa de riesgo de Zaragoza, buscar direcciones, ver el detalle de las alertas activas y comparar rutas. No puede emitir ni validar alertas. |
| Usuario registrado | Usuario con sesión iniciada mediante Firebase Authentication o AWS Cognito. Hereda todo lo que puede hacer el invitado. | Emitir alertas en 2 toques, validar alertas cercanas (a menos de 50 m) y consultar su perfil, Trust-Score e historial. Si su Trust-Score baja de 20 o está bloqueado, no puede emitir alertas. |
| Administrador | Usuario con rol `ADMIN` que trabaja desde el panel web (React + Vite). Accede con el mismo servicio externo. | Moderar alertas cambiando su estado (`ACTIVA`, `ARCHIVADA`, `OCULTA`), bloquear y desbloquear perfiles, configurar categorías, pesos y caducidades, ver estadísticas, exportar CSV y forzar la carga de Datos Abiertos. Cada acción queda en el registro de auditoría. |

## 1.3 Especificación de casos de uso

### CU-01 · Consultar mapa, buscar dirección y ver alertas

| Campo | Descripción |
|---|---|
| Actor | Usuario invitado (y por herencia, usuario registrado) |
| Precondición | La app está abierta. No necesita sesión iniciada. |
| Flujo principal | 1. El sistema muestra el mapa de Zaragoza en modo oscuro con el nivel de riesgo por barrio o zona.<br>2. El usuario aplica, si quiere, filtros rápidos por categoría o por antigüedad.<br>3. El usuario escribe una dirección en la barra de búsqueda.<br>4. El sistema solo devuelve resultados dentro del término municipal de Zaragoza y centra el mapa en la dirección elegida.<br>5. El usuario toca una alerta.<br>6. El sistema muestra su categoría, gravedad, capa (oficial o comunitaria) y número de confirmaciones y descartes; el tiempo y la nota se ven al pulsar el icono de información. |
| Flujo alternativo | 4a. Si la dirección está fuera de Zaragoza, el sistema informa de que el servicio solo cubre esta ciudad. |
| Postcondición | El usuario ve el estado actual de la zona. Solo aparecen alertas en estado `ACTIVA`, y la cámara del mapa no sale de los límites de Zaragoza. |

### CU-02 · Comparar ruta rápida y ruta segura

| Campo | Descripción |
|---|---|
| Actor | Usuario invitado (y por herencia, usuario registrado) |
| Precondición | El origen y el destino están dentro de Zaragoza. |
| Flujo principal | 1. El usuario introduce el origen y el destino, o pulsa «Calcular ruta» desde el detalle de una alerta.<br>2. El sistema calcula la ruta más rápida y una ruta segura que evita los tramos con alertas activas, según su gravedad y la hora.<br>3. El sistema muestra las dos opciones con su tiempo y distancia.<br>4. El sistema explica el motivo de la ruta segura: los minutos extra y las alertas que evita (por ejemplo, «+3 min · Evita 2 alertas activas»).<br>5. El usuario elige la ruta que prefiere. |
| Extensión | CU-10: si el trayecto es nocturno, largo y pasa por zonas con alertas de peso, el sistema añade una tarjeta que sugiere valorar transporte público, taxi o Uber. |
| Postcondición | El usuario decide con la información completa. La ubicación se usa solo en memoria y no se guarda el trayecto. |

### CU-03 · Iniciar sesión y gestionar cuenta

| Campo | Descripción |
|---|---|
| Actor | Usuario invitado (también lo usa el administrador) |
| Precondición | El usuario tiene conexión a internet. |
| Flujo principal | 1. El usuario elige «Continuar con Google» o introduce su correo y contraseña. Si no tiene cuenta, pulsa «Regístrate».<br>2. La app delega la autenticación en Firebase Authentication o AWS Cognito, que devuelve un token JWT.<br>3. El backend valida el token en cada petición privada.<br>4. Si es el primer acceso, el sistema crea un perfil con `uid_externo`, alias, rol `USUARIO`, Trust-Score 50 y sin bloqueo.<br>5. Desde la cuenta, el usuario puede cambiar su alias o cerrar sesión. |
| Flujo alternativo | 1a. El usuario pulsa «Seguir como invitado». El sistema le explica lo que puede hacer sin cuenta y abre el mapa. |
| Postcondición | El usuario tiene sesión iniciada. Zenda no guarda contraseñas en su base de datos: solo la tabla mínima de perfiles. |

### CU-04 · Emitir alerta en 2 toques

| Campo | Descripción |
|---|---|
| Actor | Usuario registrado |
| Precondición | Sesión iniciada, perfil no bloqueado, Trust-Score igual o superior a 20 y permiso de ubicación concedido. |
| Flujo principal | 1. El usuario pulsa el botón rojo de reportar.<br>2. Toque 1: elige una de las seis categorías de seguridad peatonal.<br>3. El sistema toma de forma automática la ubicación y la hora.<br>4. Toque 2: el usuario pulsa «Enviar aviso».<br>5. El backend comprueba con PostGIS que el punto está dentro de Zaragoza y le asigna el barrio.<br>6. El sistema guarda la alerta en estado `ACTIVA`, con la caducidad que corresponde a su categoría. |
| Extensión | CU-11: antes del paso 4, el usuario puede escribir una descripción de hasta 200 caracteres y, de forma opcional, adjuntar una foto del entorno en la que no se identifique a personas. La foto nunca es obligatoria. |
| Flujo alternativo | 5a. Si el punto está fuera de Zaragoza, el sistema rechaza el aviso y explica el motivo. |
| Postcondición | La alerta aparece en el mapa de forma anónima, sin datos que identifiquen al autor. |

### CU-05 · Validar alerta cercana (P2P)

| Campo | Descripción |
|---|---|
| Actor | Usuario registrado |
| Precondición | Sesión iniciada, una alerta `ACTIVA` a menos de 50 m y ningún voto previo del usuario en esa alerta. |
| Flujo principal | 1. El sistema detecta la cercanía y muestra un aviso discreto en la parte inferior de la pantalla.<br>2. El usuario pulsa «Sigue ahí» o «Despejado».<br>3. El sistema registra el voto (uno por usuario y alerta).<br>4. El sistema actualiza el recuento de la alerta.<br>5. El sistema ejecuta CU-12 para actualizar el Trust-Score del autor. |
| Inclusión | CU-12: el Trust-Score del autor (de 0 a 100) sube con las confirmaciones y baja con los descartes. Si baja de 20, se suspende su emisión de alertas y se avisa al administrador. |
| Flujo alternativo | 2a. El usuario pulsa «Ahora no» y no se registra ningún voto. |
| Postcondición | La alerta refleja la opinión de quienes están en la zona, y la fiabilidad de su autor queda actualizada. |

### CU-06 · Consultar perfil e historial

| Campo | Descripción |
|---|---|
| Actor | Usuario registrado |
| Precondición | Sesión iniciada. |
| Flujo principal | 1. El usuario abre la pestaña Perfil.<br>2. El sistema muestra su alias, su Trust-Score sobre 100, las confirmaciones recibidas y las validaciones hechas.<br>3. El sistema lista sus avisos con su estado (Activa, Caducada o Retirada por moderación) y su número de confirmaciones y descartes. |
| Postcondición | El usuario conoce su nivel de confianza y el resultado de sus avisos. No se muestra ni se guarda ningún historial de trayectos. |

### CU-07 · Moderar alertas (borrado lógico) y bloquear perfiles

| Campo | Descripción |
|---|---|
| Actor | Administrador |
| Precondición | Sesión iniciada en el panel web con rol `ADMIN`. |
| Flujo principal | 1. El administrador filtra las alertas por barrio, fuente y estado.<br>2. Revisa los recuentos y el Trust-Score del autor.<br>3. Cambia el estado de la alerta a `ACTIVA`, `ARCHIVADA` u `OCULTA`.<br>4. El sistema retira del mapa las alertas que no están en estado `ACTIVA`, sin borrarlas físicamente de la base de datos.<br>5. Si hace falta, el administrador bloquea o desbloquea al autor.<br>6. El sistema registra cada acción en la tabla de auditoría y notifica al autor el cambio de estado de su alerta. |
| Postcondición | El mapa muestra solo las alertas válidas y el histórico se conserva para las estadísticas. Un perfil bloqueado no puede emitir ni validar alertas. |

### CU-08 · Ver estadísticas, exportar CSV y forzar carga de Datos Abiertos

| Campo | Descripción |
|---|---|
| Actor | Administrador |
| Precondición | Sesión iniciada en el panel web con rol `ADMIN`. |
| Flujo principal | 1. El administrador consulta las estadísticas por barrio y franja horaria, que incluyen también las alertas archivadas y ocultas.<br>2. Pulsa «Exportar CSV» para descargar el listado filtrado.<br>3. Si los datos oficiales no están al día, pulsa «Forzar carga de Datos Abiertos».<br>4. El sistema importa las incidencias peatonales del portal del Ayuntamiento como alertas de fuente oficial.<br>5. El sistema registra la exportación y la carga en la tabla de auditoría. |
| Flujo alternativo | 4a. Si la importación falla, el sistema sigue funcionando con la capa comunitaria y reintenta la carga al día siguiente. |
| Postcondición | El administrador dispone de datos actualizados y exportables, y cada acción queda registrada en auditoría. |

### CU-09 · Configurar categorías, pesos y caducidades

| Campo | Descripción |
|---|---|
| Actor | Administrador |
| Precondición | Sesión iniciada en el panel web con rol `ADMIN`. |
| Flujo principal | 1. El administrador abre la sección «Categorías y pesos».<br>2. Selecciona una de las seis categorías de seguridad peatonal.<br>3. Ajusta su peso de severidad, su vida media y sus horas de caducidad.<br>4. Guarda los cambios.<br>5. El sistema aplica los nuevos valores al cálculo del mapa de calor y de la ruta segura, y registra el cambio en la tabla de auditoría. |
| Postcondición | Los parámetros de la categoría quedan actualizados y el cambio queda registrado en auditoría. Las alertas ya publicadas conservan la fecha de caducidad que tenían. |
