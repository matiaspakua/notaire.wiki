# 04_MD - Modelo de Datos

## Descripción General

El modelo de datos define la estructura de la base de datos PostgreSQL 16, incluyendo 27 tablas relacionadas con todas las operaciones de la escribanía.

## Documentación Disponible

### Diccionario de Datos

- **Diccionario-de-Datos.md** — Documentación completa de todas las tablas y campos
  - Ubicación: [`04_MD-Modelo-de-Datos/Diccionario-de-Datos.md`](./04_MD-Modelo-de-Datos/Diccionario-de-Datos.md)
  - Contiene: Descripción de 25 entidades, campos, tipos de datos, restricciones

### Diagramas Entidad-Relación (ERD)

#### Diagrama Actualizado (PlantUML + SVG)

1. **ERD-Escribania-Actualizado.puml** — Fuente PlantUML actual
   - Ubicación: [`04_MD-Modelo-de-Datos/ERD-Escribania-Actualizado.puml`](./04_MD-Modelo-de-Datos/ERD-Escribania-Actualizado.puml)
   - Formato: PlantUML (editable, renderizable en plantuml.com)

2. **ERD-Escribania-Nuevo.svg** — Diagrama renderizado en SVG
   - Ubicación: [`04_MD-Modelo-de-Datos/ERD-Escribania-Nuevo.svg`](./04_MD-Modelo-de-Datos/ERD-Escribania-Nuevo.svg)
   - Renderizado en: GitHub Wiki (view directo)

#### Diagrama Original

- **ERD-Escribania.puml** — ERD original
  - Ubicación: [`04_MD-Modelo-de-Datos/ERD-Escribania.puml`](./04_MD-Modelo-de-Datos/ERD-Escribania.puml)

### Diagramas de Compensación (DFD)

- **Diagrama-Compensacion.puml** — Fuente PlantUML
  - Ubicación: [`04_MD-Modelo-de-Datos/Diagrama-Compensacion.puml`](./04_MD-Modelo-de-Datos/Diagrama-Compensacion.puml)
  
- **Diagrama-Compensacion-Nuevo.svg** — Versión renderizada
  - Ubicación: [`04_MD-Modelo-de-Datos/Diagrama-Compensacion-Nuevo.svg`](./04_MD-Modelo-de-Datos/Diagrama-Compensacion-Nuevo.svg)

### Modelo Relacional

- **Modelo-Relacional-Entidades.csv** — Listado de entidades en formato CSV
  - Ubicación: [`04_MD-Modelo-de-Datos/Modelo-Relacional-Entidades.csv`](./04_MD-Modelo-de-Datos/Modelo-Relacional-Entidades.csv)

## Archivos Adicionales (en repo principal)

Para acceso a formatos adicionales (Visio, Excel, PDF), consultar:
- **Diccionario de Datos.doc** — Versión Word original
- **Modelo Relacional Escribania.xls** — Hoja de cálculo con estructura
- **ERD escribania_NUEVO.vsd** — Diagrama Visio
- **Diagrama de Compensacion-NUEVO.vsd** — DFD en Visio

Ubicación: [`docs/business/04 _MD - Modelo de Datos/`](https://github.com/matiaspakua/notaire/tree/main/docs/business/04%20_MD%20-%20Modelo%20de%20Datos)

## Entidades Principales (27)

| Categoría | Entidades |
|-----------|-----------|
| **Personas** | Personas, Tipos de Identificación, Usuarios |
| **Clientes** | Clientes (relación con Personas) |
| **Trámites** | Trámites, Tipos de Trámite, Estados de Gestión, Gestiones de Escrituras |
| **Documentos** | Documentos, Tipos de Documento, Documentos Presentados |
| **Folios** | Folios, Tipos de Folio, Folios-Copias |
| **Escrituras** | Escrituras, Testimonios, Movimientos de Testimonio |
| **Finanzas** | Presupuestos, Plantilla de Presupuestos, Pagos, Conceptos, Items |
| **Operaciones** | Inmuebles, Copias, Suplencias, Historial, Inscripciones, Registro de Auditoría |

## Notas de Migración

- **Base de Datos Original:** MySQL 5.7
- **Base de Datos Actual:** PostgreSQL 16 (Docker)
- **ORM:** Hibernate con Spring Data JPA
- **DDL Management:** `ddl-auto=update` en desarrollo, `none` en Docker
- **Pool de Conexiones:** HikariCP

Consultar [[Development-Setup|Development Setup]] para instrucciones de inicializar la base de datos.
