# Documentación de Negocio

## Índice General

La documentación de negocio del proyecto Notaire está organizada en 10 secciones siguiendo el flujo del ciclo de vida de desarrollo de software:

| # | Sección | Enlace | Descripción |
|---|---------|--------|-------------|
| 00 | Cronograma | [[00_Cronograma_Proyecto\|📅 Cronograma del Proyecto]] | Planificación, cronograma, hitos |
| 01 | Requerimientos | [[01_RF-Requerimientos-Funcionales\|📋 Requerimientos Funcionales]] | SRS, relevamiento, especificación |
| 02 | Actores | [[02_IA-Identificacion-de-Actores\|👥 Identificación de Actores]] | Roles del sistema (5 actores) |
| 03 | Casos de Uso | [[03_CU-Casos-de-Uso\|📖 Casos de Uso]] | 68 use cases organizados por dominio |
| 04 | Datos | [[04_MD-Modelo-de-Datos\|🗄️ Modelo de Datos]] | ERD, diccionario, 27 entidades |
| 05 | Progreso | [[05_PS-Progreso-Sistema\|📊 Progreso del Sistema]] | Tracking de desarrollo, CSVs |
| 06 | Manuales | [[06_Manuales-del-producto\|📘 Manuales del Producto]] | Manuales sistema/usuario, diagramas |
| 07 | EA | [[07_EA-Proyecto-Enterprise-Architect\|🏗️ Enterprise Architect]] | Proyecto UML, modelos |
| 08 | Aplicación | [[08_Aplicacion\|💾 Aplicación Legada]] | JAR, SQL dumps, reportes |
| 09 | Plantillas | [[09_templates\|📝 Plantillas]] | GitHub issue templates, labels |

---

## 00 Cronograma del Proyecto

[[00_Cronograma_Proyecto]]

Documentos de planificación:
- Cronograma Excel con timeline
- Diagrama de Gantt con dependencias

---

## 01 Requerimientos Funcionales

[[01_RF-Requerimientos-Funcionales]]

Archivos:
- **RS - Relevamiento del Sistema** — Domain analysis document
- **SRS - Especificación de Requerimientos** — Formal requirements specification
- **requerimientos.csv** — Mapping de requerimientos a GitHub issues

### Categorías de Requerimientos

- **RF-01 a RF-67**: Requerimientos funcionales originales (7 grupos)
- **RF-68 a RF-95**: Requerimientos adicionales identificados en el levantamiento
- **RNF-01 a RNF-25**: Requerimientos no funcionales (performance, seguridad, interfaz)

---

## 02 Identificación de Actores

[[02_IA-Identificacion-de-Actores]]

Identifica 5 actores principales:
1. **Persona** — Visitante con datos mínimos
2. **Cliente** — Persona con historial de trámites
3. **Escribano** — Administra trámites y firma documentos
4. **Recepcionista** — Genera presupuestos y gestiona ABM
5. **Gestor** — Inicia y controla trámites

---

## 03 Casos de Uso

[[03_CU-Casos-de-Uso]]

**68 casos de uso** organizados en 7 dominios funcionales:
- Presupuestos (6)
- Gestiones y Trámites (16)
- Personas y Clientes (7)
- Usuarios y Administración (4)
- Documentos y Protocolos (18)
- Folios y Conceptos (10)
- Reportes y Otros (7)

Cada caso incluye: actores, flujo de eventos, excepciones, GitHub issue.

---

## 04 Modelo de Datos

[[04_MD-Modelo-de-Datos]]

Contiene:
- **Diccionario de Datos** — Documentación de 27 entidades
- **Diagramas ER** — PlantUML + SVG
- **Diagrama de Compensación** — Data flow diagram
- **Modelo Relacional** — CSV y formatos Visio/XLS

---

## 05 Progreso del Sistema

[[05_PS-Progreso-Sistema]]

Artefactos de seguimiento:
- **Progreso Documentación** — Estado de docs
- **Progreso Issues** — Mapping con GitHub issues
- **Progreso Mejoras** — Solicitudes de mejora
- **Progreso Pantallas** — Formularios migrados (95%)
- **Tareas Migración** — Controllers/Services/Repos refactorizados

---

## 06 Manuales del Producto

[[06_Manuales-del-producto]]

Incluye:
- **Manual de Sistema** — Arquitectura, diagramas, interfaces
- **Manual de Usuario** — Guía de uso, capturas de pantalla
- **29 imágenes/diagramas** — Casos de uso, clases, estados

**Nota:** Documentación de 2012 (proyecto universitario). Consultar [[Refactoring-Plan]] para arquitectura actual.

---

## 07 Enterprise Architect

[[07_EA-Proyecto-Enterprise-Architect]]

- **Notaire.eap** — Proyecto UML completo (Sparx EA)
- Contiene: Diagramas, especificaciones, relaciones

---

## 08 Aplicación Legada

[[08_Aplicacion]]

Artefactos de la aplicación monolítica original:
- **notaire.jar** — Ejecutable Java Swing
- **SQL dumps** — Schema + datos iniciales
- **JasperReports** — 6 reportes compilados

---

## 09 Plantillas

[[09_templates]]

- **GitHub Issue Templates** — Bug, enhancement, documentation, question, wontfix
- **Labels** — Categorización de issues por tipo, área, estado, prioridad

---

## Relación entre Secciones

```
00_Cronograma
    ↓
01_RF (Requerimientos) ← → 02_IA (Actores)
    ↓
03_CU (Casos de Uso) ← → 04_MD (Datos)
    ↓
05_PS (Progreso) ← → 06_Manuales
    ↓
07_EA (UML) ← → 08_Aplicacion (Legacy)
    ↓
09_Templates (Governance)
```

---

## Recursos Relacionados

- [[Refactoring-Plan]] — Plan de migración a microservicios
- [GitHub Issues](https://github.com/matiaspakua/notaire/issues) — Tracking centralizado
- [Repositorio Principal](https://github.com/matiaspakua/notaire) — Código fuente
