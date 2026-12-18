# auth Specification

## Purpose

Cuentas y acceso de FlowSync: registro de personas usuarias, inicio y cierre de sesión, y consulta del perfil propio. Cubre tanto la API HTTP como las pantallas que la consumen.

## Requirements

### Requirement: Registro de cuenta
El sistema SHALL permitir crear una cuenta con nombre completo opcional, email, contraseña y confirmación de contraseña, y SHALL devolver la persona creada junto con un token de acceso, de modo que quede con la sesión iniciada.

#### Scenario: Registro correcto
- **WHEN** se envía `POST /api/v1/auth/signup` con un email válido y no registrado, una contraseña de 8 a 32 caracteres y una confirmación idéntica
- **THEN** la respuesta es satisfactoria y su cuerpo contiene `data.user` (con `id`, `fullName`, `email`, `createdAt`, `updatedAt` e `initials`) y `data.token`

#### Scenario: Registro sin nombre completo
- **WHEN** se envía el registro con `fullName` a `null`
- **THEN** la cuenta se crea y `data.user.fullName` es `null`

#### Scenario: La contraseña nunca se devuelve
- **WHEN** se completa un registro correcto
- **THEN** la respuesta no incluye la contraseña ni nada derivado de ella

### Requirement: Validación del registro
El sistema SHALL rechazar con un 422 y un detalle de errores por campo los registros que incumplan las reglas de nombre, email, contraseña o confirmación, sin crear la cuenta.

#### Scenario: Email ya registrado
- **WHEN** se envía el registro con un email que ya pertenece a otra cuenta
- **THEN** la respuesta es 422 con un error sobre el campo `email` y no se crea ninguna cuenta nueva

#### Scenario: Email con formato inválido o demasiado largo
- **WHEN** se envía el registro con un email que no es una dirección válida o supera los 254 caracteres
- **THEN** la respuesta es 422 con un error sobre el campo `email`

#### Scenario: Contraseña fuera de longitud
- **WHEN** se envía el registro con una contraseña de menos de 8 o de más de 32 caracteres
- **THEN** la respuesta es 422 con un error sobre el campo `password`

#### Scenario: Confirmación distinta
- **WHEN** se envía el registro con una `passwordConfirmation` distinta de `password`
- **THEN** la respuesta es 422 con un error sobre el campo `passwordConfirmation`

#### Scenario: Campos obligatorios ausentes
- **WHEN** se envía el registro sin `email`, sin `password`, sin `passwordConfirmation` o sin la clave `fullName`
- **THEN** la respuesta es 422 con un error de campo requerido por cada campo ausente

### Requirement: Inicio de sesión
El sistema SHALL autenticar con email y contraseña y SHALL devolver la persona y un token de acceso nuevo.

#### Scenario: Credenciales correctas
- **WHEN** se envía `POST /api/v1/auth/login` con el email y la contraseña de una cuenta existente
- **THEN** la respuesta es satisfactoria y contiene `data.user` y `data.token`

#### Scenario: Credenciales incorrectas
- **WHEN** se envía el inicio de sesión con una contraseña errónea o con un email que no existe
- **THEN** la respuesta es 400 y no contiene ningún token, sin que la respuesta distinga cuál de los dos datos falló

#### Scenario: Datos de inicio de sesión mal formados
- **WHEN** se envía el inicio de sesión sin email, con un email de formato inválido o sin contraseña
- **THEN** la respuesta es 422 con un error por cada campo afectado

#### Scenario: Varias sesiones simultáneas
- **WHEN** la misma cuenta inicia sesión dos veces
- **THEN** se emiten dos tokens distintos y ambos permiten acceder a la cuenta

### Requirement: Consulta del perfil propio
El sistema SHALL devolver los datos de la cuenta a quien presente un token de acceso válido.

#### Scenario: Perfil con token válido
- **WHEN** se envía `GET /api/v1/account/profile` con la cabecera `Authorization: Bearer <token>` de un token vigente
- **THEN** la respuesta contiene en `data` los datos de esa cuenta: `id`, `fullName`, `email`, `createdAt`, `updatedAt` e `initials`

#### Scenario: Iniciales a partir del nombre
- **WHEN** la cuenta tiene un nombre completo de al menos dos palabras
- **THEN** `initials` son en mayúsculas la primera letra de la primera palabra y la primera de la segunda

#### Scenario: Iniciales con nombre de una sola palabra
- **WHEN** la cuenta tiene un nombre completo de una sola palabra
- **THEN** `initials` son en mayúsculas las dos primeras letras de esa palabra

#### Scenario: Iniciales sin nombre
- **WHEN** la cuenta no tiene nombre completo
- **THEN** `initials` son en mayúsculas las dos primeras letras del email anterior a la arroba

