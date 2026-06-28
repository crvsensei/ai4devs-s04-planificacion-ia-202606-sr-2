# Epic: FlowSync MVP

Backlog de User Stories derivado de `docs/PRD.md`. Todas las historias pertenecen al mismo Epic.

---

## Módulo: Autenticación y gestión de cuenta

### US-01
**Como visitante quiero crear una cuenta con email y contraseña, para acceder a FlowSync (Complejidad media).**

**Criterios de aceptación:**
1. El formulario de registro exige email y contraseña; la contraseña debe tener al menos 8 caracteres.
2. Si la contraseña tiene menos de 8 caracteres, el sistema muestra un mensaje de error comprensible (no un error técnico).
3. Si el email ya está registrado, el sistema lo indica claramente y ofrece ir al inicio de sesión.
4. Tras un registro exitoso, el usuario queda autenticado mediante token de acceso.
5. Los datos del nuevo usuario no son visibles para otros usuarios.

### US-02
**Como usuario registrado quiero iniciar sesión con mi email y contraseña, para acceder a mis tareas (Complejidad media).**

**Criterios de aceptación:**
1. Un usuario con credenciales válidas accede a su espacio personal de tareas.
2. Si las credenciales son incorrectas, el sistema muestra un mensaje de error comprensible.
3. La sesión se mantiene mediante tokens de acceso.
4. Tras iniciar sesión, el usuario solo ve sus propias tareas.
5. No se requiere verificación de email por enlace ni funcionalidad de "recordar contraseña" en el MVP.

### US-03
**Como usuario autenticado quiero cerrar sesión, para proteger mi cuenta en dispositivos compartidos (Complejidad baja).**

**Criterios de aceptación:**
1. Existe una acción visible para cerrar sesión estando autenticado.
2. Al cerrar sesión, el token de acceso deja de ser válido para operaciones protegidas.
3. Tras cerrar sesión, el usuario es redirigido a una pantalla pública (p. ej. inicio de sesión).
4. No se puede acceder a las tareas del usuario sin volver a autenticarse.

### US-04
**Como nuevo usuario quiero ver una pantalla de bienvenida tras registrarme, para entender qué hace FlowSync y crear mi primera tarea (Complejidad baja).**

**Criterios de aceptación:**
1. Tras el registro exitoso, el usuario llega a una pantalla de onboarding mínimo (no directamente al listado vacío sin contexto).
2. La pantalla explica en una frase qué hace FlowSync.
3. La pantalla invita explícitamente a crear la primera tarea.
4. Desde la pantalla de bienvenida el usuario puede iniciar la creación de una tarea.

---

## Módulo: Gestión de tareas (CRUD)

### US-05
**Como usuario autenticado quiero crear una tarea indicando al menos un título, para registrar mis pendientes (Complejidad media).**

**Criterios de aceptación:**
1. El usuario puede crear una tarea con título obligatorio.
2. La descripción y la fecha límite son opcionales al crear.
3. Una tarea recién creada nace con estado `pending`.
4. La tarea creada aparece en el listado del usuario.
5. Si falta el título, el sistema muestra un error de validación comprensible.

### US-06
**Como usuario autenticado quiero ver el listado de mis tareas, para conocer mis pendientes (Complejidad baja).**

**Criterios de aceptación:**
1. El usuario autenticado ve únicamente sus propias tareas.
2. Cada tarea muestra al menos título, estado y fecha límite (si existe).
3. El listado carga en menos de 1 segundo para usuarios con hasta 200 tareas.
4. La interfaz del listado es usable en navegador de escritorio y móvil (web responsive).

### US-07
**Como usuario autenticado quiero editar cualquier campo de una tarea existente, para mantener mis pendientes actualizados (Complejidad media).**

**Criterios de aceptación:**
1. El usuario puede modificar título, descripción, estado y fecha límite de una tarea propia.
2. Los cambios se persisten y se reflejan en el listado.
3. No se puede editar tareas de otros usuarios.
4. Las validaciones (p. ej. título obligatorio) se aplican también en edición.

### US-08
**Como usuario autenticado quiero borrar una tarea, para eliminar pendientes que ya no necesito (Complejidad baja).**

**Criterios de aceptación:**
1. El usuario puede eliminar una tarea propia desde la interfaz.
2. Tras borrarla, la tarea deja de aparecer en el listado.
3. No se puede borrar tareas de otros usuarios.

### US-09
**Como usuario autenticado quiero cambiar el estado de una tarea, para marcarla como completada o archivarla (Complejidad baja).**

**Criterios de aceptación:**
1. El usuario puede cambiar el estado de una tarea entre `pending`, `completed` y `archived`.
2. El estado actualizado se refleja de inmediato en el listado.
3. Una tarea recién creada solo puede partir de `pending` (no de otro estado inicial).

---

## Módulo: Organización y filtrado

### US-10
**Como usuario autenticado quiero filtrar mis tareas por estado, para ver solo pendientes, completadas o archivadas (Complejidad baja).**

