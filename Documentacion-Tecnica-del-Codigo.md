# Documentación Técnica del Código Fuente

Esta sección detalla de forma exhaustiva la arquitectura interna, estructura de carpetas, responsabilidades de cada componente y la totalidad de los archivos que conforman la solución **personapi-dotnet**.

---

## 1. Visión General de la Estructura de la Solución

El proyecto sigue una arquitectura monolítica modular organizada en capas bien definidas bajo los patrones **MVC** (Model-View-Controller) y **DAO** (Data Access Object / Repository), promoviendo la separación de responsabilidades y la inyección de dependencias.

```
personapi-dotnet/
│
├── .env.example                     # Plantilla de variables de entorno para Docker Compose
├── .gitignore                       # Reglas de exclusión para Git (artefactos bin/obj, .vs)
├── docker-compose.yml               # Orquestador multi-contenedor (sqlserver, db-init, app)
├── personapi-dotnet.sln             # Archivo de solución de Visual Studio y .NET CLI
├── README.md                        # Documento principal y guía estándar del proyecto
│
├── db/                              # Scripts de base de datos
│   ├── DDL.sql                      # Definición de esquema T-SQL (tablas, PKs, FKs, restricciones)
│   └── DML.sql                      # Datos iniciales para pruebas
│
├── docs/                            # Documentación técnica y académica
│   ├── arquitectura-c4.md           # Especificación de arquitectura modelo C4
│   ├── informe-laboratorio.md       # Informe formal académico del laboratorio
│   ├── c4/
│   │   └── workspace.dsl            # Modelo arquitectónico canónico en Structurizr DSL
│   └── diagramas/                   # Diagramas exportados en formato PNG de alta resolución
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
├── pruebas/                         # Suite de pruebas automatizadas
│   └── prueba-humo.ps1              # Script de prueba de humo (89 pruebas API y vistas)
│
└── personapi-dotnet/                # Código fuente de la aplicación ASP.NET Core
    ├── .dockerignore                # Exclusiones de contexto para compilación Docker
    ├── appsettings.json             # Configuración general y cadena de conexión
    ├── appsettings.Development.json # Configuración específica para entorno Development
    ├── Dockerfile                   # Definición de compilación multi-stage build .NET 10
    ├── personapi-dotnet.csproj      # Configuración del proyecto C# y paquetes NuGet
    ├── Program.cs                   # Punto de entrada, configuración de servicios y middleware
    │
    ├── Controllers/                 # Controladores MVC para interfaz gráfica HTML (Razor)
    │   ├── HomeController.cs        # Vista principal y gestión de errores
    │   ├── PersonasController.cs    # CRUD web de Personas
    │   ├── ProfesionesController.cs # CRUD web de Profesiones
    │   ├── EstudiosController.cs    # CRUD web de Estudios
    │   └── TelefonosController.cs   # CRUD web de Teléfonos
    │
    ├── Controllers/Api/             # Controladores RESTful para API JSON con Swagger
    │   ├── PersonasApiController.cs    # Endpoints REST para /api/personas
    │   ├── ProfesionesApiController.cs # Endpoints REST para /api/profesiones
    │   ├── EstudiosApiController.cs    # Endpoints REST para /api/estudios
    │   └── TelefonosApiController.cs   # Endpoints REST para /api/telefonos
    │
    ├── Models/                      # Modelos, DTOs, Entidades y Repositorios
    │   ├── ViewModels.cs            # Modelos específicos para vistas (ErrorViewModel)
    │   ├── DTOs/
    │   │   └── Dtos.cs              # Clases DTO y extensiones de mapeo desacoplado
    │   ├── Entities/
    │   │   ├── PersonaDbContext.cs  # Contexto de Entity Framework Core
    │   │   ├── Persona.cs           # Entidad de dominio persona
    │   │   ├── Profesion.cs         # Entidad de dominio profesion
    │   │   ├── Estudio.cs           # Entidad de dominio estudios
    │   │   ├── Telefono.cs          # Entidad de dominio telefono
    │   │   └── Metadata.cs          # Metadatos de validación DataAnnotations
    │   ├── Interfaces/              # Contratos de abstracción del patrón Repository (DAO)
    │   │   ├── IPersonaRepository.cs
    │   │   ├── IProfesionRepository.cs
    │   │   ├── IEstudioRepository.cs
    │   │   └── ITelefonoRepository.cs
    │   └── Repositories/            # Implementación concreta del acceso a datos con EF Core
    │       ├── PersonaRepository.cs
    │       ├── ProfesionRepository.cs
    │       ├── EstudioRepository.cs
    │       └── TelefonoRepository.cs
    │
    ├── Views/                       # Plantillas de renderizado de interfaz gráfica (Razor)
    │   ├── _ViewImports.cshtml      # Importación de namespaces y tag helpers
    │   ├── _ViewStart.cshtml        # Definición de plantilla layout por defecto
    │   ├── Home/
    │   │   └── Index.cshtml         # Dashboard y tablero de bienvenida
    │   ├── Personas/
    │   │   ├── Index.cshtml, Create.cshtml, Edit.cshtml, Details.cshtml, Delete.cshtml, _Form.cshtml
    │   ├── Profesiones/
    │   │   ├── Index.cshtml, Create.cshtml, Edit.cshtml, Details.cshtml, Delete.cshtml, _Form.cshtml
    │   ├── Estudios/
    │   │   ├── Index.cshtml, Create.cshtml, Edit.cshtml, Details.cshtml, Delete.cshtml
    │   ├── Telefonos/
    │   │   ├── Index.cshtml, Create.cshtml, Edit.cshtml, Details.cshtml, Delete.cshtml, _Form.cshtml
    │   └── Shared/
    │       ├── _Layout.cshtml       # Plantilla maestra de estructura visual
    │       ├── _ValidationScriptsPartial.cshtml # Scripts cliente de validación
    │       └── Error.cshtml         # Vista de error de la aplicación
    │
    └── wwwroot/                     # Recursos estáticos servidos directamente al cliente
        └── css/
            └── site.css             # Estilos CSS de la aplicación
```

