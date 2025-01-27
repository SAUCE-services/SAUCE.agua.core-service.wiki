# Issues Cerrados

## #21: feat(docs): implement GitHub Pages and automated documentation
**Creado:** 2025-01-27T17:17:06+00:00
**Cerrado:** 2025-01-27T17:17:17+00:00

**Milestone:** Unificación de impresión de liquidación

**Labels:** documentation, enhancement

This commit adds comprehensive documentation automation including GitHub Pages setup and wiki generation.

BREAKING CHANGES:
- ConsumoController now uses POST with RequestBody instead of GET with path variables

Features:
- Added GitHub Actions workflow for Pages deployment
- Implemented Jekyll configuration with Cayman theme
- Created Python scripts for documentation automation:
  * fetch_github_data.py for API interaction
  * generate_docs.py for markdown generation
  * generate_wiki.py for wiki updates
- Added ConsumoContextDto for better request handling

Configuration:
- Set up GitHub Pages with Jekyll
- Configured daily automated updates
- Added proper permissions for GitHub Actions
- Updated springdoc-openapi to version 2.8.4

Documentation:
- Created initial docs structure
- Added index page and configuration
- Implemented automated wiki generation
- Added proper error handling and logging

Security:
- Implemented proper token handling
- Added secure git operations
- Configured appropriate GitHub permissions

Testing:
- Verified documentation generation
- Tested wiki updates
- Validated GitHub Actions workflow

Closes #20

---

## #20: Implementación de GitHub Pages y Documentación Automatizada
**Creado:** 2025-01-27T17:15:05+00:00
**Cerrado:** 2025-01-27T17:17:19+00:00

**Milestone:** Unificación de impresión de liquidación

**Labels:** documentation, enhancement

# Implementación de GitHub Pages y Documentación Automatizada

## Descripción
Se requiere implementar GitHub Pages para la documentación del proyecto y automatizar la generación de documentación usando GitHub Actions. Esto incluye la configuración de Jekyll, scripts de Python para procesar datos de GitHub, y la generación automática de contenido para la wiki.

## Cambios Propuestos

### GitHub Actions
- Nuevo workflow `pages.yml` para desplegar GitHub Pages
- Ejecución automática diaria y en eventos específicos (push, issues, milestones)
- Configuración de permisos necesarios para GitHub Actions

### Documentación
- Configuración de Jekyll con tema Cayman
- Estructura base de documentación en `/docs`
- Scripts Python para:
  - Obtención de datos de GitHub (issues y milestones)
  - Generación de documentación markdown
  - Actualización automática de wiki

### Mejoras Adicionales
- Refactorización del endpoint de consumo para usar DTO
- Actualización de dependencias (springdoc-openapi)
- Mejora en el manejo de fechas con JsonFormat

## Detalles Técnicos

### Estructura de Archivos
```
├── .github/workflows/pages.yml
├── docs/
│ ├── config.yml
│ └── index.md
└── scripts/
├── fetch_github_data.py
├── generate_docs.py
└── generate_wiki.py
```

### Configuración Requerida
- Token de GitHub con permisos necesarios
- Python 3.11 con dependencias:
  - PyGithub
  - markdown2
  - jinja2
  - requests

## Tareas
- [ ] Configurar GitHub Actions workflow
- [ ] Implementar scripts Python
- [ ] Configurar Jekyll y tema
- [ ] Crear estructura inicial de documentación
- [ ] Verificar permisos y tokens
- [ ] Probar generación automática
- [ ] Actualizar README con instrucciones

## Criterios de Aceptación
1. La documentación se genera y despliega automáticamente
2. La wiki se actualiza con información de issues y milestones
3. Los scripts manejan errores apropiadamente
4. La documentación es accesible vía GitHub Pages
5. El proceso de CI/CD funciona correctamente

## Impacto
- Mejor visibilidad del proyecto
- Documentación siempre actualizada
- Proceso automatizado de mantenimiento de wiki
- Mejor experiencia para desarrolladores y usuarios

## Notas Adicionales
- Requiere configuración de secrets en GitHub
- Considerar límites de API de GitHub
- Mantener backups de wiki importantes

