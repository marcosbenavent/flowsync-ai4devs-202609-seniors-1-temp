## ADDED Requirements

### Requirement: Lista única compartida
El sistema SHALL ofrecer una sola lista con todas las tareas del espacio, idéntica para cualquier persona registrada, sin tareas privadas ni vistas por persona.

#### Scenario: Dos personas ven lo mismo
- **WHEN** dos personas con sesión distintas piden `GET /api/v1/tasks` sin que nada cambie entre ambas peticiones
- **THEN** las dos reciben el mismo conjunto de tareas

#### Scenario: Una tarea ajena aparece en mi lista
- **WHEN** otra persona crea una tarea y yo pido la lista
- **THEN** esa tarea está en la respuesta, aunque su responsable sea esa otra persona

#### Scenario: Crear o actualizar no admite ninguna marca de privacidad
- **WHEN** se envía a `POST` o `PATCH` un campo de visibilidad, como `private` o `visibleTo`
- **THEN** se ignora, y la tarea sigue apareciendo en la lista de todas las personas registradas

#### Scenario: No existe una vista «mis tareas»
- **WHEN** se recorren las rutas de la API de tareas y las pantallas de la aplicación
- **THEN** no hay ninguna consulta ni pantalla que muestre solo las tareas de la persona que mira

#### Scenario: Sin sesión no hay tareas
- **WHEN** se pide `GET /api/v1/tasks` sin token válido, o se abre la pantalla de tareas sin haber iniciado sesión
- **THEN** la API responde 401 sin ninguna tarea y la pantalla redirige a iniciar sesión

#### Scenario: La sesión se pierde con la pantalla abierta
- **WHEN** con `/tasks` abierta, el token deja de valer y cualquier llamada de tareas responde 401
- **THEN** la sesión local se cierra y la persona es llevada a iniciar sesión, en lugar de quedarse en la pantalla con un aviso

#### Scenario: Cualquier rol ve la lista entera
- **WHEN** cualquier persona registrada pide la lista
- **THEN** recibe todas las tareas, sin contenido reservado a ningún rol

#### Scenario: Mirar no modifica nada
- **WHEN** se pide la lista, o se abre la pantalla y se recorre
- **THEN** ninguna tarea cambia de estado, de responsable ni de ningún otro dato

### Requirement: Superficie de la API de tareas
La API de tareas SHALL tener exactamente tres operaciones, todas bajo `/api/v1/tasks` y con sesión obligatoria: listar todas, crear una y actualizar una.

#### Scenario: Solo existen listar, crear y actualizar
- **WHEN** se consultan las rutas registradas de tareas
- **THEN** están `GET /api/v1/tasks`, `POST /api/v1/tasks` y `PATCH /api/v1/tasks/:id`, y no hay lectura individual, borrado ni rutas de equipo

#### Scenario: Borrar o leer una tarea suelta no es posible
- **WHEN** se envía `DELETE /api/v1/tasks/:id` o `GET /api/v1/tasks/:id`
- **THEN** la API responde que la ruta no existe y no cambia ninguna tarea

#### Scenario: Crear o actualizar exige sesión
- **WHEN** se envía `POST /api/v1/tasks` o `PATCH /api/v1/tasks/:id` sin token válido
- **THEN** la respuesta es 401 y no se crea ni modifica ninguna tarea

### Requirement: Contenido de cada tarea en la lista
Cada tarea de la respuesta SHALL incluir su título, su estado y el nombre de su responsable, y SHALL NOT incluir fecha de vencimiento ni datos de cuenta del responsable.

#### Scenario: Cada tarea trae título, responsable y estado
- **WHEN** hay tareas y se pide la lista
- **THEN** cada elemento de `data` contiene `title`, `status` y `assignee.fullName`

#### Scenario: Del responsable solo se expone el nombre
- **WHEN** se pide la lista
- **THEN** `assignee` contiene únicamente `fullName`, sin email, contraseña, iniciales ni fechas de la cuenta

#### Scenario: La tarea no tiene fechas
- **WHEN** se pide la lista o se crea o actualiza una tarea
- **THEN** la tarea devuelta no incluye fecha de vencimiento ni ninguna otra fecha, y la API no acepta ninguna

### Requirement: Crear una tarea con solo el título
El sistema SHALL crear una tarea a partir únicamente de su título, dejándola en `pending` y con quien la crea como responsable.