---

## 2. Archivos de Configuración y Raíz

### `personapi-dotnet.sln`
Archivo de solución que agrupa y referencia el proyecto `personapi-dotnet.csproj` para herramientas de construcción compatibles con MSBuild, Visual Studio y el comando `dotnet build`.

### `docker-compose.yml`
Define y orquesta tres servicios interconectados en la red interna aislada `personapi-network`:
- **`sqlserver`:** Contenedor oficial de Microsoft SQL Server 2025 Express (`mcr.microsoft.com/mssql/server:2025-latest`). Incluye healthcheck nativo ejecutando `/opt/mssql-tools18/bin/sqlcmd` para verificar la disponibilidad del motor antes de iniciar servicios dependientes.
- **`db-init`:** Contenedor de inicialización idempotente basado en la imagen de utilitarios de SQL Server. Espera a que `sqlserver` reporte estado saludable y ejecuta consecutivamente `DDL.sql` y `DML.sql`, finalizando con código de salida 0.
- **`app`:** Contenedor de la aplicación web ASP.NET Core compilada con Docker multi-stage build. Depende de la condición de éxito de `db-init`.

### `.env.example`
Plantilla con valores predeterminados para las variables de entorno utilizadas por Docker Compose:
- `MSSQL_SA_PASSWORD`: Contraseña administrativa de la base de datos.
- `SQLSERVER_PORT`: Puerto de conexión a la base de datos en el host (1433).
- `APP_PORT`: Puerto de acceso HTTP a la aplicación en el host (8080).

---

## 3. Directorio `db/` (Scripts de Base de Datos)