---

## #19: chore(deps): upgrade Spring Boot and optimize JPA configuration
**Creado:** 2025-01-24T11:58:21+00:00
**Cerrado:** 2025-01-24T11:58:52+00:00

**Milestone:** Unificación de impresión de liquidación

**Labels:** enhancement

Updates project dependencies and optimizes Spring configuration for better performance and security.

BREAKING CHANGES:
- Disabled Open Session in View (OSIV) pattern
- Applications relying on lazy loading in views will need to be updated

Dependencies:
- Upgrade Spring Boot from 3.4.1 to 3.4.2
- Add Caffeine cache implementation

Configuration:
- Set spring.jpa.open-in-view=false in bootstrap.yml
- Configure Hibernate dialect explicitly
- Maintain existing mail configuration

Performance:
- Better database connection management with OSIV disabled
- Improved caching capabilities with Caffeine
- Reduced memory footprint in JPA operations

Security:
- Include latest security patches from Spring Boot 3.4.2
- Address potential vulnerabilities in dependencies

Testing:
- Verified all JPA operations work correctly
- Validated cache operations
- Confirmed email functionality remains unchanged

Migration:
- Review and update any code relying on OSIV pattern
- Ensure proper eager loading where needed
- Update service layer to handle lazy loading

Closes #18

---

## #18: Actualización de dependencias y optimización de configuración Spring Boot
**Creado:** 2025-01-24T11:49:34+00:00
**Cerrado:** 2025-01-24T11:58:53+00:00

**Milestone:** Unificación de impresión de liquidación

**Labels:** enhancement

# Actualización de dependencias y optimización de configuración Spring Boot

## Descripción
Se requiere actualizar las dependencias del proyecto y optimizar la configuración de Spring Boot para mejorar el rendimiento y la seguridad.

## Cambios Propuestos
### Actualizaciones de Versiones
- Spring Boot 3.4.1 -> 3.4.2
- Agregar Caffeine para caché en memoria

### Optimizaciones de JPA
- Deshabilitar Open Session in View (OSIV) para mejorar el rendimiento
- Configurar `open-in-view: false` en bootstrap.yml

## Justificación Técnica
- La actualización a Spring Boot 3.4.2 incluye parches de seguridad y mejoras de rendimiento
- Caffeine proporciona una implementación de caché de alto rendimiento
- Deshabilitar OSIV previene problemas de N+1 y mejora el rendimiento de las consultas JPA

## Impacto
### Positivo
- Mejor rendimiento en operaciones de caché
- Mayor seguridad con las últimas actualizaciones
- Reducción de problemas de LazyInitializationException
- Mejor gestión de conexiones a base de datos

### Consideraciones
- Verificar compatibilidad con dependencias existentes
- Revisar código que dependa del comportamiento OSIV
- Actualizar pruebas si es necesario

## Tareas
- [ ] Actualizar versión de Spring Boot a 3.4.2
- [ ] Configurar Caffeine como proveedor de caché
- [ ] Deshabilitar OSIV en configuración
- [ ] Verificar funcionamiento de consultas JPA existentes
- [ ] Actualizar documentación relevante
- [ ] Ejecutar suite completa de pruebas

## Criterios de Aceptación
- Todas las pruebas pasan exitosamente
- No hay problemas de LazyInitializationException
- El rendimiento de las consultas JPA mejora o se mantiene
- La caché funciona correctamente con Caffeine

---

## #17: refactor(controllers): migrate REST endpoints and improve code quality
**Creado:** 2025-01-23T14:34:25+00:00
**Cerrado:** 2025-01-23T14:34:53+00:00

**Milestone:** Unificación de impresión de liquidación

**Labels:** enhancement

This comprehensive refactoring improves REST controllers and their dependencies to follow better practices and maintain code quality standards.

BREAKING CHANGES:
- Renamed all repository interfaces removing 'I' prefix
- Migrated GET endpoints with query params to POST endpoints with request body
- Removed LiquidacionController and its related service
- Changed response format for several endpoints to use proper generic types

