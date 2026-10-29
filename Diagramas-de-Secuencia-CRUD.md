# Diagramas de Secuencia UML (Operaciones CRUD)

Los diagramas de secuencia modelan la interacción temporal entre los actores y los componentes del sistema a través de las distintas capas arquitecturales: capa de presentación (Cliente HTTP / Vistas), controladores (MVC / API), validadores y DTOs, capa de acceso a datos (DAO Repository), contexto de Entity Framework Core y el motor relacional Microsoft SQL Server 2025.

---

## 1. Operación de Creación (CREATE)

Describe el flujo cuando un cliente solicita la creación de un nuevo registro (por ejemplo, `POST /api/personas` enviando un objeto `PersonaDto` o enviando un formulario web Razor).

[[images/secuencia-crud-create.png]]

### Detalle del Flujo Paso a Paso
1. **Recepción de la petición:** El cliente envía la solicitud HTTP POST con los datos del recurso.
2. **Validación del modelo:** El framework evalúa los atributos de `DataAnnotations` (`[Required]`, `[Range]`, `[RegularExpression]`). Si la validación falla, se responde inmediatamente con `400 Bad Request` o se recarga la vista con los mensajes de error.
3. **Verificación de unicidad:** El controlador consulta al repositorio mediante `ExistsAsync(cc)` para verificar que la clave primaria no esté duplicada.
4. **Mapeo a entidad:** El método de extensión `ToEntity()` transforma el DTO a la entidad de dominio de Entity Framework.
5. **Persistencia:** El repositorio ejecuta `DbSet.Add()` y `SaveChangesAsync()`.
6. **Inserción SQL:** Entity Framework genera y ejecuta la sentencia `INSERT INTO persona (...) VALUES (...)`.
7. **Respuesta:** 
   - En API REST: Se retorna `201 Created` con el encabezado `Location` indicando la URI del nuevo recurso y el DTO en el cuerpo.
   - En MVC: Se almacena un mensaje de éxito en `TempData` y se emite una redirección `302 Found` hacia la acción `Index`.

---

## 2. Operación de Lectura (READ)

Describe el flujo de consulta tanto para listados generales como para búsquedas por clave primaria (por ejemplo, `GET /api/personas/{cc}` o `GET /Personas/Details/{id}`).

[[images/secuencia-crud-read.png]]

### Detalle del Flujo Paso a Paso
1. **Recepción de la petición:** El cliente solicita la lectura del recurso mediante HTTP GET.
2. **Consulta en el repositorio:** El controlador delega la búsqueda en `GetByIdAsync(cc)` o `GetAllAsync()`.
3. **Optimización con LINQ:** El repositorio utiliza `AsNoTracking()` para omitir el seguimiento en memoria de cambios (mejorando el rendimiento de lectura) e `Include()` / `ThenInclude()` para cargar de forma anticipada las relaciones hijas (`Telefonos` y `Estudios`).
4. **Consulta SQL:** Entity Framework traduce la consulta LINQ a un `SELECT` con `LEFT JOIN` hacia SQL Server.
5. **Evaluación de existencia:**
   - Si no existe el registro, se retorna `404 Not Found`.
   - Si existe:
     - En API REST: La entidad se proyecta a DTO mediante `ToDto()` para eliminar referencias circulares y se responde con `200 OK` (JSON).
     - En MVC: Se entrega el modelo a la vista Razor y se responde con `200 OK` (HTML).

---

## 3. Operación de Actualización (UPDATE)

Describe el flujo de modificación de datos existentes (por ejemplo, `PUT /api/personas/{cc}` o `POST /Personas/Edit/{id}`).

[[images/secuencia-crud-update.png]]

### Detalle del Flujo Paso a Paso
1. **Recepción de la petición:** El cliente envía la solicitud con la clave en la URL y los datos modificados en el cuerpo.
2. **Validación de consistencia de claves:** Se comprueba que la clave de la URL coincida exactamente con la clave del cuerpo. Si difieren, se responde con `400 Bad Request`.
3. **Validación de reglas de negocio:** Se verifican los atributos de validación sobre los datos modificados.
4. **Búsqueda del registro rastreado:** El repositorio invoca `FindAsync(cc)` para obtener la entidad gestionada por el contexto. Si no se encuentra, se retorna `404 Not Found`.
5. **Aplicación de cambios:** Se actualizan las propiedades modificables (nombre, apellido, género, edad) manteniendo inmutable la clave primaria.
6. **Persistencia SQL:** `SaveChangesAsync()` detecta las propiedades alteradas y ejecuta un `UPDATE persona SET ... WHERE cc = @cc`.
7. **Respuesta:**
   - En API REST: Se responde con `204 No Content`.
   - En MVC: Se redirige a la vista `Index` con mensaje en `TempData`.

---

## 4. Operación de Eliminación (DELETE)

Describe el flujo de eliminación de un recurso y la activación automática de borrado en cascada (por ejemplo, `DELETE /api/personas/{cc}` o `POST /Personas/Delete/{id}`).

[[images/secuencia-crud-delete.png]]

### Detalle del Flujo Paso a Paso
1. **Recepción de la petición:** El cliente emite la solicitud de borrado indicando el identificador.
2. **Localización del registro:** El repositorio busca la entidad mediante `FindAsync(cc)`. Si no existe, se retorna `404 Not Found`.
3. **Marcado para eliminación:** Se invoca `DbSet.Remove(entidad)` y se confirma con `SaveChangesAsync()`.
4. **Ejecución y borrado en cascada en SQL Server:** Se ejecuta la sentencia `DELETE FROM persona WHERE cc = @cc`. Debido a la restricción `ON DELETE CASCADE` configurada en el DDL, el motor de SQL Server elimina de forma atómica todos los registros relacionados en las tablas `estudios` y `telefono`, preservando la integridad referencial sin dejar registros huérfanos.
5. **Respuesta:**
   - En API REST: Se retorna `204 No Content`.
   - En MVC: Se redirige a la lista con confirmación en `TempData`.
