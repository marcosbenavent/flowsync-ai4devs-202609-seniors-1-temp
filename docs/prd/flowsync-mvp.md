# FlowSync MVP — PRD

Documento derivado de `docs/prd/alcance-mvp-mb.md`. Lo que no consta allí y se da por cierto para poder especificar va marcado como **[SUPUESTO]**. Donde hace falta un umbral numérico que el fundador no ha fijado, se indica «umbral por definir» en lugar de inventarlo.

## 1. Problema y contexto

Los equipos remotos pequeños no ven en qué está cada persona sin interrumpir a alguien. Lo resuelven con la daily y con el «¿en qué estás?» constante por chat. El coste es doble:

- La mitad de la daily se va en la ronda de estado.
- A veces dos personas empiezan lo mismo sin saberlo (dos días perdidos en un caso reciente).

La daily no desaparece: la parte de bloqueos sigue y este MVP no la resuelve.

**Situación de partida del producto.** FlowSync solo cubre identidad: crear cuenta, iniciar sesión, ver el perfil y cerrar sesión, con sesión persistente y tres pantallas (registro, login, perfil). No existe nada del dominio: ni tareas, ni responsables, ni estados, ni noción de equipo. Tampoco hay tests.

## 2. Usuarios y sus tareas por resolver

**Usuarios.** Equipos remotos de 3 a 10 personas con roles planos: todos ven y editan lo mismo. Quien cobra el valor son los pares, no un lead; no hay reporte hacia arriba.

**Caso de estudio (no cliente real).** Equipo de 6 personas de un producto SaaS repartido en 3 husos horarios, con un gestor de tareas pesado y una daily de 15 minutos.

**Tareas por resolver (jobs to be done):**

| Id | Cuando… | Quiero… | Para… |
|---|---|---|---|
| T-1 | empiezo o dejo de trabajar en algo | dejar constancia en dos clics | que nadie tenga que preguntarme |
| T-2 | me pregunto en qué está alguien | verlo de un vistazo en la lista | no interrumpir ni esperar a la daily |
| T-3 | voy a coger una tarea nueva | ver quién tiene ya qué | no empezar algo que otra persona está tocando |
| T-4 | llego a mi jornada en otro huso horario | ver qué ha cambiado y cuándo | ponerme al día sin pedir un resumen |
| T-5 | reviso lo pendiente | filtrar por estado y ver lo vencido | centrarme en lo que importa |

## 3. Propuesta de valor

Una lista única de tareas donde el estado lo teclea quien hace el trabajo, en dos clics, y el resto del equipo lo ve sin preguntar. Sustituye al gestor de tareas del equipo; no convive con él.

**Hipótesis que el MVP debe validar:**

- **H1 Daily:** si el estado se ve de un vistazo, el equipo cancela la ronda de «¿en qué estás?» y nadie pide que vuelva.
- **H2 Frescura (riesgo nº 1):** el estado se mantiene al día si actualizarlo cuesta dos clics y la lista es la propia cola de trabajo de cada persona.
- **H3 Duplicidad:** ver quién tiene qué evita empezar algo que otra persona ya está tocando.

## 4. Dentro y fuera

### Dentro

1. Crear una tarea con título, responsable y fecha de vencimiento.
2. Cambiar el estado de una tarea en dos clics desde la lista.
3. Lista única compartida con responsable, estado, momento del último cambio de estado y tareas vencidas destacadas, actualizada sin refrescar.
4. Filtrar la lista por estado.
5. Todo detrás del acceso ya existente (cuentas y sesión).

**[SUPUESTO]** Hay un único espacio compartido que ve todo usuario registrado, sin invitaciones ni gestión de miembros. Cualquiera crea tareas y cambia el estado de cualquier tarea, también las ajenas.

### Fuera (y qué hipótesis no ayuda a validar)