### `DDL.sql`
Script de definición de datos escrito para T-SQL en SQL Server 2025:
- Comprueba si existe la base de datos `persona_db`; de no existir, la crea.
- Aplica `USE persona_db;`.
- Crea las 4 tablas del dominio relacional:
  - `persona`: Clave primaria `cc INT`, campos `nombre VARCHAR(45)`, `apellido VARCHAR(45)`, `genero CHAR(1)` con restricción `CHECK (genero IN ('M', 'F'))`, `edad INT` con restricción `CHECK (edad >= 0)`.
  - `profesion`: Clave primaria `id INT`, campos `nom VARCHAR(90)`, `des VARCHAR(MAX)`.
  - `estudios`: Clave primaria compuesta `(id_prof, cc_per)`, campo `fecha DATE`, `univer VARCHAR(50)`. Posee claves foráneas referenciando a `profesion(id)` y `persona(cc)` con borrado en cascada `ON DELETE CASCADE`.
  - `telefono`: Clave primaria `num VARCHAR(15)`, campo `oper VARCHAR(45)`, clave foránea `duenio INT` hacia `persona(cc)` con borrado en cascada `ON DELETE CASCADE`.

### `DML.sql`
Script de manipulación de datos que inserta registros iniciales válidos de prueba para poblar las profesiones, personas, números de teléfono y registros académicos de estudio.

---

## 4. Directorio `personapi-dotnet/` (Proyecto Principal)

### `personapi-dotnet.csproj`
Define las propiedades del proyecto C#:
- `TargetFramework`: `net10.0` (LTS).
- `Nullable`: Habilitado para prevención en tiempo de compilación de referencias nulas (`NullReferenceException`).
- `ImplicitUsings`: Habilitado para reducir directivas `using` redundantes.
- Paquetes NuGet:
  - `Microsoft.EntityFrameworkCore`: Núcleo del ORM.
  - `Microsoft.EntityFrameworkCore.SqlServer`: Proveedor específico para SQL Server.
  - `Microsoft.EntityFrameworkCore.Tools`: Soporte para herramientas de consola y scaffolding.
  - `Swashbuckle.AspNetCore`: Generador de especificaciones OpenAPI 3.0 y Swagger UI interactivo.

### `Dockerfile`
Construcción optimizada en dos etapas:
1. **Etapa `build`:** Imagen `mcr.microsoft.com/dotnet/sdk:10.0`. Copia archivos de proyecto, ejecuta `dotnet restore`, copia el código restante y compila en modo `Release` mediante `dotnet publish -o /app/publish`.
2. **Etapa `runtime`:** Imagen ligera `mcr.microsoft.com/dotnet/aspnet:10.0`. Establece variables de entorno (`ASPNETCORE_URLS=http://+:8080`), expone el puerto 8080, copia los binarios de la etapa anterior y ejecuta la aplicación como usuario no privilegiado (`USER $APP_UID`).

### `Program.cs`
Punto de inicio centralizado de ASP.NET Core:
- **Configuración de servicios:**
  - Registra controladores con vistas (`AddControllersWithViews()`).
  - Configura `PersonaDbContext` leyendo la cadena de conexión `ConnectionStrings:DefaultConnection`.
  - Inyecta las dependencias del patrón Repository como servicios `Scoped`:
    - `builder.Services.AddScoped<IPersonaRepository, PersonaRepository>();`
    - `builder.Services.AddScoped<IProfesionRepository, ProfesionRepository>();`
    - `builder.Services.AddScoped<IEstudioRepository, EstudioRepository>();`
    - `builder.Services.AddScoped<ITelefonoRepository, TelefonoRepository>();`
  - Configura Swagger Gen con título, versión, descripción académica, autores y categorización en etiquetas: `Personas`, `Profesiones`, `Estudios` y `Teléfonos`.
