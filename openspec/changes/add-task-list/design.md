## Context

Hay auth con tokens opacos (guard `api`), `serialize()` que envuelve en `{ data }`, transformers para toda respuesta, VineJS 4 con `vine.create` y un frontend con `lib/api.ts` como único punto de contacto, páginas bajo `ProtectedRoute` y componentes shadcn (`alert`, `button`, `card`, `input`, `label`) más `FieldError`. `users.full_name` es nullable. El PRD deja abierto el orden de la lista (PA-3) y el límite del título (PA-9).

## Goals / Non-Goals

**Goals:**
- Tres operaciones HTTP y una pantalla que las use, siguiendo los patrones existentes.
- Exponer del responsable solo lo que la lista necesita: su nombre.

**Non-Goals:**
- Fecha de vencimiento (ni columna ni campo), lectura individual, borrado, endpoints de equipo, actualización en vivo, orden o agrupación, tests, dependencias o componentes de UI nuevos.

## Decisions

**1. Tabla `tasks`.** `id`, `title` (string 255, not null), `status` (string, not null, default `pending`), `assignee_id` (FK a `users`, not null), `created_at`, `updated_at`. Sin columna de fecha. `status` se guarda como texto y el cierre del conjunto lo impone el validador, no la BD. Alternativa descartada: enum nativo; SQLite no lo soporta de verdad y una migración por estado nuevo sobra.

**2. API.** `GET /api/v1/tasks`, `POST /api/v1/tasks`, `PATCH /api/v1/tasks/:id`, en un grupo con `middleware.auth()`. Solo `index`, `store` y `update`; no se registra `show` ni `destroy`. El `PATCH` sobre un id inexistente devuelve 404.

**3. Validación.** `store`: `title` = `vine.string().trim().minLength(1).maxLength(255)`; cualquier otra clave del cuerpo se ignora, de modo que enviar `status` o `assigneeId` al crear no tiene efecto. `update`: `status` opcional como `vine.enum(['pending','in_progress','done'])` y `assigneeId` opcional como número que debe existir en `users` (comprobar la regla exacta en los `.d.ts` de Lucid 22); un cuerpo sin ninguno de los dos se rechaza con 422 mediante una comprobación en el controlador. Ojo: `bodyparser` convierte `""` en `null` y `optional()` lo trata como ausente, así que `status: ""` o `null` se rechazan con 422 por actualización vacía; el validador debe tratar `null` como valor inválido (no como ausente) para que el error caiga sobre `status`. El título no se puede editar (ninguna historia lo pide).

**4. Responsable y estado por defecto en el servidor.** `store` fija `assigneeId = auth.user.id` y `status = 'pending'`; el cliente nunca los decide al crear.

**5. Qué se expone del responsable.** `TaskTransformer` devuelve `id`, `title`, `status`, `assigneeId` y `assignee: { fullName }`, con `assignee` cargado por `preload`. No se reutiliza `UserTransformer`: filtraría email, `createdAt` e iniciales a una vista que solo usa el nombre. El transformer normaliza `fullName` a `null` si está en blanco, y la interfaz pinta `assignee.fullName?.trim() || 'Sin nombre'`; nunca el email ni el id.

**6. Sin orden explícito.** `index` hace `Task.query().preload('assignee')` sin `orderBy`. Es deliberado (PA-3): no se inventa criterio y no se promete ninguno. Con SQLite el resultado suele salir por rowid, pero no es contrato.

**7. Frontend.** `tasks-page.tsx` en `/tasks` dentro de `ProtectedRoute`; la redirección tras entrar y el comodín `*` siguen yendo a `/profile` (spec `auth` intacta); `/profile` enlaza a `/tasks` y `/tasks` enlaza de vuelta. Estado local con `useState`, carga en un efecto y llamadas en `lib/api.ts` (`listTasks`, `createTask`, `updateTask`) con el token del `useAuth`. `request` admite `PATCH`. Los errores 422 de `title` y `status` se traducen en `translate` (`FIELD_LABELS` incluye `title`, `status`, `assigneeId`; la regla `enum` tiene su frase) y `toApiError` trata el 404.
- Lista dentro de un `Card`; cada fila: título, nombre del responsable y un `<select>` nativo con Tailwind para el estado (no hay componente `select` y no se trae uno nuevo).
- Formulario: un único `Input` de título y un botón; al crear se añade la fila devuelta a la lista sin recargar.
- Cambio de estado optimista con vuelta atrás y `Alert` si el servidor lo rechaza. Un 404 retira la fila obsoleta y avisa; un 401 en cualquier llamada de tareas cierra la sesión local y lleva a iniciar sesión (hay que exponer esa vía desde el contexto de auth). El título tecleado se conserva si la creación falla.
- Lista vacía: texto que explica qué es la lista compartida y el mismo formulario para crear la primera.
- Etiquetas en un mapa `pending → Pendiente`, `in_progress → En curso`, `done → Hecho`; los identificadores en castellano no existen en el código.

**8. Sin sondeo.** La lista es correcta al pedirla; refrescarla sola es E3-2.

## Risks / Trade-offs

- [Orden accidental de la lista] → Se anota como punto abierto; cuando se decida PA-3 se añade el `orderBy` sin cambiar el contrato.
- [Marcar «Hecho» por error es un solo gesto, sin confirmación ni deshacer] → Es lo que piden las historias; el estado puede volver a cambiarse desde la misma fila. Pendiente de PA-7.
- [Cualquiera reasigna cualquier tarea y la UI no lo ofrece] → La capacidad existe en la API; la interfaz de reasignación espera a un origen de miembros.
- [Dos personas cambian la misma tarea a la vez] → Gana la última escritura; sin aviso. Pendiente de PA-8.
- [La BD de tests es la de desarrollo] → No aplica: este change no añade tests.

## Migration Plan

`node ace migration:run` crea `tasks` y regenera `database/schema.ts`. Revertir: `migration:rollback`. No toca datos existentes.
