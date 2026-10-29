# Guía de Despliegue con Docker Compose

El proyecto está diseñado bajo un enfoque de **cero dependencias en el host**: todo el ciclo de vida (compilación, inicialización de base de datos y ejecución en producción) corre dentro de contenedores Docker.

---

## Servicios Definidos en `docker-compose.yml`

```yaml
services:
  sqlserver:      # Microsoft SQL Server 2025 Express con healthcheck activo
  db-init:        # Contenedor efímero que ejecuta DDL.sql y DML.sql mediante sqlcmd
  app:            # Aplicación web monolítica ASP.NET Core 10 LTS
```

### 1. `sqlserver`
- **Imagen:** `mcr.microsoft.com/mssql/server:2025-latest`
- **Puerto:** `1433:1433`
- **Healthcheck:** Ejecuta `sqlcmd` cada 10 segundos verificando conectividad mediante `SELECT 1`.
- **Persistencia:** Almacena los archivos de datos (`.mdf` y `.ldf`) en el volumen Docker `sqlserver-data`.

### 2. `db-init`
- **Dependencia:** `sqlserver` en condición `service_healthy`.
- **Comportamiento:** Espera a que SQL Server esté listo para aceptar conexiones, ejecuta `db/DDL.sql` (creación de base de datos y tablas) y `db/DML.sql` (datos de prueba), y luego termina con éxito (`restart: "no"`).

### 3. `app`
- **Dependencia:** `db-init` en condición `service_completed_successfully`.
- **Compilación:** Multi-stage build utilizando `dotnet/sdk:10.0` para compilar y publicar en modo Release, y `dotnet/aspnet:10.0` para la ejecución ligera.
- **Puerto:** `8080:8080`
- **Seguridad:** Ejecuta bajo el usuario no privilegiado `$APP_UID`.

---

## Guía Operativa

### Iniciar la Solución
```bash
docker compose up -d --build
```

### Consultar el Estado de los Contenedores
```bash
docker compose ps
```

Salida esperada:
```text
NAME                  STATUS                    PORTS
personapi-app         Up                        0.0.0.0:8080->8080/tcp
personapi-db-init     Exited (0)                
personapi-sqlserver   Up (healthy)              0.0.0.0:1433->1433/tcp
```

### Inspeccionar Registros de la Base de Datos
```bash
docker compose logs -f db-init
```

### Detener el Entorno Conservando Datos
```bash
docker compose down
```

### Reinicio Limpio (Eliminar Base de Datos y Reaprovisionar)
```bash
docker compose down -v
docker compose up -d --build
```