| Exclusión | Motivo |
|---|---|
| Notificaciones push | No ayuda a H1: se busca un estado que espera, no un aviso que interrumpe. |
| Integración con Slack | No ayuda a ninguna: mantiene al equipo en el chat que se quiere dejar. |
| Roles y permisos avanzados | No ayuda a ninguna: con roles planos el permiso no es la incógnita. |
| Analítica y reportes | No ayuda a H1: el valor es de los pares, no de quien mira hacia arriba. |
| Comentarios en tareas | No ayuda a H3: convierte la lista en conversación y compite con el chat. |
| Derivar el estado de Git, CI o calendario | No ayuda a H2: quita el valor de que lo teclee quien trabaja. |
| Varios equipos o espacios | No ayuda a H1: un solo equipo basta. |
| Sprints, estimaciones, épicas, backlog priorizado | No ayuda a H2: es el rollo que deja el estado viejo. |
| Presencia e indicadores de actividad de personas | No ayuda a H3: el estado es de la tarea, no de la persona. |
| Chat o videollamada | No ayuda a H1: duplica lo que ya existe. |
| Resolver bloqueos | No ayuda a H1: la daily sigue para eso. |
| Resumen «desde tu última visita» | No aporta a H1 más que la lista con la fecha del último cambio. Se añade si el equipo lo echa en falta. |
| Editar, reasignar, borrar o archivar tareas | No ayuda a H2: un error se resuelve creando otra tarea y marcándola como hecha. **Es la exclusión más débil**: se reconsidera si en la primera semana las tareas cambian de manos y la lista deja de reflejar quién las tiene (ver sección 9, M5). |
| Tareas sin responsable | Se renuncia a ver «qué está libre»; H3 solo necesita saber quién tiene qué. |
| Mantener el tablero con otro gestor a la vez | No ayuda a H2: convivir exige doble actualización. |

## 5. Épicas

| Id | Épica | Estado de partida | Hipótesis | Requisitos |
|---|---|---|---|---|
| E1 | Cuentas y acceso | Ya implementada; este PRD no la vuelve a especificar y solo fija lo que debe seguir cumpliéndose | — | RF-1 a RF-5 |
| E2 | Gestión de tareas | Nueva | H2, H3 | RF-6 a RF-11 |
| E3 | Actividad del equipo | Nueva | H1, H2, H3 | RF-12 a RF-17 |

## 6. Requisitos funcionales

Cada requisito lleva criterios de aceptación comprobables.

### E1 — Cuentas y acceso (existente)

**RF-1 Registro.** Una persona puede crear una cuenta con nombre (opcional), email y contraseña.
- Si el email ya está registrado, el alta se rechaza con un mensaje que lo indica.
- Si falta el email o la contraseña, o no tienen formato válido, el alta se rechaza indicando el campo.

**RF-2 Inicio de sesión.** Una persona registrada puede iniciar sesión con email y contraseña.
- Con credenciales incorrectas no se inicia sesión y se muestra un mensaje de error.

**RF-3 Sesión persistente.** La sesión se mantiene al cerrar y volver a abrir la aplicación, hasta que la persona cierre sesión.

**RF-4 Perfil.** Una persona con sesión puede ver los datos de su perfil.

**RF-5 Cierre de sesión.** Una persona con sesión puede cerrarla.
- Tras cerrarla, no puede ver ni modificar tareas hasta iniciar sesión de nuevo.

### E2 — Gestión de tareas

**RF-6 Crear tarea.** Una persona con sesión puede crear una tarea indicando título, responsable y fecha de vencimiento.
- Título y responsable son obligatorios. Sin alguno de ellos, la tarea no se crea y se indica qué falta.
- La fecha de vencimiento es opcional **[SUPUESTO]** (el alcance solo declara obligatorios título y responsable).
- La tarea no admite más campos.
- Tras crearla, aparece en la lista para todo el equipo (ver RF-13).

**RF-7 Responsable.** El responsable de una tarea es una persona con cuenta registrada.
- Quien crea la tarea puede asignársela a sí misma o a otra persona registrada **[SUPUESTO]**.
- No existe una tarea sin responsable.

**RF-8 Estados.** Una tarea tiene exactamente uno de tres estados: por hacer, en curso o hecha **[SUPUESTO]** (los tres estados figuran como supuesto en el alcance).
- Una tarea recién creada está en «por hacer» **[SUPUESTO]**.

**RF-9 Cambiar estado en dos clics.** Una persona con sesión puede cambiar el estado de una tarea desde la propia lista, con como máximo dos clics y sin abrir otra pantalla.
- Puede cambiar el estado de cualquier tarea, también de las ajenas.
- Se permite pasar de cualquier estado a cualquier otro, incluido reabrir una tarea hecha **[SUPUESTO]**.

**RF-10 Registro del último cambio.** Cada cambio de estado guarda el momento en que ocurrió.
- Crear la tarea cuenta como su primer cambio de estado **[SUPUESTO]**.

**RF-11 Sin edición posterior.** No hay acciones para editar título, reasignar, borrar ni archivar tareas.
- Un error se corrige creando otra tarea y marcándola como hecha (ver sección 4).

### E3 — Actividad del equipo

**RF-12 Lista única compartida.** Toda persona con sesión ve la misma lista con todas las tareas del equipo, mostrando para cada una: título, responsable, estado y fecha de vencimiento.
- Todas las personas con sesión ven las mismas tareas (un único espacio **[SUPUESTO]**).