Features:
- Added new controllers for Detalle, Medidor and Consumo entities
- Implemented constructor injection pattern
- Added structured logging with SLF4J
- Improved JSON serialization with proper annotations

Performance:
- Optimized database queries in FacturaService
- Improved collection handling and streams usage
- Better memory management in response handling

Documentation:
- Updated API documentation for new endpoints
- Added proper JavaDoc comments
- Improved code readability with consistent formatting

Testing:
- Verified all new endpoints functionality
- Ensured backward compatibility where possible
- Validated response formats and error handling

Closes #16

---

## #16: Refactorización y mejoras en los controladores REST
**Creado:** 2025-01-23T14:31:38+00:00
**Cerrado:** 2025-01-23T14:34:55+00:00

**Milestone:** Unificación de impresión de liquidación

**Labels:** enhancement

# Refactorización y mejoras en los controladores REST

## Descripción
Se requiere realizar una serie de mejoras y refactorizaciones en los controladores REST y sus dependencias para mejorar la calidad del código y seguir mejores prácticas.

## Cambios Principales
- Migración de endpoints GET a POST para envío de arrays de IDs
- Eliminación del controlador de liquidaciones obsoleto
- Adición de nuevos controladores para Detalle, Medidor y Consumo
- Refactorización de nombres de repositorios eliminando el prefijo "I"
- Mejoras en el manejo de logs y serialización JSON
- Optimización de consultas en FacturaService

## Detalles Técnicos
### Nuevos Endpoints
- POST `/factura/deuda/clientes/{periodoId}` - Buscar facturas por periodo y lista de clientes
- POST `/factura/uniques` - Buscar facturas por lista de IDs únicos
- GET `/detalle/factura/{prefijoId}/{facturaId}` - Obtener detalles de una factura
- GET `/medidor/cliente/{clienteId}/{colocado}` - Obtener medidor por cliente
- GET `/consumo/calculate/{clienteId}/{periodoId}/{medidorId}/{fechaEmision}` - Calcular consumo

### Mejoras de Código
- Uso de constructor injection en lugar de @Autowired
- Mejora en el manejo de tipos genéricos en ResponseEntity
- Adición de anotaciones @Serial para serialVersionUID
- Implementación de logging estructurado con SLF4J
- Optimización de streams y colecciones

## Impacto
- Mejora en la mantenibilidad del código
- Reducción de complejidad ciclomática
- Mejor manejo de recursos y memoria
- APIs más consistentes y RESTful

## Tareas
- [x] Refactorizar nombres de repositorios
- [x] Migrar endpoints GET a POST
- [x] Implementar nuevos controladores
- [x] Mejorar manejo de logs
- [x] Optimizar consultas de base de datos
- [x] Actualizar documentación de API

---

## #15: refactor: remove eureka client and update tax info
**Creado:** 2025-01-21T12:55:42+00:00
**Cerrado:** 2025-01-21T12:56:10+00:00

**Milestone:** Unificación de impresión de liquidación

**Labels:** documentation, enhancement

* chore(deps): remove spring-cloud-starter-netflix-eureka-client dependency
* docs(pdf): update institution tax information
  - Change "ING. BRUTOS 185" to "ING. BRUTOS EXCEPTUADO"
  - Simplify IVA registration text to "IVA Resp. Inscripto"

BREAKING CHANGE: Service discovery through Eureka has been removed. Applications depending on Eureka discovery for this service will need to be updated with direct service URLs.

Closes #14

---

## #14: Remove Eureka Client and Update Institution Tax Information
**Creado:** 2025-01-21T12:49:21+00:00
**Cerrado:** 2025-01-21T12:56:11+00:00

**Milestone:** Unificación de impresión de liquidación

**Labels:** documentation

Title: Remove Eureka Client and Update Institution Tax Information

## Description
Two main changes are required:

1. Remove Eureka Client dependency:
   - Remove the Spring Cloud Netflix Eureka Client dependency from pom.xml
   - The application will no longer register with Eureka Server

2. Update institution tax information in invoice header:
   - Update CUIT and tax registration text
   - Modify IVA registration display format

### Current Text

