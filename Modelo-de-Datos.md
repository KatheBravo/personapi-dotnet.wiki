# Modelo de Datos (Base de Datos Relacional)

El modelo de datos gestiona el dominio de personas, profesiones, estudios académicos y líneas telefónicas.

---

## Diagrama Entidad - Relación (ER)

[[images/diagrama-er.png]]

---

## Descripción de Tablas

### 1. `persona`
Representa a los individuos en el sistema.
- `cc` (INT, PK): Cédula de ciudadanía. No autoincremental.
- `nombre` (VARCHAR(45), NOT NULL): Nombres.
- `apellido` (VARCHAR(45), NOT NULL): Apellidos.
- `genero` (CHAR(1), NOT NULL): Restricción `CHECK (genero IN ('M', 'F'))`.
- `edad` (INT, NULL): Restricción `CHECK (edad IS NULL OR edad BETWEEN 0 AND 150)`.

### 2. `profesion`
Catálogo de títulos y profesiones.
- `id` (INT, PK): Identificador numérico de la profesión.
- `nom` (VARCHAR(90), NOT NULL): Nombre de la profesión.
- `des` (VARCHAR(MAX), NULL): Descripción detallada.

### 3. `estudios`
Tabla intermedia que materializa la relación muchos a muchos entre personas y profesiones.
- `id_prof` (INT, PK, FK): Llave foránea hacia `profesion(id)` con `ON DELETE CASCADE`.
- `cc_per` (INT, PK, FK): Llave foránea hacia `persona(cc)` con `ON DELETE CASCADE`.
- `fecha` (DATE, NULL): Fecha de graduación (mapeada a `DateOnly` en .NET).
- `univer` (VARCHAR(50), NULL): Universidad o institución educativa.

### 4. `telefono`
Líneas telefónicas asignadas a una persona (relación uno a muchos).
- `num` (VARCHAR(15), PK): Número telefónico (soporta prefijos internacionales `+`).
- `oper` (VARCHAR(45), NOT NULL): Operador del servicio (Claro, Tigo, Movistar, etc.).
- `duenio` (INT, FK): Cédula del propietario referenciando a `persona(cc)` con `ON DELETE CASCADE`.

---

## Comparación y Equivalencias: MySQL vs SQL Server

El laboratorio original definía el modelo en MySQL Workbench (`persona_ddl_mysql.sql`). En este proyecto se adaptó fielmente a Microsoft SQL Server 2025:

| Tipo MySQL Original | Tipo Microsoft SQL Server | Justificación Técnica |
|---|---|---|
| `INT(6)`, `INT(15)` | `INT` | En SQL Server el tipo `INT` siempre es de 4 bytes; no usa el ancho de visualización de MySQL. |
| `TEXT` | `VARCHAR(MAX)` | El tipo `TEXT` está en desuso en SQL Server y no admite funciones modernas de texto. |
| `ENUM('M', 'F')` | `CHAR(1)` + `CHECK (genero IN ('M', 'F'))` | SQL Server no dispone de tipo primitivo `ENUM`; se modela con `CHAR(1)` y una restricción `CHECK` a nivel de tabla. |
| `DATE` | `DATE` | Coincidencia exacta de tipo fecha sin componente horario (soporte nativo para `DateOnly` de .NET). |
| `ON DELETE CASCADE` | `ON DELETE CASCADE` | Mantiene la integridad referencial borrando automáticamente estudios y teléfonos al eliminar una persona o profesión. |