#### Scenario: Un título basta
- **WHEN** se envía `POST /api/v1/tasks` con solo `title` válido
- **THEN** la respuesta es satisfactoria con la tarea creada y esta aparece en la siguiente petición de la lista

#### Scenario: Nace pendiente y a mi nombre
- **WHEN** se crea una tarea con solo el título
- **THEN** su `status` es `pending` y su responsable es la persona que la creó, sin que haya elegido ninguno de los dos

#### Scenario: El cuerpo de creación no puede fijar responsable ni estado
- **WHEN** se envía `POST /api/v1/tasks` con `title` y además `status` o `assigneeId`
- **THEN** la tarea se crea igualmente en `pending` y con quien la crea como responsable, ignorando esos campos

#### Scenario: El formulario pide solo el título
- **WHEN** se recorre el formulario de creación de la pantalla
- **THEN** el único campo es el título, sin ningún control ni sugerencia de responsable, estado o fecha

#### Scenario: La tarea creada se ve sin recargar
- **WHEN** se crea una tarea desde la pantalla y la API responde bien
- **THEN** la nueva fila aparece en la lista sin recargar la página ni navegar, y el campo de título queda vacío

### Requirement: El título es obligatorio y acotado
El sistema SHALL rechazar con 422 y un error sobre el campo `title` toda creación cuyo título esté ausente, vacío, en blanco o supere 255 caracteres, sin crear la tarea y sin recortar nunca el título guardado.

#### Scenario: Sin título
- **WHEN** se envía `POST /api/v1/tasks` sin `title` o con `title` vacío
- **THEN** la respuesta es 422 con un error sobre `title` y no se crea ninguna tarea

#### Scenario: Título solo con espacios
- **WHEN** se envía un `title` formado únicamente por espacios
- **THEN** se rechaza igual que uno vacío y no aparece ninguna fila sin texto

#### Scenario: Título demasiado largo
- **WHEN** se envía un `title` de más de 255 caracteres
- **THEN** la respuesta es 422 con un error sobre `title` y no se guarda ninguna versión recortada

#### Scenario: Los espacios laterales no se guardan
- **WHEN** se envía un `title` válido con espacios al principio o al final
- **THEN** la tarea se crea con el título sin esos espacios

#### Scenario: El error se explica junto al campo
- **WHEN** la pantalla recibe uno de estos rechazos
- **THEN** muestra el motivo en castellano bajo el campo de título, no añade ninguna fila y conserva lo tecleado

### Requirement: Estados cerrados
El sistema SHALL admitir exactamente tres estados, `pending`, `in_progress` y `done`, mostrados como «Pendiente», «En curso» y «Hecho», sin forma de añadir, renombrar ni eliminar estados.

#### Scenario: Valor fuera del conjunto
- **WHEN** se envía `PATCH /api/v1/tasks/:id` con un `status` distinto de `pending`, `in_progress` o `done`, incluidos los nombres en castellano
- **THEN** la respuesta es 422 con un error sobre `status` y la tarea no cambia

#### Scenario: Estado vacío o nulo
- **WHEN** se envía `status` como cadena vacía o `null`
- **THEN** la respuesta es 422 con un error sobre `status` y la tarea no cambia

#### Scenario: Solo tres destinos en pantalla
- **WHEN** se despliegan las opciones de estado de una fila
- **THEN** solo se ofrecen «Pendiente», «En curso» y «Hecho»

#### Scenario: No hay gestión de estados
- **WHEN** se busca en la API y en la aplicación cómo añadir, renombrar o eliminar un estado
- **THEN** no existe ninguna forma

#### Scenario: Cada tarea tiene exactamente un estado
- **WHEN** se pide la lista en cualquier momento
- **THEN** el `status` de cada tarea es uno de los tres valores

### Requirement: Cambiar el estado desde la lista
El sistema SHALL permitir a cualquier persona registrada cambiar el estado de cualquier tarea, propia o ajena, directamente desde su fila de la lista, sin abrir la tarea, confirmar ni rellenar nada más, y sin restringir las transiciones entre estados.

#### Scenario: Cambio desde la fila
- **WHEN** se elige otro estado en el selector de una fila
- **THEN** el nuevo estado se refleja de inmediato en la lista y se envía `PATCH /api/v1/tasks/:id` con ese `status`, sin diálogo de confirmación ni apertura de la tarea

