# Wiki de personapi-dotnet

Bienvenido a la documentación oficial y centralizada de **personapi-dotnet**, implementación de un monolito con patrones arquitecturales **MVC** (Model-View-Controller) y **DAO** (Data Access Object) desarrollado en **.NET 10 LTS** y **Microsoft SQL Server 2025 Express** con orquestación completa en **Docker Compose**.

---

## Integrantes del Proyecto (Grupo 3)
* **Katherine Sofía Bravo Herrera**
* **Daniel Avila Medina**
* **Juan Sebastián Alvarez**

---

## Inicio Rápido con Docker

No se requiere instalar SDKs ni motores de base de datos en la máquina local. Con Docker Desktop activo:

```bash
# 1. Clonar el repositorio
git clone https://github.com/KatheBravo/personapi-dotnet.git
cd personapi-dotnet

# 2. Levantar los tres contenedores (SQL Server + db-init + app)
docker compose up -d --build

# 3. Acceder en el navegador
# Vistas Web: http://localhost:8080
# Swagger UI: http://localhost:8080/swagger
```

---

## Estructura de la Documentación

Esta wiki está organizada en las siguientes secciones especializadas:

1. **[Arquitectura C4](Arquitectura-C4):** Desglose en 4 niveles (Contexto, Contenedores, Componentes y Código) más el diagrama de despliegue, con diagramas PNG en alta resolución.
2. **[Diagramas de Secuencia CRUD](Diagramas-de-Secuencia-CRUD):** Modelado temporal UML detallado de las operaciones de Creación (CREATE), Lectura (READ), Actualización (UPDATE) y Eliminación (DELETE con borrado en cascada), con diagramas PNG de alta resolución.
3. **[Documentación Técnica del Código](Documentacion-Tecnica-del-Codigo):** Análisis exhaustivo de cada carpeta, módulo y archivo del proyecto (Controllers, Api, Models, Repositories, Interfaces, Entities, DTOs, Views, Dockerfile y Program.cs).
4. **[Modelo de Datos (ER)](Modelo-de-Datos):** Diagrama relacional de las tablas `persona`, `profesion`, `estudios` y `telefono`, análisis de restricciones de integridad y equivalencias MySQL vs SQL Server.
5. **[Guía de Despliegue con Docker](Guia-de-Despliegue-Docker):** Configuración de `docker-compose.yml`, healthchecks de base de datos, inicialización con `db-init` y comandos operativos.
6. **[API REST y Swagger](API-REST-y-Swagger):** Documentación interactiva OpenAPI 3, catálogo de endpoints, tablas de códigos HTTP y ejemplos de peticiones `curl`.
7. **[Pruebas de Calidad](Pruebas-de-Calidad):** Suite automatizada de 89 pruebas de humo (`prueba-humo.ps1`) para API y vistas.
8. **[Informe del Laboratorio](Informe-del-Laboratorio):** Documento formal académico (Portada, Marco conceptual, Diseño, Procedimiento, Conclusiones y Referencias).

---

## Stack Tecnológico

| Componente | Tecnología | Motivo de Selección |
|---|---|---|
| **Lenguaje / Framework** | C# 14 · .NET 10 LTS | Soporte a largo plazo (LTS) hasta noviembre de 2028 |
| **Acceso a Datos** | EF Core 10 | Mapeo relacional objeto (ORM) database-first |
| **Base de Datos** | SQL Server 2025 Express | Motor relacional robusto con soporte nativo en EF Core |
| **Documentación API** | Swashbuckle 10 | Generación dinámica de OpenAPI 3.0 y Swagger UI |
| **Contenedores** | Docker Compose v2 | Despliegue reproducible e independiente del host |
