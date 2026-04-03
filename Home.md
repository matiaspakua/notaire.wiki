# Proceso de Desarrollo - Notaire

## Descripción General

Este proyecto es un sistema de gestión notarial que está siendo modernizado desde un monolito Java Swing hacia una arquitectura de microservicios con REST API.

## Arquitectura del Proyecto

```
notaire/
├── backend-api/        # Spring Boot REST API (Java 21)
├── frontend-swing/     # Swing GUI Client
├── notary-shared/      # DTOs y código común
└── docs/               # Documentación
```

## Stack Tecnológico

| Componente | Tecnología |
|------------|-----------|
| Backend | Spring Boot 3.x, Java 21 |
| Base de Datos | PostgreSQL 15 |
| ORM | Spring Data JPA |
| Frontend | Java Swing (legacy) |
| Contenedores | Docker |
| API Documentation | Swagger/OpenAPI |

---

## Documentación de Negocio

La documentación de negocio está organizada en las siguientes secciones:

| # | Sección | Descripción |
|---|---------|-------------|
| 00 | [Cronograma Proyecto](00_Cronograma_Proyecto) | Planification y cronograma del proyecto |
| 01 | [RF - Requerimientos Funcionales](01_RF-Requerimientos-Funcionales) | Especificación de requisitos del sistema |
| 02 | [IA - Identificación de Actores](02_IA-Identificacion-de-Actores) | Actores que interactúan con el sistema |
| 03 | [CU - Casos de Uso](03_CU-Casos-de-Uso) | Casos de uso del sistema |
| 04 | [MD - Modelo de Datos](04_MD-Modelo-de-Datos) | Modelo de datos y estructura de BD |
| 05 | [PS - Progreso Sistema](05_PS-Progreso-Sistema) | Seguimiento del desarrollo |
| 06 | [Manuales del Producto](06_Manuales-del-producto) | Manuales de usuario |
| 07 | [EA - Proyecto Enterprise Architect](07_EA-Proyecto-Enterprise-Architect) | Diagramas y modelos EA |
| 08 | [Aplicacion](08_Aplicacion) | Documentación de aplicación |
| 09 | [Templates](09_templates) | Plantillas del sistema |

### Requerimientos Funcionales (01_RF)

Los requisitos funcionales incluyen:
- Gestión de trámites
- Administración de clientes
- Administración de usuarios
- Generación de índices
- Generación de declaraciones juradas (DDJJ)
- Administración de tablas y plantillas
- Administración de folios y cuadernos
- Gestión de inscripciones

Ver: [01_RF - Requerimientos Funcionales](01_RF-Requerimientos-Funcionales)

---

## Flujo de Desarrollo

### 1. Configuración Inicial

```bash
# Clonar repositorio
git clone https://github.com/matiaspakua/notaire.git
cd notaire

# Iniciar ambiente
bash scripts/start.sh

# Compilar proyecto
mvn clean install
```

### 2. Desarrollo de Funcionalidades

1. **Requerimientos**: Issues en GitHub con label `requerimiento-funcional`
2. **Casos de Uso**: Especificaciones en [03_CU - Casos de Uso](03_CU-Casos-de-Uso)
3. **Implementación**: Desarrollo en módulos `backend-api/` y `frontend-swing/`
4. **Testing**: Tests unitarios e integración con JUnit 5

### 3. Refactoring del Monolito

Ver [Refactoring-Plan](Refactoring-Plan) para detalles completos.

### 4. Commits y Pull Requests

```bash
# Crear branch
git checkout -b feature/rf-XX-descripcion

# Commit (seguir convencional commits)
git commit -m "feat(backend): add new endpoint for RF-XX"

# Push y PR
git push -u origin feature/rf-XX-descripcion
```

## Comandos Útiles

```bash
# Compilar
mvn clean install

# Ejecutar tests
mvn test

# Ver cobertura
mvn jacoco:report

# Iniciar aplicación
bash scripts/start.sh
```

## Documentación de Desarrollo

Guías y referencias para desarrolladores:

| Documento | Descripción |
|-----------|-------------|
| [Development Setup](Development-Setup) | Configuración del ambiente de desarrollo |
| [Refactoring Plan](Refactoring-Plan) | Roadmap de migración monolito a microservicios |
| [Plan de Acción](PLAN) | Acciones pendientes y prioridades (Marzo 2026) |
| [Plan Técnico JPA](PLANO_REFACTORING) | Migración de JpaControllers a Spring Data JPA |
| [DevSecOps Pipeline](DevSecOps-Pipeline) | Documentación de CI/CD y seguridad |
| [Contributing](CONTRIBUTING) | Guía de contribución |
| [Security Policy](SECURITY) | Políticas y prácticas de seguridad |
| [Agent Sessions](Agent-Sessions) | Registro de sesiones de agentes IA |

## Recursos

- [Repositorio Principal](https://github.com/matiaspakua/notaire)
- [Issues / Requerimientos](https://github.com/matiaspakua/notaire/issues)
- [GitHub Actions](https://github.com/matiaspakua/notaire/actions)
- [Packages / Docker](https://github.com/matiaspakua/notaire/pkgs/container/notaire%2Fbackend)
- [Swagger API Docs](http://localhost:8080/swagger-ui.html) (requiere estar ejecutando)