**RF-13 Actualización sin refrescar.** Cuando alguien crea una tarea o cambia un estado, el resto de personas con la lista abierta lo ven reflejado sin recargar la página.
- El retraso máximo aceptable: umbral por definir antes del piloto.

**RF-14 Antigüedad del estado.** Cada tarea de la lista indica cuándo cambió su estado por última vez.
- Una tarea cuyo estado acaba de cambiar muestra el cambio reciente; una que lleva tiempo sin cambiar lo muestra igualmente, de modo que la antigüedad se pueda comparar de un vistazo.

**RF-15 Tareas vencidas.** La lista destaca visualmente las tareas vencidas.
- Una tarea está vencida si su fecha de vencimiento ya pasó y su estado no es «hecha» **[SUPUESTO]**.
- Una tarea hecha no se destaca como vencida aunque su fecha haya pasado.
- La fecha de vencimiento se interpreta como día de calendario **[SUPUESTO]**; el comportamiento entre husos horarios queda por definir.

**RF-16 Filtrar por estado.** Una persona puede filtrar la lista por estado.
- Al filtrar por un estado, solo se muestran tareas en ese estado.
- Puede quitar el filtro y volver a ver todas.
- El filtro es local a cada persona y no cambia lo que ven las demás **[SUPUESTO]**.

**RF-17 Acceso protegido.** Las tareas solo se pueden ver, crear o modificar con sesión iniciada.
- Una persona sin sesión que intenta acceder a la lista es dirigida al inicio de sesión.

## 7. Requisitos no funcionales

**RNF-1 Rapidez de uso.** Actualizar el estado de una tarea requiere como máximo dos clics desde la lista (verificable por inspección).

**RNF-2 Frescura percibida.** El retraso entre un cambio y su visibilidad para el resto del equipo permite no tener que pedir refrescar. Umbral por definir antes del piloto.

**RNF-3 Persistencia.** Las tareas y sus estados no se pierden al cerrar sesión, recargar la página o reiniciar la aplicación.

**RNF-4 Consistencia.** Si dos personas cambian el estado de la misma tarea a la vez, el resultado final es el mismo para todas y coincide con el último cambio registrado.

**RNF-5 Idioma.** Toda la interfaz y los mensajes de error están en castellano.

**RNF-6 Privacidad del espacio.** Solo las personas con cuenta registrada pueden ver las tareas. Mientras el espacio sea único, toda persona que se registre las ve **[SUPUESTO]**: el piloto se limita a un equipo conocido.

**RNF-7 Sin vigilancia.** El producto no muestra presencia, actividad ni conexión de las personas; solo el estado de las tareas.

**RNF-8 Sustitución de la identidad.** La identidad existente no se modifica ni se vuelve a especificar; el MVP la reutiliza tal cual.

## 8. Restricciones

- **Backend:** AdonisJS 7.
- **Frontend:** React 19.
- **Autenticación:** ya hecha. Se reutiliza sin cambios (RNF-8).
- **Sin gestión de equipos:** un único espacio compartido, sin invitaciones ni miembros **[SUPUESTO]**.
- **Sin integraciones externas:** el estado lo teclea quien trabaja (sección 4).
- **Sin tests previos:** el MVP parte sin pruebas automáticas; los criterios de aceptación de la sección 6 son la referencia para escribirlas.

## 9. Métricas de éxito

Cada métrica sirve a una hipótesis. Los umbrales los fija el fundador antes de arrancar el piloto; aquí solo se define qué se mide y cómo.

| Id | Hipótesis | Qué se mide | Cómo se comprueba | Umbral |
|---|---|---|---|---|
| M1 | H1 | El equipo cancela la ronda de «¿en qué estás?» en la daily y nadie pide que vuelva durante el piloto | Observación de la daily y pregunta explícita al equipo al cierre | Duración del piloto por definir |
| M2 | H1 | Reducción del tiempo de la daily dedicado a la ronda de estado | Tiempo medido antes y durante el piloto | Por definir |
| M3 | H2 | Proporción de tareas «en curso» cuyo estado se ha actualizado dentro de un plazo | A partir del momento del último cambio (RF-10) | Plazo y proporción por definir |
| M4 | H3 | Casos de dos personas que empiezan lo mismo sin saberlo | Registro de incidencias reportadas por el equipo durante el piloto | Por definir frente al caso de partida (dos días perdidos) |
| M5 | Exclusión de edición | Tareas que cambian de manos mediante «crear otra y marcar la vieja como hecha» | Observación de duplicados al final de la primera semana | Si se superan, reconsiderar editar/reasignar |
| M6 | Uso | Personas del equipo que usan la lista a diario | Cuentas con al menos un cambio de estado por día | Por definir |