**Criterios de aceptación:**
1. El usuario puede filtrar el listado por estado (`pending`, `completed`, `archived`).
2. Al aplicar un filtro, solo se muestran tareas que coinciden con ese estado.
3. El usuario puede volver a ver todas las tareas o cambiar de filtro.

### US-11
**Como usuario autenticado quiero que mis tareas se ordenen mostrando primero las más relevantes para hoy, para priorizar lo urgente (Complejidad media).**

**Criterios de aceptación:**
1. Por defecto, el listado muestra las tareas ordenadas de forma que las más relevantes para "hoy" aparezcan primero.
2. El criterio exacto de ordenación queda definido por el equipo durante el refinamiento, pero el comportamiento por defecto es consistente.
3. La ordenación se aplica sin que el usuario tenga que configurarla manualmente.

### US-12
**Como usuario autenticado sin tareas visibles quiero ver un estado vacío con una invitación a crear la primera, para saber cómo empezar (Complejidad baja).**

**Criterios de aceptación:**
1. Si el usuario no tiene ninguna tarea (cuenta nueva o todas archivadas/filtradas fuera de vista), se muestra un estado vacío.
2. El estado vacío incluye una invitación clara a crear la primera tarea.
3. Desde el estado vacío el usuario puede iniciar la creación de una tarea.

---

## Módulo: Exportación

### US-13
**Como usuario autenticado quiero exportar mis tareas a un archivo CSV, para llevarme mis datos fuera de FlowSync (Complejidad media).**

**Criterios de aceptación:**
1. El usuario puede descargar un archivo CSV con sus tareas.
2. El CSV incluye, como mínimo, título, descripción, estado y fecha límite de cada tarea.
3. Solo se exportan las tareas del usuario autenticado.
4. El archivo se genera correctamente aunque algunas tareas no tengan descripción o fecha límite.

---

## Módulo: Sincronización con Google Calendar

### US-14
**Como usuario autenticado quiero conectar mi cuenta de Google mediante OAuth, para sincronizar mis tareas con Google Calendar (Complejidad alta).**

**Criterios de aceptación:**
1. El usuario puede iniciar el flujo de autorización OAuth con Google desde FlowSync.
2. Tras autorizar, FlowSync almacena los tokens de Google de forma segura.
3. Los tokens de Google de un usuario no son accesibles por otros usuarios.
4. Una vez conectado, el usuario ve indicación de que su Google Calendar está vinculado.

### US-15
**Como usuario con Google conectado quiero que mis tareas con fecha límite aparezcan como eventos en Google Calendar, para ver mis pendientes en el calendario sin copiarlos a mano (Complejidad alta).**

**Criterios de aceptación:**
1. Las tareas con fecha límite generan un evento correspondiente en el Google Calendar del usuario.
2. Las tareas sin fecha límite no generan eventos en Google Calendar.
3. La sincronización es primariamente FlowSync → Google Calendar.
4. Las operaciones de sincronización quedan registradas en logs para diagnóstico.

### US-16
**Como usuario con Google conectado quiero que al cambiar la fecha de una tarea en FlowSync se actualice el evento en Google Calendar, para mantener ambos alineados (Complejidad alta).**

**Criterios de aceptación:**
1. Si el usuario modifica la fecha límite de una tarea sincronizada, el evento correspondiente en Google Calendar se actualiza.
2. Si se añade fecha límite a una tarea que no la tenía, se crea el evento en Google Calendar.
3. Si se elimina la fecha límite de una tarea, el evento correspondiente se elimina o deja de sincronizarse según corresponda.

### US-17
**Como usuario con Google conectado quiero que al completar o borrar una tarea en FlowSync el evento en Google Calendar se elimine o marque según corresponda, para que mi calendario refleje la realidad (Complejidad alta).**

**Criterios de aceptación:**
1. Al marcar una tarea como `completed`, el evento correspondiente en Google Calendar se elimina o marca según corresponda.
2. Al borrar una tarea en FlowSync, el evento correspondiente en Google Calendar se elimina.
3. Al archivar una tarea, el comportamiento del evento en calendario es coherente con el cambio de estado en FlowSync.

### US-18
**Como usuario con Google conectado quiero desconectar mi cuenta de Google en cualquier momento, para dejar de sincronizar sin perder mis tareas en FlowSync (Complejidad media).**

**Criterios de aceptación:**
1. El usuario puede desconectar su cuenta de Google desde la configuración o equivalente.
2. Tras desconectar, FlowSync deja de sincronizar con Google Calendar.
3. Las tareas ya creadas en FlowSync no se borran al desconectar.
4. Los tokens de Google del usuario se revocan o dejan de usarse tras la desconexión.

### US-19
**Como usuario con Google conectado quiero que mis tareas se guarden en FlowSync aunque falle la sincronización con Google, para no perder mis datos ante errores de la API (Complejidad alta).**

**Criterios de aceptación:**
1. Si la API de Google no está disponible o devuelve error, la operación sobre la tarea en FlowSync se completa correctamente.
2. El usuario recibe feedback comprensible cuando la sincronización falla (no un error técnico crudo).
3. El sistema reintenta la sincronización más tarde tras un fallo.
4. Las operaciones de sincronización fallidas quedan registradas en logs para diagnóstico.
