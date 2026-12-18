## 1. Backend: datos

- [ ] 1.1 Crear la migración `tasks` (`id`, `title` string 255, `status` string con default `pending`, `assignee_id` FK a `users`, timestamps), sin ninguna columna de fecha de vencimiento
- [ ] 1.2 Ejecutar `node ace migration:run` y comprobar que `database/schema.ts` se regenera con `TaskSchema`
- [ ] 1.3 Crear `app/models/task.ts` extendiendo `TaskSchema`, con la relación `assignee` (belongsTo `User`)

## 2. Backend: API

- [ ] 2.1 Crear `app/validators/task.ts`: creación con `title` recortado, mínimo 1 y máximo 255; actualización con `status` opcional como enum cerrado (`pending`, `in_progress`, `done`), `assigneeId` opcional que exista en `users`, y rechazo de un cuerpo sin ninguno de los dos
- [ ] 2.2 Crear `app/transformers/task_transformer.ts` que devuelva `id`, `title`, `status`, `assigneeId` y `assignee: { fullName }` (en blanco → `null`), sin fechas y sin reutilizar `UserTransformer`
- [ ] 2.3 Crear `app/controllers/tasks_controller.ts` con `index` (todas las tareas con `assignee` precargado, sin `orderBy`), `store` (fija `status = pending` y responsable = persona autenticada, ignorando cualquier otro campo) y `update` (404 si no existe)
- [ ] 2.4 Registrar en `start/routes.ts` solo `GET`, `POST` y `PATCH /:id` bajo `/api/v1/tasks` con `middleware.auth()`, sin `show` ni `destroy`
- [ ] 2.5 Arrancar el servidor para regenerar `.adonisjs/`, commitear el diff generado y revisar que `npm run typecheck` y `npm run lint` pasan en `backend/`
- [ ] 2.6 Comprobar a mano con `curl` y token: crear, listar, cambiar estado, `status` inválido (422), título vacío o de 256 caracteres (422), `assigneeId` inexistente (422), id inexistente (404) y petición sin token (401)

## 3. Frontend: cliente de la API

- [ ] 3.1 Añadir a `lib/types.ts` los tipos `TaskStatus` (`'pending' | 'in_progress' | 'done'`) y `Task`, espejo de `TaskTransformer`
- [ ] 3.2 Hacer que `request` de `lib/api.ts` admita `PATCH`, añadir `title`, `status` y `assigneeId` a `FIELD_LABELS`, que `translate` cubra la regla `enum` y que `toApiError` traduzca el 404
- [ ] 3.3 Añadir `listTasks`, `createTask` y `updateTask` a `lib/api.ts`, desenvolviendo `{ data }` como el resto

## 4. Frontend: pantalla

- [ ] 4.1 Crear `pages/tasks-page.tsx` con carga de la lista al montar, estado de carga y aviso de error, reutilizando `Card`, `Alert`, `Button`, `Input`, `Label` y `FieldError`
- [ ] 4.2 Añadir el formulario de creación con un único campo de título, mostrando el error de `title` junto al campo y añadiendo la fila devuelta sin recargar
- [ ] 4.3 Pintar cada fila con título, responsable (`fullName ?? 'Sin nombre'`) y un `<select>` nativo de estado con las etiquetas Pendiente, En curso y Hecho; sin fechas, marcas de vencida ni presencia
- [ ] 4.4 Implementar el cambio de estado optimista con vuelta atrás y aviso si el servidor lo rechaza; ante 404 retirar la fila y avisar
- [ ] 4.5 Ante un 401 en cualquier llamada de tareas, cerrar la sesión local (exponiendo esa vía desde `auth-context`) y llevar a iniciar sesión
- [ ] 4.6 Implementar el estado vacío: explicación de la lista compartida más el formulario para crear la primera tarea
- [ ] 4.7 Registrar `/tasks` en `routes/app-routes.tsx` dentro de `ProtectedRoute`, sin tocar el comodín ni la redirección tras entrar; enlazar `/profile` → `/tasks` y `/tasks` → `/profile`
- [ ] 4.8 Revisar que `npm run build` y `npm run lint` pasan en `frontend/`, y recorrer a mano el flujo completo en el navegador
