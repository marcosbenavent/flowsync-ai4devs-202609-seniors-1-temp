## Why

FlowSync todavía no tiene tareas: hay cuentas y sesión, pero nada que enseñar tras entrar. Este change da de alta la capability que responde a la pregunta del producto, «¿en qué anda cada uno?»: una única lista compartida donde cualquiera crea una tarea con solo el título y cambia su estado sin salir de la lista. Cubre las historias E3-1, E2-1, E2-2, E2-3 y E2-4 del backlog (RF-5 a RF-9, RF-16 y RF-17 del PRD).

## What Changes

- **Backend (AdonisJS)**: nueva tabla `tasks`, modelo, transformer, validadores y un controlador con exactamente tres operaciones bajo `/api/v1/tasks`: listar, crear y actualizar. Todas exigen sesión.
- **Frontend (React)**: nueva página `/tasks`, protegida como `/profile`, con la lista compartida, el formulario de creación de un solo campo y un selector de estado por fila. Pasa a ser el destino por defecto tras entrar.
- Estados como conjunto cerrado: `pending`, `in_progress`, `done` en la API; «Pendiente», «En curso» y «Hecho» en pantalla. Cualquier otro valor se rechaza con 422.
- Una tarea nace en `pending` y con quien la crea como responsable; el formulario no ofrece responsable, estado ni fecha.
- La lista muestra título, responsable (por su nombre, o «Sin nombre») y estado. Sin fechas ni marcas de vencida, sin presencia, sin vista «mis tareas».
- El título se rechaza con 422 si está vacío, en blanco o supera 255 caracteres (nunca se recorta).
- Fuera de este change, por decisión expresa: fecha de vencimiento (ni columna ni campo), lectura individual, borrado, endpoints de equipo, refresco automático (E3-2), tests.

## Capabilities

### New Capabilities
- `tasks`: la lista compartida de tareas del equipo: listado, creación con solo el título, responsable y estado por defecto, estados cerrados, cambio de estado y de responsable por cualquier miembro, y la pantalla que lo expone.

### Modified Capabilities
<!-- Ninguna: `auth` no cambia sus requisitos; solo se reutiliza su sesión. -->

## Puntos abiertos

- **Orden de la lista (PA-3).** No hay regla decidida: la API no ordena explícitamente y la interfaz pinta las tareas en el orden recibido. Tampoco hay agrupación por persona, así que CA-5 de E3-1 («enumerar el trabajo de cada miembro») queda sin garantía hasta decidirlo. El orden que se vea es accidental y no debe darse por contrato.
- **Longitud del título (PA-9).** El límite de 255 caracteres es un valor provisional de este change, no una decisión de producto.
- **Criterios [PROPUESTO] incluidos, pendientes de validación:** sin presencia en la lista (E3-1 CA-12), tarea recién creada visible sin recargar (E2-1 CA-3) y aviso ante título largo (E2-2 CA-3).
- **Sin decidir, sin cubrir:** transiciones legales y vuelta atrás desde «Hecho» (PA-7), tareas «En curso» por persona (PA-4) y qué ve quien tiene abierta una tarea que cambia bajo sus pies (PA-8). Hoy cualquier estado puede pasar a cualquier otro sin confirmación.
- **Reasignación solo por API.** Cualquiera puede cambiar el responsable de cualquier tarea, pero sin endpoints de equipo la interfaz no puede ofrecer a quién; en este change la pantalla solo cambia el estado.

## Impact

- `backend/`: migración `tasks`, `app/models/task.ts`, `app/transformers/task_transformer.ts`, `app/validators/task.ts`, `app/controllers/tasks_controller.ts`, rutas en `start/routes.ts`, y regeneración de `database/schema.ts` y de `.adonisjs/` (registro Tuyau y mapa de controladores).
- `frontend/`: `lib/types.ts`, `lib/api.ts` (nuevas llamadas y traducción de errores de `title`, `status`), `pages/tasks-page.tsx`, ruta en `routes/app-routes.tsx`.
- Sin dependencias nuevas, sin tests, sin componentes nuevos en `components/ui/`.