#### Scenario: Perfil sin token
- **WHEN** se envía `GET /api/v1/account/profile` sin cabecera `Authorization`
- **THEN** la respuesta es 401

#### Scenario: Perfil con token inválido
- **WHEN** se envía la consulta con un token inventado, mal formado o ya revocado
- **THEN** la respuesta es 401

### Requirement: Cierre de sesión
El sistema SHALL revocar el token con el que se hace la petición de cierre de sesión, sin afectar a los demás tokens de la cuenta.

#### Scenario: Cierre de sesión correcto
- **WHEN** se envía `POST /api/v1/account/logout` con un token válido
- **THEN** la respuesta es satisfactoria con un mensaje de confirmación y ese token deja de ser aceptado en peticiones posteriores

#### Scenario: Otras sesiones se mantienen
- **WHEN** una cuenta con dos tokens vigentes cierra la sesión con uno de ellos
- **THEN** el otro token sigue siendo aceptado

#### Scenario: Cierre de sesión sin token
- **WHEN** se envía `POST /api/v1/account/logout` sin token válido
- **THEN** la respuesta es 401

### Requirement: Formato de las respuestas de la API de acceso
El sistema SHALL responder siempre en JSON a las peticiones de acceso, envolviendo en una clave `data` los datos devueltos por el registro, el inicio de sesión y la consulta del perfil.

#### Scenario: Respuesta satisfactoria
- **WHEN** el registro, el inicio de sesión o la consulta del perfil terminan con éxito
- **THEN** el cuerpo es JSON y la información útil cuelga de `data`

#### Scenario: Respuesta del cierre de sesión
- **WHEN** el cierre de sesión termina con éxito
- **THEN** el cuerpo es JSON con un campo `message` y no va envuelto en `data`

#### Scenario: Petición que no pide JSON
- **WHEN** se envía cualquier petición con una cabecera `Accept` distinta de JSON
- **THEN** la respuesta sigue siendo JSON

### Requirement: Pantalla de registro
La aplicación SHALL ofrecer en `/register` un formulario para crear cuenta con los campos nombre completo (opcional), email, contraseña (con la indicación "Entre 8 y 32 caracteres.") y repetición de contraseña, un botón "Crear cuenta" y un enlace a "Inicia sesión".

#### Scenario: Registro correcto desde la pantalla
- **WHEN** la persona rellena el formulario con datos válidos y pulsa "Crear cuenta"
- **THEN** el botón muestra "Creando cuenta…" y deshabilitado mientras se espera, y al terminar la persona queda con la sesión iniciada y llega a su perfil

#### Scenario: Nombre en blanco
- **WHEN** la persona deja el nombre vacío o solo con espacios y se registra
- **THEN** la cuenta se crea sin nombre y su perfil muestra "Sin nombre"

#### Scenario: Contraseñas distintas
- **WHEN** la persona pulsa "Crear cuenta" con la contraseña y su repetición diferentes
- **THEN** aparece bajo la repetición el mensaje "Las contraseñas no coinciden." y no se envía nada al servidor

#### Scenario: Email ya registrado
- **WHEN** la persona se registra con un email que ya existe
- **THEN** aparece bajo el campo email el mensaje "Ese email ya está registrado. Inicia sesión en su lugar."

#### Scenario: Otros errores de validación
- **WHEN** el servidor rechaza el registro por una contraseña de longitud inválida, un email inválido o un campo vacío
- **THEN** el mensaje en castellano correspondiente aparece bajo el campo afectado

#### Scenario: Error sin campo visible
- **WHEN** el registro falla por un motivo que no corresponde a ningún campo del formulario, como un fallo del servidor o la ausencia de conexión
- **THEN** aparece un aviso destacado en la parte superior del formulario con un mensaje en castellano, y el botón vuelve a estar habilitado

#### Scenario: Ir a iniciar sesión
- **WHEN** la persona pulsa "Inicia sesión" en el pie del formulario
- **THEN** pasa a la pantalla de inicio de sesión

### Requirement: Pantalla de inicio de sesión
La aplicación SHALL ofrecer en `/login` un formulario con email y contraseña, un botón "Entrar" y un enlace a "Crea una" cuenta.

#### Scenario: Inicio de sesión correcto
- **WHEN** la persona introduce credenciales correctas y pulsa "Entrar"
- **THEN** el botón muestra "Entrando…" y deshabilitado mientras se espera, y al terminar llega a su perfil

#### Scenario: Credenciales incorrectas
- **WHEN** la persona introduce credenciales que el servidor rechaza
- **THEN** aparece el aviso "El email o la contraseña no son correctos." y el botón vuelve a estar habilitado

#### Scenario: Servidor inaccesible
- **WHEN** la persona intenta entrar y no hay conexión con el servidor
- **THEN** aparece un aviso que indica que no se pudo conectar con el servidor