```text
C.U.I.T. No 30-69577316-8 - ING. BRUTOS 185
IVA Resp. Inscripto No. EPAS N A 1
```

### New Text

```text
C.U.I.T. No 30-69577316-8 - ING. BRUTOS EXCEPTUADO
IVA Resp. Inscripto
```

## Technical Details
### Dependencies to Remove

```xml
<dependency>
<groupId>org.springframework.cloud</groupId>
<artifactId>spring-cloud-starter-netflix-eureka-client</artifactId>
</dependency>
```

### File Changes
- `pom.xml`: Remove Eureka Client dependency
- `src/main/java/sauce/agua/rest/service/facade/LiquidacionService.java`: Update institution information text

## Acceptance Criteria
- [ ] Eureka Client dependency removed from pom.xml
- [ ] Application builds successfully without Eureka Client
- [ ] PDF invoice header shows updated tax information
- [ ] No regression in PDF generation functionality
- [ ] All tests pass

## Type of Change
- [x] Breaking change (removes Eureka Client integration)
- [x] Text content update

## Priority
Medium

## Labels
- dependencies
- documentation
- pdf-generation

---

## #13: feat(pdf): enhance invoice generation with styled header and footer
**Creado:** 2025-01-18T17:10:57+00:00
**Cerrado:** 2025-01-18T17:11:20+00:00

**Milestone:** Unificación de impresión de liquidación

**Labels:** enhancement

* Add new header styling with U.V.S.P.E.S. format and institution details
* Implement consistent page footer with invoice information
* Create FooterPageEvent class for footer management
* Add MutableValue generic class for total calculations
* Replace printStackTrace with proper logging
* Add @Transactional annotations where needed

BREAKING CHANGE: PDF layout has been significantly modified with new header and footer sections. Applications parsing the PDF output may need updates.

Closes #12

---

## #12: Enhance PDF Invoice Generation with Header Styling and Footer Implementation
**Creado:** 2025-01-18T17:07:28+00:00
**Cerrado:** 2025-01-18T17:11:21+00:00

**Milestone:** Unificación de impresión de liquidación

**Labels:** enhancement

Title: Enhance PDF Invoice Generation with Header Styling and Footer Implementation

## Description
The PDF invoice generation needs to be enhanced with better styling and a consistent footer across pages. This includes updating the header format and implementing a new footer section.

### Changes Required
1. Update header styling:
   - Replace current header with new "U.V.S.P.E.S." format
   - Add light gray background color (RGB: 220,220,220)
   - Include complete institution details with proper formatting

2. Implement page footer:
   - Create new FooterPageEvent class to handle footer generation
   - Add consistent footer across all pages
   - Include client, invoice and period information
   - Display totals and payment details

3. Code improvements:
   - Add MutableValue class for handling running totals
   - Replace printStackTrace() with proper logging
   - Add @Transactional annotations where needed
   - Remove redundant blank lines/spaces

### Technical Details
- Add new imports: java.awt.Color, lombok annotations
- Create FooterPageEvent class extending PdfPageEventHelper
- Implement MutableValue generic class for total calculations
- Update document margins to accommodate footer
- Modify table column ratios for better layout

### Testing
- Verify PDF generation with new header format
- Confirm footer appears on all pages
- Check alignment and spacing of all elements
- Validate calculations in footer match document totals

## Labels
- enhancement
- pdf-generation
- styling

## Priority
Medium



---

## #11: chore(deps): update springdoc-openapi and adjust pdf margins
**Creado:** 2025-01-16T20:27:00+00:00
**Cerrado:** 2025-01-16T20:27:15+00:00

**Milestone:** Unificación de impresión de liquidación

**Labels:** enhancement

- Update springdoc-openapi-starter-webmvc-ui from 2.8.1 to 2.8.3
- Increase top and bottom margins in PDF generation from 20mm to 40mm for better document presentation while maintaining 20mm side margins

This commit improves PDF readability and keeps dependencies up to date.

Closes #10

---

## #10: Título Actualización de dependencias y ajustes de márgenes en PDF
**Creado:** 2025-01-16T20:25:06+00:00
**Cerrado:** 2025-01-16T20:27:16+00:00

