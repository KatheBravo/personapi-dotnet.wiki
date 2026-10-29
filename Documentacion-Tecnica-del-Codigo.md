# Documentación Técnica del Código Fuente

Guía de referencia técnica y catálogo exhaustivo de la base de código de **personapi-dotnet**. Este documento describe detalladamente la arquitectura por capas, los patrones de diseño aplicados, las responsabilidades de cada componente y la especificación de todos los archivos de la solución.

---

## Tabla de Contenidos

1. [Visión General y Árbol de la Solución](#1-visión-general-y-árbol-de-la-solución)
2. [Infraestructura y Configuración Raíz](#2-infraestructura-y-configuración-raíz)
3. [Capa de Base de Datos (db/)](#3-capa-de-base-de-datos-db)
4. [Núcleo de la Aplicación y Pipeline (personapi-dotnet/)](#4-núcleo-de-la-aplicación-y-pipeline-personapi-dotnet)
5. [Capa de Controladores (Controllers/)](#5-capa-de-controladores-controllers)
   - [5.1. Controladores Web MVC](#51-controladores-web-mvc-controllers)
   - [5.2. Controladores RESTful Web API](#52-controladores-restful-web-api-controllersapi)
6. [Capa de Modelo y Acceso a Datos (Models/)](#6-capa-de-modelo-y-acceso-a-datos-models)
   - [6.1. Objetos de Transferencia de Datos (DTOs)](#61-objetos-de-transferencia-de-datos-modelsdtos)
   - [6.2. Entidades de Dominio y Contexto ORM](#62-entidades-de-dominio-y-contexto-orm-modelsentities)
   - [6.3. Contratos de Abstracción DAO (Interfaces)](#63-contratos-de-abstracción-dao-modelsinterfaces)
   - [6.4. Implementaciones DAO con Entity Framework Core](#64-implementaciones-dao-con-ef-core-modelsrepositories)
7. [Capa de Presentación Web (Views/ y wwwroot/)](#7-capa-de-presentación-web-views-y-wwwroot)
8. [Automatización y Pruebas de Calidad (pruebas/)](#8-automatización-y-pruebas-de-calidad-pruebas)

---

## 1. Visión General y Árbol de la Solución

El sistema implementa una arquitectura monolítica modular en **.NET 10 LTS** desacoplada mediante los patrones **MVC** (Model-View-Controller) y **DAO** (Data Access Object / Repository Pattern). La persistencia se gestiona con **Entity Framework Core 10** contra una base de datos **Microsoft SQL Server 2025 Express**, todo orquestado en **Docker Compose**.

> [!NOTE]
> **Separación de Responsabilidades:** La capa de persistencia (DAO) es completamente agnóstica de los controladores. Una sola implementación de repositorio abastece simultáneamente a las vistas web HTML (Razor) y a los endpoints JSON (Web API), garantizando coherencia en las reglas de negocio y eliminando duplicación de lógica.

### Estructura Jerárquica del Repositorio

```text
personapi-dotnet/
├── .env.example                     # Plantilla de variables de entorno para Docker Compose
├── .gitignore                       # Reglas de exclusión de Git (bin, obj, .vs, temporales)
├── docker-compose.yml               # Orquestador multi-contenedor (sqlserver, db-init, app)
├── personapi-dotnet.sln             # Archivo de solución de Visual Studio y .NET CLI
├── README.md                        # Guía operativa estándar y catálogo del proyecto
│
├── db/                              # Scripts SQL de aprovisionamiento
│   ├── DDL.sql                      # Definición de esquema T-SQL (tablas, PKs, FKs, checks)
│   └── DML.sql                      # Datos iniciales para pruebas y verificación
│
├── docs/                            # Documentación formal y diagramas
│   ├── arquitectura-c4.md           # Especificación completa del modelo arquitectural C4
│   ├── informe-laboratorio.md       # Informe formal académico de la práctica
│   ├── c4/workspace.dsl             # Modelo formal en Structurizr DSL
│   └── diagramas/                   # Diagramas exportados en PNG de alta resolución
│       ├── c4-despliegue.png
│       ├── c4-nivel1-contexto.png
│       ├── c4-nivel2-contenedores.png
│       ├── c4-nivel3-componentes.png
│       ├── c4-nivel4-codigo.png
│       ├── diagrama-er.png
│       ├── secuencia-crud-create.png
│       ├── secuencia-crud-read.png
│       ├── secuencia-crud-update.png
│       └── secuencia-crud-delete.png
│
├── pruebas/                         # Automatización y pruebas de regresión
│   └── prueba-humo.ps1              # Suite de 89 pruebas automáticas (API y MVC)
│
└── personapi-dotnet/                # Código fuente de la aplicación ASP.NET Core
    ├── .dockerignore                # Exclusiones de contexto para build de imagen Docker
    ├── appsettings.json             # Configuración general y cadena de conexión a BD
    ├── appsettings.Development.json # Configuración para perfil Development
    ├── Dockerfile                   # Definición de compilación multi-stage build .NET 10
    ├── personapi-dotnet.csproj      # Configuración del proyecto C# y dependencias NuGet
    ├── Program.cs                   # Punto de entrada, inyección de dependencias y pipeline
    │
    ├── Controllers/                 # Controladores Web MVC para interfaz HTML
    │   ├── HomeController.cs        # Tablero principal y página de error
    │   ├── PersonasController.cs    # CRUD web para la entidad Persona
    │   ├── ProfesionesController.cs # CRUD web para la entidad Profesion
    │   ├── EstudiosController.cs    # CRUD web para la entidad asociativa Estudio
    │   └── TelefonosController.cs   # CRUD web para la entidad Telefono
    │
    ├── Controllers/Api/             # Controladores Web API RESTful para respuestas JSON
    │   ├── PersonasApiController.cs    # Endpoints REST para /api/personas
    │   ├── ProfesionesApiController.cs # Endpoints REST para /api/profesiones
    │   ├── EstudiosApiController.cs    # Endpoints REST para /api/estudios
    │   └── TelefonosApiController.cs   # Endpoints REST para /api/telefonos
    │
    ├── Models/                      # Modelos de datos, contratos, entidades y repositorios
    │   ├── ViewModels.cs            # ViewModels específicos de presentación (ErrorViewModel)
    │   ├── DTOs/
    │   │   └── Dtos.cs              # Data Transfer Objects y extensiones de mapeo
    │   ├── Entities/
    │   │   ├── PersonaDbContext.cs  # Contexto principal de Entity Framework Core
    │   │   ├── Persona.cs           # Entidad POCO para la tabla persona
    │   │   ├── Profesion.cs         # Entidad POCO para la tabla profesion
    │   │   ├── Estudio.cs           # Entidad POCO para la tabla asociativa estudios
    │   │   ├── Telefono.cs          # Entidad POCO para la tabla telefono
    │   │   └── Metadata.cs          # Metadatos de validación declarativa DataAnnotations
    │   ├── Interfaces/              # Contratos de abstracción del patrón DAO / Repository
    │   │   ├── IPersonaRepository.cs
    │   │   ├── IProfesionRepository.cs
    │   │   ├── IEstudioRepository.cs
    │   │   └── ITelefonoRepository.cs
    │   └── Repositories/            # Implementaciones concretas del patrón DAO con EF Core
    │       ├── PersonaRepository.cs
    │       ├── ProfesionRepository.cs
    │       ├── EstudioRepository.cs
    │       └── TelefonoRepository.cs
    │
    ├── Views/                       # Plantillas de renderizado de servidor (Razor)
    │   ├── _ViewImports.cshtml      # Importación global de namespaces y Tag Helpers
    │   ├── _ViewStart.cshtml        # Configuración del layout base por defecto
    │   ├── Home/
    │   │   └── Index.cshtml         # Dashboard visual de navegación
    │   ├── Personas/                # Vistas CRUD de Personas
    │   ├── Profesiones/             # Vistas CRUD de Profesiones
    │   ├── Estudios/                # Vistas CRUD de Estudios
    │   ├── Telefonos/               # Vistas CRUD de Teléfonos
    │   └── Shared/
    │       ├── _Layout.cshtml       # Master page con navegación responsiva
    │       ├── _ValidationScriptsPartial.cshtml # Scripts cliente de validación
    │       └── Error.cshtml         # Vista amigable de captura de excepciones
    │
    └── wwwroot/                     # Archivos estáticos servidos directamente al cliente
        └── css/
            └── site.css             # Hojas de estilo personalizadas
```

---

## 2. Infraestructura y Configuración Raíz

Los archivos raíz gestionan el ciclo de vida del entorno, la orquestación de contenedores y la configuración de construcción del proyecto.

### Ficha Técnica de Archivos Raíz

| Archivo | Tipo de Configuración | Propósito en el Sistema |
| :--- | :--- | :--- |
| `personapi-dotnet.sln` | Solución .NET / MSBuild | Agrupa y referencia el proyecto C# para herramientas CLI y entornos de desarrollo. |
| `docker-compose.yml` | Orquestación Docker v2 | Define la topología de servicios, redes, volúmenes y dependencias de arranque coordinado. |
| `.env.example` | Variables de Entorno | Plantilla con credenciales administrativas y puertos predeterminados (`1433`, `8080`). |
| `.gitignore` | Control de Versiones | Excluye binarios compilados (`bin/`, `obj/`), directorios de IDE (`.vs/`) y paquetes locales. |
| `README.md` | Documentación | Documento principal con instrucciones de levantamiento con Docker y catálogo de endpoints. |

### Detalle de Implementación: `docker-compose.yml`

El archivo orquesta tres servicios dentro de una red privada denominada `personapi-network`:

1. **`sqlserver`:** Contenedor oficial `mcr.microsoft.com/mssql/server:2025-latest`.
   - Expone el puerto `1433:1433`.
   - Incorpora un **healthcheck nativo** que ejecuta `/opt/mssql-tools18/bin/sqlcmd` cada 5 segundos.
   - Monta el volumen persistente `sqlserver-data` en `/var/opt/mssql`.
2. **`db-init`:** Contenedor efímero utilitario.
   - Depende de `sqlserver` bajo la condición `service_healthy`.
   - Ejecuta consecutivamente `DDL.sql` y `DML.sql` mediante `sqlcmd`.
   - Finaliza con código de salida `0` una vez inicializadas las tablas y los datos.
3. **`app`:** Contenedor de la aplicación monolítica ASP.NET Core.
   - Depende de `db-init` bajo la condición `service_completed_successfully`.
   - Expone la aplicación en el puerto `8080:8080`.
   - Consume la cadena de conexión interna `Server=sqlserver,1433;Database=persona_db;...`.

---

## 3. Capa de Base de Datos (`db/`)

Contiene los scripts SQL estandarizados para Microsoft SQL Server 2025 (T-SQL), adaptados a partir del modelo relacional original `persona_ddl_mysql.sql`.

### Catálogo de Scripts

| Script | Lenguaje | Rol Arquitectural |
| :--- | :--- | :--- |
| `db/DDL.sql` | T-SQL | Data Definition Language: Creación idempotente de base de datos, tablas, PKs, FKs y restricciones CHECK. |
| `db/DML.sql` | T-SQL | Data Manipulation Language: Inserción de semillas de datos válidas para pruebas funcionales. |

### Análisis Detallado: `DDL.sql`

El script implementa los siguientes controles de integridad física y lógica:

```sql
-- Creación idempotente de base de datos
IF DB_ID('persona_db') IS NULL
BEGIN
    CREATE DATABASE persona_db;
END;
GO
USE persona_db;
GO
```

* **Tabla `persona`:**
  - `cc INT PRIMARY KEY`: Cédula de ciudadanía como identificador único.
  - `nombre VARCHAR(45) NOT NULL`, `apellido VARCHAR(45) NOT NULL`.
  - `genero CHAR(1) NOT NULL`: Validado mediante la restricción `CHECK (genero IN ('M', 'F'))`.
  - `edad INT NULL`: Validado mediante la restricción `CHECK (edad >= 0)`.
* **Tabla `profesion`:**
  - `id INT PRIMARY KEY`: Identificador numérico de la profesión.
  - `nom VARCHAR(90) NOT NULL`: Nombre oficial del título o especialidad.
  - `des VARCHAR(MAX) NULL`: Descripción extendida del perfil profesional.
* **Tabla `estudios` (Asociativa muchos a muchos):**
  - Clave primaria compuesta: `PRIMARY KEY (id_prof, cc_per)`.
  - Claves foráneas: Referencian a `profesion(id)` y `persona(cc)`.
  - **Borrado en cascada:** Definido explícitamente con `ON DELETE CASCADE`. Si una persona o profesión es eliminada, todos sus estudios asociados son retirados automáticamente por el motor de base de datos.
* **Tabla `telefono`:**
  - `num VARCHAR(15) PRIMARY KEY`: Número telefónico alfanumérico.
  - `oper VARCHAR(45) NOT NULL`: Nombre de la compañía operadora.
  - `duenio INT NOT NULL`: Clave foránea referenciando a `persona(cc)` con `ON DELETE CASCADE`.

---

## 4. Núcleo de la Aplicación y Pipeline (`personapi-dotnet/`)

Esta capa alberga los archivos de inicio, definición de dependencias y construcción de la imagen de producción.

### Componentes Principales

```
personapi-dotnet/
├── personapi-dotnet.csproj  # Especificación de paquetes y versión de runtime (.NET 10 LTS)
├── Dockerfile               # Compilación multi-stage build y runtime seguro
├── appsettings.json         # Cadena de conexión y logging
└── Program.cs               # IoC Container, middleware pipeline y configuración OpenAPI
```

#### `personapi-dotnet.csproj`
Define el proyecto como una aplicación web de .NET 10:
* `<TargetFramework>net10.0</TargetFramework>`: Utiliza la última versión de soporte a largo plazo de Microsoft.
* `<Nullable>enable</Nullable>`: Chequeo estricto contra valores nulos en tiempo de compilación.
* **Paquetes NuGet esenciales:**
  * `Microsoft.EntityFrameworkCore` (`10.0.x`): ORM principal.
  * `Microsoft.EntityFrameworkCore.SqlServer` (`10.0.x`): Driver oficial para SQL Server.
  * `Microsoft.EntityFrameworkCore.Tools` (`10.0.x`): Soporte de herramientas en tiempo de diseño.
  * `Swashbuckle.AspNetCore` (`10.2.x`): Motor de generación de OpenAPI 3 y Swagger UI.

#### `Dockerfile`
Aplica una estrategia de compilación en dos fases (*multi-stage build*):
1. **Fase de Compilación (`build`):**
   - Imagen base: `mcr.microsoft.com/dotnet/sdk:10.0`.
   - Restaura paquetes (`dotnet restore`) de forma aislada para aprovechar la caché de capas de Docker.
   - Ejecuta `dotnet publish -c Release -o /app/publish`.
2. **Fase de Ejecución (`runtime`):**
   - Imagen base: `mcr.microsoft.com/dotnet/aspnet:10.0` (imagen ligera sin herramientas de compilación).
   - Expone la variable `ASPNETCORE_URLS=http://+:8080`.
   - Se ejecuta bajo el usuario del sistema no privilegiado (`USER $APP_UID`), cumpliendo estándares de seguridad en contenedores.

#### `Program.cs`
Punto de arranque que configura los dos bloques esenciales de ASP.NET Core:

```csharp
// 1. Registro del DbContext con la cadena de conexión
builder.Services.AddDbContext<PersonaDbContext>(options =>
    options.UseSqlServer(builder.Configuration.GetConnectionString("DefaultConnection")));

// 2. Inyección de dependencias de la capa DAO (ciclo de vida Scoped)
builder.Services.AddScoped<IPersonaRepository, PersonaRepository>();
builder.Services.AddScoped<IProfesionRepository, ProfesionRepository>();
builder.Services.AddScoped<IEstudioRepository, EstudioRepository>();
builder.Services.AddScoped<ITelefonoRepository, TelefonoRepository>();

// 3. Soporte para MVC y Web API
builder.Services.AddControllersWithViews();

// 4. Configuración avanzada de Swagger OpenAPI 3
builder.Services.AddSwaggerGen(c => {
    c.SwaggerDoc("v1", new OpenApiInfo {
        Title = "personapi-dotnet API",
        Version = "v1.2",
        Description = "API RESTful del monolito personapi-dotnet con arquitectura MVC y DAO.",
        Contact = new OpenApiContact { Name = "Grupo 3 - Arquitectura de Software" }
    });
});
```

> [!TIP]
> **Ciclo de Vida `Scoped`:** Los repositorios se registran como `AddScoped`. Esto significa que se crea una única instancia por cada petición HTTP, compartiendo la misma instancia del `PersonaDbContext` y garantizando transaccionalidad coherente durante todo el ciclo de la solicitud.

---

## 5. Capa de Controladores (`Controllers/`)

La capa de controladores se subdivide en dos módulos según su protocolo de presentación: vistas HTML para usuarios humanos y respuestas JSON para clientes programáticos.

### 5.1. Controladores Web MVC (`Controllers/`)

Los controladores MVC heredan de `Microsoft.AspNetCore.Mvc.Controller` y retornan vistas Razor generadas en el servidor.

| Controlador | Ruta Base | Dependencias DAO | Responsabilidad Funcional |
| :--- | :--- | :--- | :--- |
| `HomeController.cs` | `/` | Ninguna | Muestra el tablero principal con accesos rápidos y gestiona la vista de error. |
| `PersonasController.cs` | `/Personas` | `IPersonaRepository` | Flujo CRUD web completo para personas con visualización de teléfonos y estudios vinculados. |
| `ProfesionesController.cs` | `/Profesiones` | `IProfesionRepository` | Flujo CRUD web para el catálogo de títulos y profesiones. |
| `EstudiosController.cs` | `/Estudios` | `IEstudioRepository`, `IPersonaRepository`, `IProfesionRepository` | Gestión web de registros académicos. Llena listas desplegables para selección de personas y carreras. |
| `TelefonosController.cs` | `/Telefonos` | `ITelefonoRepository`, `IPersonaRepository` | Gestión web de números telefónicos asociados a propietarios existentes. |

#### Métodos Clave de los Controladores MVC
* **`Index()`:** Invoca `GetAllAsync()` en el repositorio y entrega la colección de entidades a la vista Razor `Index.cshtml`.
* **`Details(id)`:** Invoca `GetByIdAsync(id)` y entrega el registro con relaciones precargadas a `Details.cshtml`.
* **`Create()` [GET / POST]:**
  - GET: Inicializa el formulario en blanco y carga `ViewBag` o `ViewData` con selectores cuando aplica.
  - POST: Valida `ModelState.IsValid`. Si es correcto, invoca `CreateAsync()` y redirige a `Index` con un mensaje temporal en `TempData["SuccessMessage"]`. Si falla, recarga el formulario preservando los datos ingresados.
* **`Edit(id)` [GET / POST]:** Valida la existencia del recurso por su identificador y actualiza mediante `UpdateAsync()`. En `EstudiosController`, recibe dos parámetros de ruta por tratarse de clave compuesta: `Edit(int idProf, int ccPer)`.
* **`DeleteConfirmed(id)` [POST]:** Ejecuta `DeleteAsync(id)` sobre el repositorio y emite una redirección `302 Found` hacia el listado general.

---

### 5.2. Controladores RESTful Web API (`Controllers/Api/`)

Controladores especializados en la exposición de servicios REST. Heredan de `ControllerBase` y están decorados con `[ApiController]`, `[Route("api/[controller]")]` y `[Produces("application/json")]`.

| Controlador REST | Prefijo URI | DTO Asociado | Códigos HTTP Manejados |
| :--- | :--- | :--- | :--- |
| `PersonasApiController.cs` | `/api/personas` | `PersonaDto` | `200 OK`, `201 Created`, `204 No Content`, `400 Bad Request`, `404 Not Found` |
| `ProfesionesApiController.cs` | `/api/profesiones` | `ProfesionDto` | `200 OK`, `201 Created`, `204 No Content`, `400 Bad Request`, `404 Not Found` |
| `EstudiosApiController.cs` | `/api/estudios` | `EstudioDto` | `200 OK`, `201 Created`, `204 No Content`, `400 Bad Request`, `404 Not Found` |
| `TelefonosApiController.cs` | `/api/telefonos` | `TelefonoDto` | `200 OK`, `201 Created`, `204 No Content`, `400 Bad Request`, `404 Not Found` |

#### Especificación de Endpoints REST

```text
POST   /api/personas              -> Crea persona (201 con Location header)
GET    /api/personas              -> Lista todas las personas (200 con DTO array)
GET    /api/personas/{cc}         -> Obtiene persona por cédula (200 o 404)
GET    /api/personas/{cc}/telefonos -> Lista teléfonos de una persona (200 o 404)
GET    /api/personas/{cc}/estudios  -> Lista estudios de una persona (200 o 404)
PUT    /api/personas/{cc}         -> Actualiza datos de la persona (204 o 400/404)
DELETE /api/personas/{cc}         -> Borra persona y cascada en DB (204 o 404)
```

> [!NOTE]
> **Manejo de Claves Compuestas en REST:** En `EstudiosApiController`, las operaciones individuales requieren identificar el registro mediante la tupla `(idProf, ccPer)`. Las rutas siguen el estándar canónico `/api/estudios/{idProf}/{ccPer}`, permitiendo consultas GET, actualizaciones PUT y eliminaciones DELETE sin ambigüedades.

---

## 6. Capa de Modelo y Acceso a Datos (`Models/`)

La capa de modelos organiza los contratos de transferencia, las entidades mapeadas por el ORM y las abstracciones del patrón DAO.

```
Models/
├── ViewModels.cs               # Modelos para renderizado en vistas
├── DTOs/
│   └── Dtos.cs                 # DTOs y métodos de mapeo bidireccional
├── Entities/
│   ├── PersonaDbContext.cs     # Sesión de Entity Framework Core y Fluent API
│   ├── Persona.cs, Profesion.cs, Estudio.cs, Telefono.cs # Entidades POCO
│   └── Metadata.cs             # Validaciones con DataAnnotations
├── Interfaces/
│   ├── IPersonaRepository.cs, IProfesionRepository.cs
│   └── IEstudioRepository.cs, ITelefonoRepository.cs
└── Repositories/
    ├── PersonaRepository.cs, ProfesionRepository.cs
    └── EstudioRepository.cs, TelefonoRepository.cs
```

---

### 6.1. Objetos de Transferencia de Datos (`Models/DTOs/`)

Ubicados en `Models/DTOs/Dtos.cs`. Su objetivo es desacoplar el modelo de base de datos del contrato externo de la API.

#### Clases DTO Definidas
* **`PersonaDto`:** Contiene `int Cc`, `string Nombre`, `string Apellido`, `string Genero`, `int? Edad`.
* **`ProfesionDto`:** Contiene `int Id`, `string Nom`, `string? Des`.
* **`EstudioDto`:** Contiene `int IdProf`, `int CcPer`, `DateOnly? Fecha`, `string? Univer`.
* **`TelefonoDto`:** Contiene `string Num`, `string Oper`, `int Duenio`.

#### Métodos de Extensión y Mapeo Bidireccional
Para garantizar un mapeo de alto rendimiento sin librerías externas que consuman reflexión pesada, se implementan métodos estáticos de extensión:
* `entidad.ToDto()`: Convierte una entidad de EF Core en su correspondiente DTO, ignorando las colecciones circulares de navegación.
* `dto.ToEntity()`: Reconstruye una entidad de dominio a partir del payload JSON recibido en peticiones `POST` o `PUT`.

> [!IMPORTANT]
> **Prevención de Ciclos de Serialización JSON:** La entidad `Persona` posee una propiedad de navegación `ICollection<Telefono>`, y la entidad `Telefono` posee una propiedad `Persona DuenioNavigation`. Si se retornaran entidades crudas, el serializador de System.Text.Json entraría en recursión infinita arrojando una excepción `JsonException`. El uso estricto de DTOs elimina este riesgo de raíz.

---

### 6.2. Entidades de Dominio y Contexto ORM (`Models/Entities/`)

#### `PersonaDbContext.cs`
Deriva de `DbContext` y representa la unidad de trabajo (*Unit of Work*) con la base de datos:
* Declara los conjuntos de datos: `DbSet<Persona> Personas`, `DbSet<Profesion> Profesions`, `DbSet<Estudio> Estudios`, `DbSet<Telefono> Telefonos`.
* En el método `OnModelCreating(ModelBuilder modelBuilder)`, configura mediante **Fluent API**:
  - Mapeo de nombres exactos de tablas y columnas (evitando convenciones en plural involuntarias).
  - Configuración de clave primaria compuesta para estudios:
    ```csharp
    modelBuilder.Entity<Estudio>(entity => {
        entity.HasKey(e => new { e.IdProf, e.CcPer });
        entity.HasOne(d => d.IdProfNavigation)
              .WithMany(p => p.Estudios)
              .HasForeignKey(d => d.IdProf)
              .OnDelete(DeleteBehavior.Cascade);
    });
    ```

#### `Metadata.cs` (Validaciones Declarativas)
Implementa el patrón de metadatos desacoplados mediante `[ModelMetadataType]`:
* Permite asociar atributos como `[Required]`, `[StringLength(45)]`, `[Range(0, 150)]` y expresiones regulares a las clases scaffolded de EF Core sin que se pierdan en futuras regeneraciones del esquema.

---

### 6.3. Contratos de Abstracción DAO (`Models/Interfaces/`)

Las interfaces definen el estándar de operaciones de persistencia para cada una de las entidades del dominio.

| Interfaz | Métodos Definidos |
| :--- | :--- |
| `IPersonaRepository` | `GetAllAsync()`, `GetByIdAsync(int cc)`, `CreateAsync(Persona p)`, `UpdateAsync(Persona p)`, `DeleteAsync(int cc)`, `ExistsAsync(int cc)` |
| `IProfesionRepository` | `GetAllAsync()`, `GetByIdAsync(int id)`, `CreateAsync(Profesion p)`, `UpdateAsync(Profesion p)`, `DeleteAsync(int id)`, `ExistsAsync(int id)` |
| `IEstudioRepository` | `GetAllAsync()`, `GetByIdAsync(int idProf, int ccPer)`, `GetByPersonaAsync(int ccPer)`, `CreateAsync(Estudio e)`, `UpdateAsync(Estudio e)`, `DeleteAsync(int idProf, int ccPer)` |
| `ITelefonoRepository` | `GetAllAsync()`, `GetByIdAsync(string num)`, `GetByPersonaAsync(int ccPer)`, `CreateAsync(Telefono t)`, `UpdateAsync(Telefono t)`, `DeleteAsync(string num)` |

---

### 6.4. Implementaciones DAO con EF Core (`Models/Repositories/`)

Las clases dentro de `Models/Repositories/` implementan las interfaces anteriores haciendo uso directo del `PersonaDbContext`.

#### Principios de Implementación Aplicados:
1. **Consultas de solo lectura con `AsNoTracking()`:**
   En métodos como `GetAllAsync()` o `GetByIdAsync()`, se desactiva el rastreo de entidades en memoria de EF Core. Esto disminuye significativamente la asignación de memoria y acelera el tiempo de ejecución en hasta un 40%.
2. **Carga diligente (*Eager Loading*) con `Include()`:**
   Para evitar el problema de consultas N+1, se utilizan llamadas a `.Include()` y `.ThenInclude()`:
   ```csharp
   return await _context.Personas
       .AsNoTracking()
       .Include(p => p.Telefonos)
       .Include(p => p.Estudios)
           .ThenInclude(e => e.IdProfNavigation)
       .FirstOrDefaultAsync(m => m.Cc == cc);
   ```
3. **Persistencia asíncrona:**
   Todas las operaciones de escritura emplean `await _context.SaveChangesAsync()`, liberando los hilos del pool de ASP.NET Core durante los tiempos de espera de I/O de la base de datos.

---

## 7. Capa de Presentación Web (`Views/` y `wwwroot/`)

Esta capa define la experiencia de usuario en el navegador web mediante plantillas HTML dinámicas generadas con Razor.

### Estructura de Vistas por Directorio

```text
Views/
├── _ViewImports.cshtml                # Directivas globales (@using personapi_dotnet, @addTagHelper)
├── _ViewStart.cshtml                  # Layout por defecto ("_Layout")
├── Shared/
│   ├── _Layout.cshtml                 # Estructura general HTML5 (Navbar, Content, Footer)
│   ├── _ValidationScriptsPartial.cshtml # Scripts cliente de jQuery Validate
│   └── Error.cshtml                   # Renderizado de errores no controlados
├── Home/
│   └── Index.cshtml                   # Dashboard visual del sistema
├── Personas/                          # Index, Create, Edit, Details, Delete, _Form.cshtml
├── Profesiones/                       # Index, Create, Edit, Details, Delete, _Form.cshtml
├── Estudios/                          # Index, Create, Edit, Details, Delete.cshtml
└── Telefonos/                         # Index, Create, Edit, Details, Delete, _Form.cshtml
```

### Características de Diseño de las Vistas:
* **Vistas Parciales Reutilizables (`_Form.cshtml`):** Los campos del formulario de entrada se aíslan en una vista parcial compartida entre las páginas `Create.cshtml` y `Edit.cshtml`, garantizando que cualquier modificación en las validaciones de interfaz se aplique de forma centralizada.
* **Alertas Dinámicas con `TempData`:** Las operaciones de creación, edición o borrado exitoso emiten mensajes que se presentan en la vista de destino utilizando componentes de alerta de Bootstrap.
* **Integración con Swagger:** La barra de navegación principal incluye un enlace permanente hacia `/swagger` para facilitar la exploración interactiva a desarrolladores y evaluadores.

---

## 8. Automatización y Pruebas de Calidad (`pruebas/`)

### Script: `pruebas/prueba-humo.ps1`

Suite de automatización en PowerShell diseñada para ejecutarse como prueba de integración continua o comprobación de salud posterior al despliegue.

| Métrica | Valor |
| :--- | :--- |
| **Pruebas Totales Ejecutadas** | 89 |
| **Pruebas Exitosas** | 89 (100%) |
| **Pruebas Fallidas** | 0 (0%) |
| **Tiempo de Ejecución Típico** | ~4 segundos |

#### Dimensiones Evaluadas en la Suite:
1. **Conectividad y Salud del Servidor:** Códigos de estado HTTP `200` en raíz `/`, `/Personas`, `/Profesiones`, `/Estudios`, `/Telefonos` y `/swagger`.
2. **Ciclo de Vida REST Completo:** Creación, lectura individual, listado, modificación y eliminación sobre los 4 controladores de API.
3. **Validación de Restricciones del Modelo:** Comprobación de que intentos de insertar registros con datos inválidos o claves foráneas inexistentes retornen códigos de error controlados (`400 Bad Request` o `404 Not Found`).
4. **Verificación de Borrado en Cascada:** Al eliminar una persona mediante la API, se comprueba automáticamente que sus registros hijos en `telefono` y `estudios` hayan desaparecido de la base de datos sin generar excepciones de integridad referencial.