#### Scenario: Tarea de otra persona
- **WHEN** se cambia el estado de una tarea cuyo responsable es otra persona
- **THEN** el cambio se aplica igual que en una tarea propia, sin permiso especial ni advertencia

#### Scenario: Cualquier transición vale
- **WHEN** se cambia el estado de una tarea de cualquiera de los tres estados a cualquiera de los otros, incluido salir de `done`
- **THEN** la API lo acepta

#### Scenario: Respuesta de la actualización
- **WHEN** la actualización es válida
- **THEN** la respuesta contiene la tarea con su nuevo estado y el resto de sus datos intactos

#### Scenario: El servidor rechaza el cambio
- **WHEN** la API responde con error a un cambio de estado hecho desde la pantalla
- **THEN** la fila vuelve a su estado anterior y se muestra un aviso en castellano

#### Scenario: Tarea inexistente
- **WHEN** se envía `PATCH /api/v1/tasks/:id` con un id que no existe
- **THEN** la respuesta es 404 y no se crea ninguna tarea

#### Scenario: Tarea inexistente desde la pantalla
- **WHEN** la pantalla recibe un 404 al cambiar el estado de una fila
- **THEN** retira esa fila de la lista y avisa en castellano de que la tarea ya no existe

### Requirement: Cambiar el responsable por API
El sistema SHALL permitir a cualquier persona registrada cambiar el responsable de cualquier tarea mediante `assigneeId` en la actualización, y SHALL NOT ofrecerlo en la pantalla de este change.

#### Scenario: Reasignar una tarea
- **WHEN** se envía `PATCH /api/v1/tasks/:id` con el `assigneeId` de una persona registrada
- **THEN** la tarea pasa a ese responsable y la respuesta lo refleja

#### Scenario: Responsable inexistente
- **WHEN** se envía un `assigneeId` que no corresponde a ninguna persona registrada
- **THEN** la respuesta es 422 con un error sobre `assigneeId` y la tarea no cambia

#### Scenario: Actualización vacía
- **WHEN** se envía `PATCH /api/v1/tasks/:id` sin `status` ni `assigneeId`
- **THEN** la respuesta es 422 y la tarea no cambia

#### Scenario: Actualización parcial
- **WHEN** se envía solo `status` o solo `assigneeId`
- **THEN** cambia únicamente ese dato y el otro se mantiene

### Requirement: Fila de la lista en pantalla
La pantalla de tareas SHALL mostrar en cada fila el título, el responsable por su nombre y el estado, sin necesidad de abrir nada, y SHALL NOT mostrar fechas, marcas de vencida ni señales de presencia.

#### Scenario: Título, responsable y estado a la vista
- **WHEN** hay tareas y se abre la pantalla
- **THEN** cada fila muestra su título, el nombre de su responsable y su estado

#### Scenario: Responsable con nombre
- **WHEN** el responsable de una tarea tiene nombre
- **THEN** la fila muestra ese nombre, no su email ni su identificador

#### Scenario: Responsable sin nombre
- **WHEN** el responsable de una tarea no tiene nombre puesto, o este está en blanco
- **THEN** la fila muestra «Sin nombre», nunca su email ni su identificador

#### Scenario: Sin fechas ni marcas de vencida
- **WHEN** se abre la pantalla de tareas
- **THEN** no aparece ninguna fecha ni marca de vencida en la lista

#### Scenario: Sin presencia
- **WHEN** otras personas usan la aplicación a la vez
- **THEN** la pantalla no muestra quién está en línea ni actividad por persona

#### Scenario: Carga y error al pedir la lista
- **WHEN** la pantalla pide la lista
- **THEN** muestra un estado de carga mientras espera y, si la petición falla, un aviso en castellano en lugar de una lista vacía

### Requirement: Espacio sin tareas
Cuando no exista ninguna tarea, la pantalla SHALL explicar qué es la lista compartida y ofrecer crear la primera, en lugar de mostrar una lista vacía sin más.

#### Scenario: Primera visita sin tareas
- **WHEN** se abre la pantalla de tareas y la API devuelve una lista vacía
- **THEN** se muestra un texto que explica que es la lista compartida del equipo y el formulario para crear la primera tarea

#### Scenario: Deja de estar vacío
- **WHEN** se crea la primera tarea desde ese estado
- **THEN** la explicación desaparece y la tarea se muestra como fila de la lista