- **Configuración del pipeline HTTP:**
  - Habilita `UseSwagger()` y `UseSwaggerUI()` tanto en desarrollo como en producción para facilitar la demostración de endpoints.
  - Habilita `UseStaticFiles()` para servir estilos CSS y scripts.
  - Configura `UseRouting()`, `UseAuthorization()`, y mapea los controladores de API (`MapControllers()`) junto con la ruta por defecto de MVC (`{controller=Home}/{action=Index}/{id?}`).

---

## 5. Capa de Controladores (`Controllers/`)

La arquitectura divide los controladores en dos grupos:

### Controladores Web MVC (`Controllers/*.cs`)
Manejan las solicitudes generadas por el navegador web, interactúan con los repositorios y devuelven vistas Razor con HTML generado en el servidor.
- **`HomeController.cs`:**
  - `Index()`: Muestra el tablero de bienvenida.
  - `Error()`: Procesa y visualiza incidencias no controladas mediante `ErrorViewModel`.
- **`PersonasController.cs`:**
  - Gestiona el flujo CRUD: `Index` (listado con relaciones), `Details` (datos de la persona, sus teléfonos y estudios asociados), `Create` (formulario GET y recepción POST con validación), `Edit` (modificación de datos) y `Delete` (confirmación y borrado).
  - Utiliza `TempData["SuccessMessage"]` y `TempData["ErrorMessage"]` para retroalimentación al usuario.
- **`ProfesionesController.cs`:**
  - Gestiona el CRUD completo de profesiones.
- **`EstudiosController.cs`:**
  - Gestiona el CRUD de estudios asociados.
  - Inyecta adicionalmente `IPersonaRepository` y `IProfesionRepository` en el constructor para poblar listas desplegables `SelectList` en las acciones `Create` y `Edit`.
  - Maneja la clave primaria compuesta mediante dos parámetros de ruta: `(int ccPer, int idProf)`.
- **`TelefonosController.cs`:**
  - Gestiona el CRUD de números telefónicos.
  - Inyecta `IPersonaRepository` para asociar cada número a una persona válida del sistema.

### Controladores RESTful (`Controllers/Api/*.cs`)
Controladores especializados en comunicación entre sistemas, clientes móviles o frontend desacoplado. Devuelven exclusivamente respuestas en formato JSON (`application/json`) con códigos de estado HTTP estandarizados y están documentados mediante Swagger OpenAPI 3.

- **`PersonasApiController.cs`:**
  - Ruta base: `/api/personas`
  - `GET /api/personas`: Retorna lista de `PersonaDto` (HTTP 200).
  - `GET /api/personas/{cc}`: Retorna una persona por cédula o HTTP 404 si no existe.
  - `POST /api/personas`: Crea una nueva persona a partir de un `PersonaDto`. Valida el modelo y unicidad de la cédula. Retorna HTTP 201 (`CreatedAtAction`) con encabezado `Location`.
  - `PUT /api/personas/{cc}`: Actualiza los campos de una persona existente. Valida coincidencia entre la URL y el cuerpo. Retorna HTTP 204 (`NoContent`) o HTTP 404.
  - `DELETE /api/personas/{cc}`: Elimina la persona y activa el borrado en cascada en la base de datos. Retorna HTTP 204 o HTTP 404.
- **`ProfesionesApiController.cs`:**
  - Ruta base: `/api/profesiones`
  - Implementa endpoints GET, GET por ID, POST, PUT y DELETE para `ProfesionDto`.
- **`EstudiosApiController.cs`:**
  - Ruta base: `/api/estudios`
  - Manejo de endpoints para la relación asociativa utilizando claves compuestas en la ruta: `/api/estudios/{ccPer}/{idProf}`.
- **`TelefonosApiController.cs`:**
  - Ruta base: `/api/telefonos`
  - CRUD REST para números de teléfono identificados por su clave alfanumérica: `/api/telefonos/{numero}`.

---

## 6. Capa de Modelos y Datos (`Models/`)

