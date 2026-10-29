# Arquitectura del Sistema (Modelo C4)

El modelo C4 permite comunicar la arquitectura del software mediante diferentes niveles de zoom, facilitando la comprensión tanto para audiencias generales como para desarrolladores y docentes.

---

## Nivel 1 · Diagrama de Contexto

Describe el sistema `personapi-dotnet` en relación con sus usuarios finales (administrativos a través del navegador web) y los sistemas o desarrolladores clientes que consumen la API REST.

[[images/c4-nivel1-contexto.png]]

- **Usuario administrativo:** Interactúa con los formularios y listados MVC bajo el protocolo HTTP (`:8080`).
- **Desarrollador / Cliente REST:** Consume e integra los servicios JSON de la API REST (`/api/*`).
- **personapi-dotnet:** Sistema de software monolítico que encapsula la lógica de negocio y la persistencia de datos.

---

## Nivel 2 · Diagrama de Contenedores

Ilustra las unidades desplegables que componen el sistema, todas orquestadas mediante Docker Compose:

[[images/c4-nivel2-contenedores.png]]

1. **Aplicación Web (Monolito):** ASP.NET Core 10 con controladores MVC, vistas Razor y API REST bajo el puerto `8080`.
2. **Inicializador de BD (`db-init`):** Contenedor efímero que ejecuta `sqlcmd` para aprovisionar `DDL.sql` y `DML.sql` una vez que el motor está saludable.
3. **Base de Datos (`persona_db`):** Microsoft SQL Server 2025 Express que almacena las tablas relacionales bajo el puerto `1433`.

---

## Nivel 3 · Diagrama de Componentes

Detalla los bloques internos de la aplicación web estructurados bajo los patrones **MVC** y **DAO**:

[[images/c4-nivel3-componentes.png]]

- **Controladores MVC:** Coordinan las solicitudes de la interfaz gráfica y retornan vistas `.cshtml`.
- **Controladores REST:** Responden peticiones JSON deserializadas contra objetos DTO.
- **DTOs y Mapeadores:** Aseguran un contrato limpio y desacoplado de las propiedades de navegación de la base de datos.
- **Generador OpenAPI:** Swashbuckle inspecciona los controladores y produce `swagger.json` y la consola interactiva Swagger UI.
- **Capa DAO (Interfaces y Repositorios):** Contratos (`IPersonaRepository`, etc.) e implementaciones con EF Core inyectados con ciclo de vida *Scoped*.
- **PersonaDbContext:** Sesión de trabajo de Entity Framework Core con mapeo explícito de tablas y relaciones.

---

## Nivel 4 · Diagrama de Código (Patrón DAO)

Muestra la estructura de clases del patrón DAO tomando como referencia la entidad `Persona`:

[[images/c4-nivel4-codigo.png]]

Los controladores conocen únicamente la interfaz `IPersonaRepository`. La clase `PersonaRepository` implementa dicha interfaz y utiliza `PersonaDbContext` para ejecutar consultas LINQ optimizadas (`AsNoTracking`, `Include`).

---

## Diagrama de Despliegue en Docker

Muestra la topología de red y almacenamiento en Docker Compose:

[[images/c4-despliegue.png]]

- Red interna de compose conectando los 3 contenedores.
- Exposición de puertos hacia el host (`8080` y `1433`).
- Volumen con nombre `sqlserver-data` montado en `/var/opt/mssql` para persistencia duradera.