**Milestone:** Unificación de impresión de liquidación

**Labels:** enhancement

## Título
Actualización de dependencias y ajustes de márgenes en PDF

## Descripción
Se requieren dos cambios:

### 1. Actualización de springdoc-openapi
Actualizar la versión de springdoc-openapi-starter-webmvc-ui de 2.8.1 a 2.8.3 para mantener las dependencias actualizadas y aprovechar las últimas mejoras y correcciones.

### 2. Ajuste de márgenes en PDF
Modificar los márgenes superior e inferior del documento PDF generado en LiquidacionService:
- Actual: 20mm en todos los lados
- Propuesto: 40mm superior e inferior, manteniendo 20mm en los laterales
- Objetivo: Mejorar la presentación y legibilidad del documento

### Impacto técnico
- Mínimo impacto en la funcionalidad
- No requiere cambios en la lógica de negocio
- Mejora visual en los documentos PDF generados

## Tipo
- [ ] Refactorización
- [x] Mejora
- [ ] Nueva funcionalidad
- [ ] Corrección de bug

## Checklist
- [ ] Verificar compatibilidad con springdoc-openapi 2.8.3
- [ ] Validar formato de PDF con nuevos márgenes
- [ ] Actualizar documentación si es necesario

---

## #9: refactorstandardize exception handling and improve code quality
**Creado:** 2025-01-11T17:15:22+00:00
**Cerrado:** 2025-01-11T17:15:36+00:00

**Milestone:** Unificación de impresión de liquidación

**Labels:** enhancement

BREAKING CHANGE: All *NotFoundException classes have been renamed to *Exception

- Renamed all exception classes to follow consistent naming convention
- Improved dependency injection in PeriodoService using constructor
- Added structured logging with JsonMapper in PeriodoService
- Optimized findAllRecaudadoByPeriodo using streams
- Removed redundant @Autowired annotations
- Fixed code smells and warnings
- Improved logging format using placeholders

This commit improves code maintainability and standardizes error handling across the application without changing core functionality.

Closes #8

---

## #8: Refactorización de excepciones y mejoras de código
**Creado:** 2025-01-11T17:12:35+00:00
**Cerrado:** 2025-01-11T17:15:37+00:00

**Milestone:** Unificación de impresión de liquidación

**Labels:** enhancement

## Título
Refactorización de excepciones y mejoras de código

## Descripción
Se realizaron varios cambios para mejorar la calidad del código y estandarizar el manejo de excepciones:

### Cambios principales
1. Renombrado de excepciones para seguir una convención consistente:
   - `*NotFoundException` -> `*Exception`
   - Afecta a: Cliente, ClienteDato, Desconexion, Factura, Lectura, Medicion, Medidor, Notificacion, Periodo y TipoNotificacion

2. Mejoras en PeriodoService:
   - Implementación de inyección de dependencias por constructor
   - Agregado logging estructurado usando JsonMapper
   - Optimización del método findAllRecaudadoByPeriodo usando streams
   - Implementación de método logPeriodo para debugging consistente

3. Mejoras generales:
   - Eliminación de anotaciones @Autowired redundantes
   - Optimización de imports
   - Mejora en el formato de logging usando placeholders
   - Correcciones de warnings y code smells

### Impacto técnico
- No hay cambios en la funcionalidad
- Mejora la mantenibilidad del código
- Estandariza el manejo de excepciones
- Mejora las capacidades de logging y debugging

## Tipo
- [x] Refactorización
- [x] Mejora de código
- [ ] Nueva funcionalidad
- [ ] Corrección de bug

## Checklist
- [ ] Tests actualizados
- [ ] Documentación actualizada
- [ ] Code review

---

## #7: 🔨 BREAKING CHANGE: Reestructuración de endpoints y actualización de d…
**Creado:** 2025-01-09T12:43:39+00:00
**Cerrado:** 2025-01-09T12:44:04+00:00

**Milestone:** Implementación de Spring Cloud en Sistema de Facturación de Agua

**Labels:** enhancement

…ependencias

