# Spec viva: cuentas y acceso

## Purpose

Describe lo que FlowSync hace hoy en registro, inicio de sesión, sesión y perfil, tanto en la API como en pantalla. Es la descripción del comportamiento actual, no una propuesta de cambio.

## Requirements

### Requirement: Registro de cuenta por API

El sistema SHALL permitir crear una cuenta con una petición POST a `/api/v1/auth/signup` que incluya `fullName` (texto o nulo), `email`, `password` y `passwordConfirmation`, y SHALL responder con el usuario creado y un token de acceso.

#### Scenario: Registro correcto

- **WHEN** se envía un POST a `/api/v1/auth/signup` con un email que no existe, una contraseña de entre 8 y 32 caracteres y una `passwordConfirmation` idéntica
- **THEN** la respuesta es satisfactoria y su cuerpo es `{ "data": { "user": {...}, "token": "..." } }`, donde `user` contiene `id`, `fullName`, `email`, `createdAt`, `updatedAt` e `initials`, y nunca la contraseña

#### Scenario: Registro sin nombre

- **WHEN** se envía el registro con `fullName` a `null` y el resto de datos válidos
- **THEN** la cuenta se crea con `fullName` nulo y las `initials` se calculan con la inicial de la parte anterior a la arroba del email y la inicial del dominio, en mayúsculas (por ejemplo, `ada@acme.com` da `AA`)

### Requirement: Validación del registro

El sistema SHALL rechazar con estado 422 y una lista `errors` (cada elemento con `message`, `rule` y `field`) los registros con datos inválidos, sin crear ninguna cuenta.

#### Scenario: Email ya registrado

- **WHEN** se envía el registro con un email que ya pertenece a otra cuenta
- **THEN** la respuesta es 422 con un error sobre el campo `email` de regla `database.unique`

#### Scenario: Email con distinta capitalización

- **WHEN** se envía el registro con un email que solo difiere en mayúsculas o minúsculas de otro ya registrado
- **THEN** se crea una cuenta distinta, porque el email se trata como sensible a mayúsculas, y el login también distingue mayúsculas

#### Scenario: Campo de nombre ausente

- **WHEN** se envía el registro sin la clave `fullName`
- **THEN** la respuesta es 422 con un error de regla `required` sobre `fullName`; un `fullName` vacío se trata como nulo

#### Scenario: Contraseñas que no coinciden

- **WHEN** se envía el registro con una `passwordConfirmation` distinta de `password`
- **THEN** la respuesta es 422 con un error de regla `sameAs` sobre `passwordConfirmation`

#### Scenario: Contraseña fuera de longitud

- **WHEN** se envía el registro con una contraseña de menos de 8 o más de 32 caracteres
- **THEN** la respuesta es 422 con un error sobre `password` de regla `minLength` o `maxLength`

#### Scenario: Email mal formado, ausente o demasiado largo

- **WHEN** se envía el registro con un email que no tiene formato válido, que falta o que supera los 254 caracteres
- **THEN** la respuesta es 422 con un error sobre `email` de regla `email`, `required` o `maxLength` respectivamente

### Requirement: Inicio de sesión por API

El sistema SHALL autenticar con una petición POST a `/api/v1/auth/login` que incluya `email` y `password`, y SHALL responder con el usuario y un token de acceso nuevo.

#### Scenario: Credenciales correctas

- **WHEN** se envía un POST a `/api/v1/auth/login` con el email y la contraseña de una cuenta existente
- **THEN** la respuesta es satisfactoria con `{ "data": { "user": {...}, "token": "..." } }` y el token sirve para las rutas protegidas

#### Scenario: Credenciales incorrectas

- **WHEN** se envía el login con un email que no existe o con una contraseña equivocada
- **THEN** la respuesta es 400 y no se entrega ningún token

#### Scenario: Datos de login incompletos

- **WHEN** se envía el login sin `email`, con un email mal formado o sin `password`
- **THEN** la respuesta es 422 con la lista `errors` indicando el campo afectado

#### Scenario: Varias sesiones a la vez

- **WHEN** una misma cuenta inicia sesión dos veces
- **THEN** se emiten dos tokens distintos y ambos son válidos de forma independiente

### Requirement: Protección de las rutas de cuenta

El sistema SHALL exigir un token de acceso válido, enviado como `Authorization: Bearer <token>`, para consultar el perfil y cerrar sesión.

#### Scenario: Petición sin token

