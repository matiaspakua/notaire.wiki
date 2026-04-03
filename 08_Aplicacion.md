# 08_Aplicación Legada

## Artefactos de la Aplicación Original

Esta sección contiene los artefactos y componentes de la aplicación monolítica original (Java Swing + MySQL), que han sido refactorizados hacia una arquitectura de microservicios.

### Aplicación Compilada (JAR)

- **notaire.jar** — Ejecutable JAR de la aplicación monolítica original
  - Ubicación: [`docs/business/08_Aplicacion/Notaire/Ejecutable/notaire.jar`](https://github.com/matiaspakua/notaire/blob/main/docs/business/08_Aplicacion/Notaire/Ejecutable/notaire.jar)
  - Ejecución: `java -jar notaire.jar` (desde la carpeta `dist/`)
  - **Nota:** Esta es la aplicación legada. Para el desarrollo actual, ver [[Development-Setup|Development Setup]]

### Base de Datos

1. **BDD Limpia** — Schema sin datos
   - Ubicación: [`docs/business/08_Aplicacion/Notaire/BBDD/BDD Limpia/notaire.sql`](https://github.com/matiaspakua/notaire/blob/main/docs/business/08_Aplicacion/Notaire/BBDD/BDD%20Limpia/notaire.sql)
   - Contiene: Estructura de 27 tablas MySQL

2. **BDD Datos Básicos** — Schema con datos iniciales
   - Ubicación: [`docs/business/08_Aplicacion/Notaire/BBDD/BDD Datos Basicos/notaire.sql`](https://github.com/matiaspakua/notaire/blob/main/docs/business/08_Aplicacion/Notaire/BBDD/BDD%20Datos%20Basicos/notaire.sql)
   - Contiene: Schema + datos de ejemplo

### Reportes (JasperReports)

6 reportes compilados en formato `.jasper` disponibles:
- Consulta de Deudas
- Próximos Vencimientos de Documentos
- Historial de Trámites
- Listado de Documentos por Trámite
- Presupuesto Inmuebles
- Presupuesto No-Inmuebles

Ubicación: [`docs/business/08_Aplicacion/Notaire/reportes/`](https://github.com/matiaspakua/notaire/tree/main/docs/business/08_Aplicacion/Notaire/reportes)

## Migración Actual

Para la versión moderna del sistema, consultar:
- [[Refactoring-Plan|Plan de Refactoring]] — roadmap de migración
- [[Development-Setup|Development Setup]] — cómo ejecutar la nueva arquitectura
- [Repositorio Principal](https://github.com/matiaspakua/notaire) — código fuente actual
