# API REST y Documentación OpenAPI / Swagger

La API RESTful de `personapi-dotnet` permite la interoperabilidad de datos bajo formato JSON. Está documentada exhaustivamente mediante la especificación OpenAPI 3.0.

- **Swagger UI interactivo:** `http://localhost:8080/swagger`
- **JSON OpenAPI 3.0:** `http://localhost:8080/swagger/v1/swagger.json`

---

## Características de Swagger UI

La interfaz de Swagger ha sido configurada con mejoras para sustentación y desarrollo:
1. **Filtro de búsqueda (`EnableFilter`):** Permite buscar endpoints al instante por palabra clave.
2. **Duración de peticiones (`DisplayRequestDuration`):** Muestra el tiempo de respuesta en milisegundos en cada ejecución.
3. **Expansión por defecto (`DocExpansion.List`):** Todas las operaciones se muestran desplegadas para facilitar la vista general.
4. **Agrupación semántica (`Tags`):** Endpoints clasificados por `Personas`, `Profesiones`, `Estudios` y `Teléfonos`.
5. **Esquemas fuertemente documentados:** Cada DTO incluye descripciones de campos, rangos permitidos y expresiones regulares.

---

## Catálogo de Endpoints

### 1. Personas (`/api/personas`)

| Verbo | Ruta | Código OK | Códigos Error | Descripción |
|---|---|---|---|---|
| `GET` | `/api/personas` | `200 OK` | - | Lista todas las personas |
| `GET` | `/api/personas/{cc}` | `200 OK` | `404 Not Found` | Obtiene una persona por cédula |
| `GET` | `/api/personas/{cc}/telefonos` | `200 OK` | `404 Not Found` | Lista los teléfonos de una persona |
| `GET` | `/api/personas/{cc}/estudios` | `200 OK` | `404 Not Found` | Lista los estudios de una persona |
| `POST` | `/api/personas` | `201 Created` | `400 Bad Request`, `409 Conflict` | Crea una persona nueva |
| `PUT` | `/api/personas/{cc}` | `204 No Content` | `400 Bad Request`, `404 Not Found` | Actualiza datos de una persona |
| `DELETE` | `/api/personas/{cc}` | `204 No Content` | `404 Not Found` | Elimina en cascada |

#### Ejemplo con cURL:
```bash
curl -X POST http://localhost:8080/api/personas \
  -H "Content-Type: application/json" \
  -d '{"cc": 1099887766, "nombre": "Laura", "apellido": "Gómez", "genero": "F", "edad": 28}'
```

---

### 2. Profesiones (`/api/profesiones`)

| Verbo | Ruta | Código OK | Códigos Error | Descripción |
|---|---|---|---|---|
| `GET` | `/api/profesiones` | `200 OK` | - | Lista todas las profesiones |
| `GET` | `/api/profesiones/{id}` | `200 OK` | `404 Not Found` | Obtiene profesión por id |
| `POST` | `/api/profesiones` | `201 Created` | `400 Bad Request`, `409 Conflict` | Registra una nueva profesión |
| `PUT` | `/api/profesiones/{id}` | `204 No Content` | `400 Bad Request`, `404 Not Found` | Actualiza nombre o descripción |
| `DELETE` | `/api/profesiones/{id}` | `204 No Content` | `404 Not Found` | Elimina profesión y estudios asociados |

---

### 3. Estudios (`/api/estudios`)

| Verbo | Ruta | Código OK | Códigos Error | Descripción |
|---|---|---|---|---|
| `GET` | `/api/estudios` | `200 OK` | - | Lista todos los estudios |
| `GET` | `/api/estudios/{idProf}/{ccPer}` | `200 OK` | `404 Not Found` | Obtiene estudio por clave compuesta |
| `POST` | `/api/estudios` | `201 Created` | `400 Bad Request`, `409 Conflict` | Registra un nuevo estudio |
| `PUT` | `/api/estudios/{idProf}/{ccPer}` | `204 No Content` | `400 Bad Request`, `404 Not Found` | Actualiza fecha o universidad |
| `DELETE` | `/api/estudios/{idProf}/{ccPer}` | `204 No Content` | `404 Not Found` | Elimina el registro de estudio |

---

### 4. Teléfonos (`/api/telefonos`)

| Verbo | Ruta | Código OK | Códigos Error | Descripción |
|---|---|---|---|---|
| `GET` | `/api/telefonos` | `200 OK` | - | Lista todos los teléfonos |
| `GET` | `/api/telefonos/{num}` | `200 OK` | `404 Not Found` | Obtiene teléfono por número |
| `POST` | `/api/telefonos` | `201 Created` | `400 Bad Request`, `409 Conflict` | Asocia un teléfono a un dueño |
| `PUT` | `/api/telefonos/{num}` | `204 No Content` | `400 Bad Request`, `404 Not Found` | Actualiza operador o dueño |
| `DELETE` | `/api/telefonos/{num}` | `204 No Content` | `404 Not Found` | Elimina un número telefónico |