- **WHEN** se envía un GET a `/api/v1/account/profile` o un POST a `/api/v1/account/logout` sin cabecera de autorización
- **THEN** la respuesta es 401 en formato JSON

#### Scenario: Token inválido o revocado

- **WHEN** se envía una de esas peticiones con un token desconocido, mal formado o ya revocado
- **THEN** la respuesta es 401 en formato JSON

### Requirement: Consulta del perfil por API

El sistema SHALL devolver los datos del usuario autenticado con un GET a `/api/v1/account/profile`.

#### Scenario: Perfil con token válido

- **WHEN** se envía un GET a `/api/v1/account/profile` con un token válido
- **THEN** la respuesta es satisfactoria con `{ "data": { "id", "fullName", "email", "createdAt", "updatedAt", "initials" } }` del dueño del token

### Requirement: Cierre de sesión por API

El sistema SHALL revocar el token utilizado cuando se envía un POST a `/api/v1/account/logout`, sin afectar a otros tokens de la misma cuenta.

#### Scenario: Cierre correcto

- **WHEN** se envía un POST a `/api/v1/account/logout` con un token válido
- **THEN** la respuesta es satisfactoria con el mensaje `Logged out successfully` y ese token deja de ser aceptado (las peticiones siguientes con él reciben 401)

#### Scenario: Otras sesiones intactas

- **WHEN** una cuenta con dos tokens cierra sesión con uno de ellos
- **THEN** el otro token sigue siendo válido

### Requirement: Respuestas siempre en JSON

El sistema SHALL responder en JSON a las peticiones de cuentas y acceso, incluidos los errores, aunque la petición no declare que acepta JSON.

#### Scenario: Error sin cabecera Accept

- **WHEN** se envía una petición sin cabecera `Accept` que provoca un error de validación o de autenticación
- **THEN** el cuerpo de la respuesta es JSON y no una página HTML

### Requirement: Pantalla de registro

El sistema SHALL ofrecer en la dirección `/register` una pantalla titulada «Crea tu cuenta» con los campos «Nombre completo» (opcional), «Email», «Contraseña» (con la pista «Entre 8 y 32 caracteres.») y «Repite la contraseña», un botón «Crear cuenta» y un enlace «Inicia sesión» hacia el login.

#### Scenario: Registro correcto desde la pantalla

- **WHEN** una persona sin sesión rellena email y contraseñas válidas e idénticas y pulsa «Crear cuenta»
- **THEN** el botón muestra «Creando cuenta…» y queda deshabilitado mientras dura el envío, y al terminar la persona queda con la sesión iniciada y es llevada a su perfil

#### Scenario: Nombre en blanco

- **WHEN** la persona deja el nombre vacío o solo con espacios y se registra
- **THEN** la cuenta se crea sin nombre

#### Scenario: Contraseñas distintas

- **WHEN** la persona escribe contraseñas diferentes y pulsa «Crear cuenta»
- **THEN** aparece bajo «Repite la contraseña» el mensaje «Las contraseñas no coinciden.» y no se envía nada al servidor

### Requirement: Errores del registro en pantalla

El sistema SHALL mostrar en castellano los errores que devuelve el servidor, bajo el campo afectado cuando el campo está en pantalla y en un aviso rojo superior en caso contrario.

#### Scenario: Email ya registrado

- **WHEN** la persona intenta registrarse con un email que ya existe
- **THEN** aparece bajo «Email» el mensaje «Ese email ya está registrado. Inicia sesión en su lugar.»

#### Scenario: Otros errores de validación

- **WHEN** el servidor rechaza el registro por un email inválido, un campo vacío o una contraseña de longitud incorrecta
- **THEN** bajo el campo correspondiente aparece un mensaje como «Introduce una dirección de email válida.», «Falta rellenar el email.» o «la contraseña debe tener al menos 8 caracteres.»

#### Scenario: Servidor inalcanzable o con fallo

- **WHEN** el servidor no responde o devuelve un error inesperado durante el registro
- **THEN** el aviso superior dice «No se pudo conectar con el servidor. Comprueba que el backend está arrancado.» o «Algo ha ido mal en el servidor. Inténtalo de nuevo en un momento.» y el botón vuelve a estar activo

### Requirement: Pantalla de inicio de sesión

El sistema SHALL ofrecer en la dirección `/login` una pantalla titulada «Inicia sesión» con los campos «Email» y «Contraseña», un botón «Entrar» y un enlace «Crea una» hacia el registro.

