# Pruebas de Calidad y Verificación Automatizada

El repositorio cuenta con una suite integral de pruebas de humo automatizadas ubicada en `pruebas/prueba-humo.ps1`.

---

## Ejecución de las Pruebas

Con el entorno levantado en Docker (`http://localhost:8080`), ejecute en PowerShell:

```powershell
powershell -ExecutionPolicy Bypass -File pruebas\prueba-humo.ps1
```

---

## Cobertura de Verificaciones (89 Aserciones)

La suite evalúa tanto la API RESTful como el flujo web MVC:

### 1. Pruebas de la API REST
- **CRUD de Personas:** Creación, consulta por cédula, actualización, detección de cédulas duplicadas (`409 Conflict`), validación de campos obligatorios (`400 Bad Request`).
- **CRUD de Profesiones:** Creación, consulta por id, actualización, identificadores duplicados y eliminación.
- **CRUD de Estudios:** Inserción con llave compuesta `(id_prof, cc_per)`, verificación de llaves foráneas existentes (rechazo si la persona o profesión no existen con `400`), detección de estudios duplicados (`409 Conflict`), actualización de fecha y universidad.
- **CRUD de Teléfonos:** Registro de líneas telefónicas, validación de formato numérico, verificación de dueño existente, actualización y eliminación.
- **Integridad Referencial y Borrado en Cascada:** Al eliminar una persona de prueba, se verifica automáticamente que sus teléfonos y estudios asociados se hayan eliminado de la base de datos sin dejar registros huérfanos.

### 2. Pruebas de Formularios MVC
- Verificación del código `200 OK` en todas las pantallas (`Index`, `Details`, `Create`, `Edit`, `Delete`).
- Envío de formularios con tokens antiforgery y verificación de redirecciones `302 Found`.
- Presencia de mensajes de notificación en `TempData`.

### 3. Swagger / OpenAPI
- Verificación de disponibilidad del endpoint `/swagger/v1/swagger.json`.

---

## Criterio de Éxito

Al finalizar, la consola muestra el resultado general:

```text
==========================================================
RESULTADO: 89 pruebas OK, 0 fallidas.
==========================================================
```