### 6.1. Subdirectorio `Models/DTOs/` (`Dtos.cs`)
Define objetos planos de transferencia de datos para la API REST:
- **`PersonaDto`:** Representa los atributos de la persona (`Cc`, `Nombre`, `Apellido`, `Genero`, `Edad`).
- **`ProfesionDto`:** Representa la profesión (`Id`, `Nom`, `Des`).
- **`EstudioDto`:** Representa el estudio (`IdProf`, `CcPer`, `Fecha`, `Univer`).
- **`TelefonoDto`:** Representa el teléfono (`Num`, `Oper`, `Duenio`).
- **Métodos de Extensión:**
  - Contiene extensiones estáticas como `ToDto()` y `ToEntity()` que permiten la conversión bidireccional limpia entre entidades de Entity Framework y DTOs, evitando problemas de recursión infinita en la serialización JSON causada por propiedades de navegación bidireccionales.

### 6.2. Subdirectorio `Models/Entities/` (Entidades del ORM)
- **`PersonaDbContext.cs`:**
  - Hereda de `Microsoft.EntityFrameworkCore.DbContext`.
  - Expone colecciones `DbSet<Persona>`, `DbSet<Profesion>`, `DbSet<Estudio>` y `DbSet<Telefono>`.
  - En `OnModelCreating`, configura con Fluent API las restricciones de tablas, tipos de columna, claves compuestas (`HasKey(e => new { e.IdProf, e.CcPer })`) y relaciones foráneas con `OnDelete(DeleteBehavior.Cascade)`.
- **`Persona.cs`:**
  - Entidad de dominio correspondiente a la tabla `persona`.
  - Contiene propiedades escalares y colecciones de navegación virtual: `ICollection<Estudio> Estudios` e `ICollection<Telefono> Telefonos`.
- **`Profesion.cs`:**
  - Entidad de dominio correspondiente a la tabla `profesion`.
  - Contiene propiedad de navegación virtual: `ICollection<Estudio> Estudios`.
- **`Estudio.cs`:**
  - Entidad correspondiente a la tabla `estudios`.
  - Contiene claves foráneas `IdProf` y `CcPer`, y propiedades de navegación hacia `Profesion IdProfNavigation` y `Persona CcPerNavigation`.
- **`Telefono.cs`:**
  - Entidad correspondiente a la tabla `telefono`.
  - Contiene clave primaria `Num` y propiedad de navegación hacia `Persona DuenioNavigation`.
- **`Metadata.cs`:**
  - Utiliza clases parciales de C# y `[ModelMetadataType]` para enriquecer las entidades con reglas de validación declarativas de `System.ComponentModel.DataAnnotations` (`[Required]`, `[Range]`, `[RegularExpression]`, `[Display]`), garantizando validación consistente sin alterar el código scaffolded.

### 6.3. Subdirectorio `Models/Interfaces/` (Contratos DAO / Repository)
Abstraen las operaciones de persistencia del motor de base de datos concreto:
- **`IPersonaRepository.cs`:**
  - `Task<List<Persona>> GetAllAsync();`
  - `Task<Persona?> GetByIdAsync(int cc);`
  - `Task<Persona> CreateAsync(Persona persona);`
  - `Task<bool> UpdateAsync(Persona persona);`
  - `Task<bool> DeleteAsync(int cc);`
  - `Task<bool> ExistsAsync(int cc);`
- **`IProfesionRepository.cs`:** Contrato análogo para la entidad `Profesion`.
- **`IEstudioRepository.cs`:** Contrato para la entidad `Estudio`, adaptado a la clave primaria compuesta (`int ccPer, int idProf`).
- **`ITelefonoRepository.cs`:** Contrato para la entidad `Telefono`, con clave alfanumérica (`string num`).