#### Scenario: Ir a crear cuenta
- **WHEN** la persona pulsa "Crea una" en el pie del formulario
- **THEN** pasa a la pantalla de registro

### Requirement: Explicación de una sesión perdida
La aplicación SHALL explicar en la pantalla de inicio de sesión por qué no se pudo restaurar una sesión previa.

#### Scenario: Token caducado o revocado
- **WHEN** la persona abre la aplicación con una sesión guardada que el servidor ya no reconoce
- **THEN** llega a la pantalla de inicio de sesión con el aviso "Tu sesión ha caducado. Vuelve a iniciar sesión."

#### Scenario: Servidor caído al restaurar
- **WHEN** la persona abre la aplicación con una sesión guardada y el servidor no responde o falla
- **THEN** llega a la pantalla de inicio de sesión con un aviso que explica el fallo, y una recarga posterior con el servidor disponible recupera su sesión sin volver a introducir credenciales

#### Scenario: El intento actual prevalece
- **WHEN** hay un aviso de sesión perdida y la persona intenta entrar y falla con un error general (credenciales incorrectas, sin conexión o fallo del servidor)
- **THEN** se muestra el error del intento actual en lugar del aviso anterior

#### Scenario: Errores por campo en el inicio de sesión
- **WHEN** la persona pulsa "Entrar" con el email o la contraseña vacíos
- **THEN** aparece bajo cada campo afectado su mensaje en castellano (por ejemplo "Falta rellenar el email.") y, si había un aviso de sesión perdida, este sigue visible

### Requirement: Persistencia de la sesión
La aplicación SHALL mantener la sesión iniciada al recargar la página o al cerrar y reabrir el navegador, mientras el servidor siga aceptando la credencial.

#### Scenario: Recarga con sesión vigente
- **WHEN** una persona con sesión iniciada recarga la página
- **THEN** mientras se comprueba la sesión ve un indicador de carga ("Cargando…" para lectores de pantalla) y después recupera su pantalla sin pasar por el inicio de sesión

#### Scenario: Sin sesión guardada
- **WHEN** una persona sin sesión abre la aplicación
- **THEN** no hay indicador de carga y ve directamente la pantalla de inicio de sesión

### Requirement: Protección de rutas
La aplicación SHALL permitir ver el perfil solo con sesión iniciada y SHALL impedir ver el registro y el inicio de sesión a quien ya la tiene.

#### Scenario: Perfil sin sesión
- **WHEN** una persona sin sesión navega a `/profile`
- **THEN** es redirigida a la pantalla de inicio de sesión

#### Scenario: Registro o login con sesión
- **WHEN** una persona con sesión iniciada navega a `/login` o `/register`
- **THEN** es redirigida a su perfil

#### Scenario: Ruta desconocida
- **WHEN** una persona navega a una dirección que no existe
- **THEN** es redirigida al perfil y, si no tiene sesión, de ahí al inicio de sesión

#### Scenario: Sin parpadeos durante la comprobación
- **WHEN** la aplicación aún está validando una sesión guardada
- **THEN** ninguna redirección se produce hasta conocer el resultado

### Requirement: Pantalla de perfil
La aplicación SHALL mostrar en `/profile` los datos de la persona con sesión: sus iniciales, su nombre (o "Sin nombre"), su email y la fecha desde la que es miembro, con formato de fecha larga en castellano.

#### Scenario: Perfil con nombre
- **WHEN** una persona con nombre completo abre su perfil
- **THEN** ve sus iniciales, su nombre, su email y "Miembro desde" con la fecha de alta, por ejemplo "18 de diciembre de 2026"

#### Scenario: Perfil sin nombre
- **WHEN** una persona sin nombre completo abre su perfil
- **THEN** ve "Sin nombre" en lugar del nombre

### Requirement: Cierre de sesión desde la pantalla
La aplicación SHALL ofrecer en el perfil un botón "Cerrar sesión" que termine la sesión de forma inmediata.

#### Scenario: Cierre de sesión
- **WHEN** la persona pulsa "Cerrar sesión"
- **THEN** la sesión deja de estar guardada en el navegador y la persona llega a la pantalla de inicio de sesión de inmediato, sin esperar a la respuesta del servidor

#### Scenario: Cierre con el servidor inaccesible
- **WHEN** la persona pulsa "Cerrar sesión" y el servidor no responde o ya no reconoce la credencial
- **THEN** la sesión se cierra igualmente en el navegador y llega al inicio de sesión sin ver ningún error

#### Scenario: Sin aviso residual
- **WHEN** la persona cierra sesión voluntariamente
- **THEN** la pantalla de inicio de sesión no muestra ningún aviso de sesión perdida