#### Scenario: Login correcto

- **WHEN** una persona sin sesión introduce credenciales correctas y pulsa «Entrar»
- **THEN** el botón muestra «Entrando…» y queda deshabilitado durante el envío, y después la persona queda con la sesión iniciada y es llevada a su perfil

#### Scenario: Credenciales incorrectas

- **WHEN** la persona introduce un email o contraseña que no corresponden a ninguna cuenta
- **THEN** aparece en el aviso superior «El email o la contraseña no son correctos.» y la persona permanece en el login

#### Scenario: Campos vacíos o email mal formado

- **WHEN** la persona envía el formulario con campos vacíos o un email inválido
- **THEN** el mensaje de error aparece bajo el campo afectado

### Requirement: Restricción de login y registro a personas sin sesión

El sistema SHALL llevar al perfil a quien ya tiene sesión iniciada y entra en `/login` o `/register`.

#### Scenario: Persona con sesión abre el login

- **WHEN** una persona con sesión activa navega a `/login` o `/register`
- **THEN** es redirigida a su perfil sin ver el formulario

### Requirement: Pantalla de perfil

El sistema SHALL mostrar en `/profile` una tarjeta con las iniciales del usuario en un círculo, su nombre completo (o «Sin nombre» si no tiene), su email, la fila «Miembro desde» con la fecha de alta en formato largo en castellano y un botón «Cerrar sesión».

#### Scenario: Perfil de usuario con nombre

- **WHEN** una persona con sesión y nombre «Ada Lovelace» abre su perfil
- **THEN** ve las iniciales «AL», el nombre «Ada Lovelace», su email y la fecha de alta, por ejemplo «18 de diciembre de 2026»

#### Scenario: Iniciales según el nombre

- **WHEN** abre su perfil una persona cuyo nombre tiene una sola palabra («Ada») o más de dos («Ada King Lovelace»)
- **THEN** las iniciales son las dos primeras letras del nombre («AD») si es una sola palabra, y las de las dos primeras palabras («AK») si son varias

#### Scenario: Perfil de usuario sin nombre

- **WHEN** abre su perfil una persona que se registró sin nombre
- **THEN** ve «Sin nombre» como título, su email debajo y las iniciales derivadas del email (inicial de la parte anterior a la arroba e inicial del dominio)

### Requirement: Cierre de sesión en pantalla

El sistema SHALL cerrar la sesión al pulsar «Cerrar sesión» y llevar a la persona al login.

#### Scenario: Cierre normal

- **WHEN** la persona pulsa «Cerrar sesión» en su perfil
- **THEN** la sesión se cierra de inmediato en el navegador, la persona llega al login y, al intentar abrir el perfil de nuevo, vuelve a ser enviada al login

#### Scenario: El servidor no responde al cerrar

- **WHEN** la persona pulsa «Cerrar sesión» y el servidor falla o no responde
- **THEN** la sesión se cierra igualmente en el navegador y la persona llega al login sin ver ningún error

### Requirement: Rutas protegidas y redirecciones

El sistema SHALL permitir ver el perfil solo con sesión válida y SHALL redirigir cualquier dirección desconocida al perfil.

#### Scenario: Perfil sin sesión

- **WHEN** una persona sin sesión navega a `/profile`
- **THEN** es redirigida a `/login`

#### Scenario: Dirección desconocida

- **WHEN** una persona navega a una dirección que no existe
- **THEN** es redirigida a `/profile`, y de ahí a `/login` si no tiene sesión

### Requirement: Persistencia y restauración de la sesión

El sistema SHALL conservar la sesión al recargar la página y SHALL comprobar con el servidor que sigue siendo válida antes de darla por buena.

#### Scenario: Recarga con sesión válida

- **WHEN** una persona con sesión iniciada recarga la página
- **THEN** ve un indicador de carga (accesible como «Cargando…») sin ser expulsada y después aparece su perfil

#### Scenario: Sesión caducada o revocada

- **WHEN** al recargar, el servidor rechaza el token guardado
- **THEN** la sesión se descarta, la persona llega al login y ve el aviso «Tu sesión ha caducado. Vuelve a iniciar sesión.»

#### Scenario: Servidor caído al recargar

- **WHEN** al recargar, el servidor no responde o devuelve un error distinto de «no autorizado»
- **THEN** la persona llega al login con un aviso explicando el fallo, y al recargar de nuevo con el servidor ya disponible recupera su sesión sin volver a introducir credenciales