### 6.4. Subdirectorio `Models/Repositories/` (Implementación DAO con EF Core)
- **`PersonaRepository.cs`:**
  - Implementa `IPersonaRepository`.
  - Aplica `AsNoTracking()` en consultas de solo lectura (`GetAllAsync`, `GetByIdAsync`) para maximizar el rendimiento.
  - Utiliza `Include(p => p.Telefonos)` e `Include(p => p.Estudios).ThenInclude(e => e.IdProfNavigation)` para carga diligente (eager loading) de entidades hijas.
  - En operaciones de mutación (`CreateAsync`, `UpdateAsync`, `DeleteAsync`), interactúa directamente con el `DbSet<Persona>` y persiste con `SaveChangesAsync()`.
- **`ProfesionRepository.cs`:** Implementación concreta para `profesion`.
- **`EstudioRepository.cs`:** Implementación concreta para `estudios`.
- **`TelefonoRepository.cs`:** Implementación concreta para `telefono`.

---

## 7. Capa de Vistas (`Views/`)

Las vistas están construidas utilizando el motor de renderizado **Razor** (`.cshtml`):

- **`Views/_ViewImports.cshtml`:** Importa los espacios de nombres del proyecto y habilita los Tag Helpers de ASP.NET Core (`asp-for`, `asp-action`, `asp-controller`, `asp-validation-for`).
- **`Views/_ViewStart.cshtml`:** Especifica `_Layout.cshtml` como la estructura maestra compartida.
- **`Views/Shared/_Layout.cshtml`:** Define el esqueleto HTML5, cabecera de metadatos, barra de navegación superior (Bootstrap) con enlaces directos a Home, Personas, Profesiones, Estudios, Teléfonos y Swagger UI, y la sección de scripts.
- **`Views/Shared/_ValidationScriptsPartial.cshtml`:** Carga las bibliotecas cliente de jQuery Validate para validación inmediata en el navegador sin recargar la página.
- **`Views/Shared/Error.cshtml`:** Presenta información amigable al usuario cuando ocurre un error de ejecución, incluyendo el identificador de solicitud (`RequestId`).
- **`Views/Home/Index.cshtml`:** Tablero interactivo con tarjetas de navegación hacia cada módulo y accesos a la documentación OpenAPI.
- **Directorios de entidad (`Views/Personas/`, `Views/Profesiones/`, `Views/Estudios/`, `Views/Telefonos/`):**
  - **`Index.cshtml`:** Tabla responsiva con listado de registros, alertas de éxito/error de `TempData`, y botones de acción rápida.
  - **`Create.cshtml`:** Formulario de registro con validaciones visuales.
  - **`Edit.cshtml`:** Formulario de edición con clave primaria de solo lectura.
  - **`Details.cshtml`:** Ficha técnica con atributos detallados y tablas embebidas de registros relacionados (por ejemplo, teléfonos asociados a la persona).
  - **`Delete.cshtml`:** Pantalla de confirmación con advertencia de borrado en cascada.
  - **`_Form.cshtml`:** Vista parcial que encapsula los campos de entrada comunes para evitar duplicación de código entre las vistas `Create` y `Edit`.

---

## 8. Directorio de Pruebas (`pruebas/`)

### `pruebas/prueba-humo.ps1`
Script de automatización en PowerShell que valida la salud integral de la plataforma:
- Realiza **89 pruebas unitarias y de integración end-to-end**.
- Evalúa códigos de respuesta HTTP (200, 201, 204, 400, 404).
- Verifica la correcta entrega de encabezados `Content-Type: application/json` y `Location`.
- Valida la carga y renderizado HTML de todas las vistas web Razor.
- Ejecuta el ciclo de vida CRUD completo para cada una de las 4 entidades mediante la API REST.
- Valida el borrado en cascada: comprueba que al eliminar una persona, sus teléfonos y registros académicos asociados desaparezcan automáticamente de la base de datos.
- Genera un reporte final con contador de pruebas exitosas y fallidas.