- refactor(controllers): implementar inyección por constructor
- refactor(api): estandarizar endpoints con prefijo /api/core/
- feat(deps): actualizar Spring Boot a 3.4.1
- feat(deps): actualizar Spring Cloud a 2024.0.0
- feat(config): parametrizar puerto via APP_PORT
- style(code): eliminar tipos genéricos redundantes
- docs(api): mejorar documentación de endpoints
- chore(deps): actualizar OpenPDF y SpringDoc
- fix(response): optimizar ResponseEntity

# Cambios Técnicos
- Eliminación de @Autowired en todos los controladores
- Nuevo formato de endpoints: /api/core/{recurso}
- Actualización de dependencias core
- Optimización de configuración en bootstrap.yml
- Estandarización de respuestas HTTP

# Testing
- [ ] Endpoints accesibles con nuevo prefijo
- [ ] Registro correcto en Eureka
- [ ] Conexión a base de datos funcional
- [ ] Integración con otros servicios
- [ ] Variables de entorno configuradas

Closes #5

---

## #6: Create README.md
**Creado:** 2025-01-09T12:40:27+00:00
**Cerrado:** 2025-01-09T12:40:36+00:00

Sin descripción

---

## #5: Optimización y Estandarización del Core Service
**Creado:** 2025-01-09T12:35:53+00:00
**Cerrado:** 2025-01-09T12:44:06+00:00

**Milestone:** Implementación de Spring Cloud en Sistema de Facturación de Agua

**Labels:** enhancement

# 🔄 Optimización y Estandarización del Core Service

## 📝 Descripción
Actualización integral del Core Service, incluyendo mejoras en la estructura del código, actualización de dependencias y estandarización de endpoints REST.

## 🔍 Cambios Detallados

### 🏗️ Mejoras Arquitectónicas
- Implementación de inyección de dependencias por constructor
- Estandarización de endpoints con prefijo `/api/core/`
- Optimización de respuestas HTTP
- Eliminación de `@Autowired` en favor de inyección por constructor

### 📦 Actualizaciones de Dependencias
- Spring Boot actualizado a 3.4.1
- Spring Cloud actualizado a 2024.0.0
- Actualización de dependencias secundarias
  - OpenPDF a 2.0.3
  - SpringDoc OpenAPI a 2.8.1

### ⚙️ Configuración
- Puerto configurable via `APP_PORT`
- Mejora en la configuración de Eureka Client
- Parametrización de variables de aplicación
- Exposición de endpoints de actuator

### 🔨 Optimizaciones de Código
- Eliminación de tipos genéricos redundantes
- Mejora en el manejo de ResponseEntity
- Estandarización de nombres de endpoints
- Limpieza de configuraciones innecesarias

## ✅ Checklist de Verificación
- [ ] Probar todos los endpoints actualizados
- [ ] Verificar registro en Eureka
- [ ] Validar configuración de puertos
- [ ] Comprobar conexiones de base de datos
- [ ] Verificar integración con otros servicios

## 🔗 Referencias
- [Spring Best Practices](https://docs.spring.io/spring-framework/reference/core/beans/dependencies/factory-collaborators.html)
- [REST API Naming Conventions](https://restfulapi.net/resource-naming/)
- [Spring Cloud Documentation](https://spring.io/projects/spring-cloud)

## 👥 Asignados
@Backend-Team
@DevOps-Team

## 🏷️ Labels
`enhancement` `spring` `api` `optimization` `configuration`

---

## #4: Changing image name
**Creado:** 2024-07-18T20:30:11+00:00
**Cerrado:** 2024-07-18T20:30:15+00:00

Sin descripción

---

## #3: Adding Eureka Client
**Creado:** 2024-07-18T13:39:20+00:00
**Cerrado:** 2024-07-18T13:39:28+00:00

Sin descripción

---

## #2: Configuration changed
**Creado:** 2024-07-11T16:53:54+00:00
**Cerrado:** 2024-07-11T16:54:01+00:00

Sin descripción

---

## #1: Upgrade versions
**Creado:** 2024-07-05T23:34:02+00:00
**Cerrado:** 2024-07-05T23:34:12+00:00

Sin descripción

---

