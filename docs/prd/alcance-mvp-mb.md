# FlowSync — alcance del MVP

## El terreno que ya existe

- Hoy FlowSync solo cubre la identidad: crear cuenta (nombre opcional, email único y contraseña), iniciar sesión, ver el perfil y cerrar sesión.
- La sesión se mantiene entre visitas y hay tres pantallas: registro, login y perfil.
- No existe nada del dominio del producto: ni tareas, ni responsables, ni estados, ni noción de equipo.
- Tampoco hay tests. El MVP reutiliza la identidad tal cual y no la vuelve a especificar.

## Problema

Los equipos remotos pequeños no ven en qué está cada uno sin interrumpir a alguien. Lo resuelven con la daily y con el "¿en qué estás?" constante por chat. El coste real es doble: la mitad de la daily se va en esa ronda, y a veces dos personas empiezan lo mismo sin saberlo (dos días perdidos en un caso reciente).

La daily no desaparece entera: la parte de bloqueos sigue y este MVP no la resuelve.

## Usuarios

- Equipos remotos de 3 a 10 personas, con roles planos: todos ven y editan lo mismo.
- Quien cobra el valor son los pares, no un lead. No hay reporte hacia arriba.
- Caso de estudio (no cliente real): equipo de 6 personas de producto SaaS en 3 husos horarios, con un gestor de tareas pesado y una daily de 15 minutos.

## Propuesta de valor

Una lista única de tareas donde el estado lo teclea quien hace el trabajo, en dos clics, y el resto del equipo lo ve sin preguntar. Sustituye al gestor de tareas, no convive con él.

Hipótesis que debe validar:

1. **Daily:** si el estado se ve de un vistazo, el equipo cancela la ronda de "¿en qué estás?" y nadie pide que vuelva.
2. **Frescura (riesgo nº 1):** el estado se mantiene al día si actualizarlo cuesta dos clics y la lista es la propia cola de trabajo de cada persona.
3. **Duplicidad:** ver quién tiene qué evita empezar algo que otra persona ya está tocando.

## Alcance (4 funcionalidades)

1. **Crear una tarea** con título, responsable y fecha de vencimiento. Título y responsable son obligatorios: toda tarea nace con responsable. La fecha de vencimiento se mantiene, porque la ficha la da por decidida. Sin más campos.
2. **Cambiar el estado de una tarea en dos clics** desde la propia lista. SUPUESTO: tres estados (por hacer, en curso, hecha).
3. **Lista única compartida** que muestra a todo el equipo las tareas con su responsable y estado, refleja los cambios sin refrescar, indica cuándo cambió el estado por última vez y destaca las vencidas.
4. **Filtrar la lista por estado**, para centrarse en lo pendiente.

Todo ello detrás del acceso que ya existe.

SUPUESTOS: un único espacio compartido que ve todo usuario registrado, sin invitaciones ni gestión de miembros; cualquiera crea tareas y cambia el estado de cualquier tarea, también las ajenas.

## NO-alcance

Cada exclusión indica qué hipótesis no ayuda a validar.

- **Notificaciones push:** no ayuda a validar la hipótesis 1. La señal que se busca es un estado que espera, no un aviso que interrumpe.
- **Integración con Slack:** no ayuda a validar ninguna de las tres. Mantiene al equipo en el chat que se quiere dejar de usar.
- **Roles y permisos avanzados:** no ayuda a validar ninguna. Con 3 a 10 personas de roles planos, el permiso no es la incógnita.
- **Analítica y reportes:** no ayuda a validar la hipótesis 1. El valor es de los pares, no de quien mira hacia arriba.
- **Comentarios en tareas:** no ayuda a validar la hipótesis 3. Convierte la lista en conversación y compite con el chat.
- **Derivar el estado de Git, CI o calendario:** no ayuda a validar la hipótesis 2. Es otro producto, con integraciones de terceros, y quita el valor de que lo teclee quien trabaja.
- **Varios equipos o espacios:** no ayuda a validar la hipótesis 1. Un solo equipo basta para saber si la ronda desaparece.
- **Sprints, estimaciones, épicas, backlog priorizado:** no ayuda a validar la hipótesis 2. Son justo el rollo que hace que el estado se quede viejo.
- **Presencia ("quién está conectado") e indicadores de actividad:** no ayuda a validar la hipótesis 3. El estado es de la tarea, no de la persona, y lo demás es vigilancia.
- **Chat o videollamada:** no ayuda a validar la hipótesis 1. Duplica lo que ya existe y no sustituye la ronda de estado.
- **Resolver bloqueos:** no ayuda a validar la hipótesis 1. La daily sigue para eso y el MVP no pretende cubrirlo.
- **Resumen dedicado "desde tu última visita":** no ayuda a validar la hipótesis 1 más de lo que ya lo hace la lista fresca con la fecha del último cambio. Se añade si el equipo lo echa en falta.
- **Editar, reasignar, borrar o archivar tareas:** no ayuda a validar la hipótesis 2. Un error se resuelve creando otra tarea y marcándola como hecha. Si el equipo lo pide, se reconsidera.
- **Tareas sin responsable:** renunciamos a ver "qué está libre". No ayuda a validar la hipótesis de duplicidad, que solo necesita saber quién tiene qué.
- **Mantener el tablero con otro gestor a la vez:** no ayuda a validar la hipótesis 2. Convivir exige doble actualización, que es como muere esta categoría.

 Parte B

1. La IA propuso 4 funcionalidades dentro; después de la revisión realizada, quedarían 4.

2. Tres cosas que dejaré  fuera:
- Notificaciones push: no ayuda a validar la hipótesis de la daily, porque lo que se busca es un estado que se consulta al llegar, no un aviso que interrumpe.

- Comentarios en tareas: no ayuda a validar la hipótesis de duplicidad, porque para no pisarse basta saber quién tiene qué; los comentarios convierten la lista en otro chat.
- Derivar el estado de Git, CI o calendario: no ayuda a validar la hipótesis de frescura, porque lo que hay que comprobar es si la gente actualiza a mano cuando cuesta dos clics.

3. La exclusión de la que menos seguro estoy: editar y reasignar tareas. esta me interesa´.

Entraría si en la primera semana las tareas cambian de manos y la lista deja de reflejar quién las tiene. Se contradicen lo barato (crear y marcar) y lo que valida (que la lista diga la verdad)