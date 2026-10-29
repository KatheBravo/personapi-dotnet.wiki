# Informe Académico del Laboratorio

---

## Portada

- **Asignatura:** Arquitectura de Software
- **Práctica:** Laboratorio 1 — Implementación de Monolito con patrón MVC y DAO
- **Plataforma:** .NET 10 LTS · ASP.NET Core MVC & Web API · Entity Framework Core 10 · SQL Server 2025 Express · Docker
- **Integrantes (Grupo 3):**
  - Katherine Sofía Bravo Herrera
  - Daniel Avila Medina
  - Juan Sebastián Alvarez
- **Repositorio:** [https://github.com/KatheBravo/personapi-dotnet](https://github.com/KatheBravo/personapi-dotnet)
- **TAG de Entrega:** `v1.1`
- **Fecha:** Octubre 2026

---

## 1. Marco Conceptual

### 1.1 Arquitectura Monolítica
Una arquitectura monolítica agrupa todos los componentes del sistema (presentación, lógica y acceso a datos) en una sola unidad ejecutable, reduciendo la complejidad de red y facilitando pruebas continuas.

### 1.2 Patrón MVC (Model - View - Controller)
Separa la lógica de presentación (vistas Razor `.cshtml`), el control de flujo (controladores) y las estructuras de información (modelos de datos y metadatos).

### 1.3 Patrón DAO (Data Access Object)
Aísla la lógica de persistencia detrás de interfaces independientes (`IPersonaRepository`, etc.), permitiendo que las capas superiores operen sin conocer la base de datos subyacente.

### 1.4 Object-Relational Mapping (EF Core 10)
ORM oficial de Microsoft que traduce clases C# a tablas relacionales de SQL Server mediante el enfoque Database-First (`Scaffold-DbContext`) y consultas LINQ seguras contra inyección SQL.

### 1.5 REST y OpenAPI 3 (Swagger)
Servicios web basados en recursos y verbos HTTP estándar (`GET`, `POST`, `PUT`, `DELETE`), documentados con Swagger UI interactivo.

### 1.6 Docker Compose
Orquestación reproducible de contenedores (aplicación web, motor de base de datos e inicializador automatizado).

---

## 2. Diseño del Sistema

### Modelo Entidad - Relación
[[images/diagrama-er.png]]

### Arquitectura C4
- **Nivel 1 (Contexto):** [[images/c4-nivel1-contexto.png]]
- **Nivel 2 (Contenedores):** [[images/c4-nivel2-contenedores.png]]
- **Nivel 3 (Componentes):** [[images/c4-nivel3-componentes.png]]
- **Nivel 4 (Código / DAO):** [[images/c4-nivel4-codigo.png]]
- **Despliegue Docker:** [[images/c4-despliegue.png]]

---

## 3. Procedimiento Paso a Paso

1. **Definición DDL/DML:** Construcción de `db/DDL.sql` idempotente para SQL Server con integridad referencial (`ON DELETE CASCADE`) y `db/DML.sql` con datos base.
2. **Scaffold-DbContext:** Generación de entidades y contexto EF Core a partir de la base de datos y desacoplamiento de validaciones en `EntityMetadata.cs`.
3. **Capa DAO:** Implementación de interfaces asíncronas y repositorios con LINQ optimizado.
4. **Controladores Duales:** Controladores MVC para formularios web y controladores Web API para respuestas JSON con DTOs.
5. **Swagger OpenAPI 3:** Configuración de Swagger UI con comentarios XML, filtros y tiempos de respuesta.
6. **Dockerización:** Construcción multi-stage en `Dockerfile` y orquestación con healthchecks en `docker-compose.yml`.

---

## 4. Conclusiones y Lecciones Aprendidas

1. El patrón DAO desacopló con éxito la persistencia, permitiendo que tanto las vistas MVC como los controladores REST compartan la misma lógica de negocio sin duplicidades.
2. El uso de DTOs en la API eliminó por completo los problemas de referencias circulares en Entity Framework Core y evitó la vulnerabilidad de sobre-asignación (*over-posting*).
3. La estandarización en Docker garantizó un entorno idéntico para todos los evaluadores sin depender de versiones locales de .NET o SQL Server.

---

## 5. Referencias

1. Microsoft Docs. *ASP.NET Core MVC Overview*. https://learn.microsoft.com/aspnet/core/mvc/overview
2. Microsoft Docs. *Entity Framework Core Database-First*. https://learn.microsoft.com/ef/core/managing-schemas/scaffolding
3. Brown, Simon. *The C4 Model for Visualising Software Architecture*. https://c4model.com/
4. Fielding, Roy. *Architectural Styles and the Design of Network-based Software Architectures*. 2000.
