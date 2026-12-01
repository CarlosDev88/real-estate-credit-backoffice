# Real Estate Credit Backoffice

**Un backoffice de crédito hipotecario y un portal para compradores de vivienda en Colombia.**

[![CI del backend](https://github.com/CarlosDev88/real-estate-credit-backoffice/actions/workflows/backend.yml/badge.svg)](https://github.com/CarlosDev88/real-estate-credit-backoffice/actions/workflows/backend.yml)
[![CI del frontend](https://github.com/CarlosDev88/real-estate-credit-backoffice/actions/workflows/frontend.yml/badge.svg)](https://github.com/CarlosDev88/real-estate-credit-backoffice/actions/workflows/frontend.yml)

[Arquitectura](#arquitectura) · [Pruebas](#pruebas) · [Seguridad](#auditoría-de-seguridad) · [Rendimiento](#auditoría-de-rendimiento) · [Arranque local](#arranque-local)

## Del prospecto al desembolso

El asesor abre una solicitud a partir de una oportunidad y prepara el expediente. El comprador entra con un enlace de un solo uso, completa sus datos y carga documentos desde el celular. El asesor revisa el expediente, lo radica manualmente ante el banco y registra cada respuesta. Si el banco devuelve el trámite, las observaciones quedan asociadas a los documentos que deben corregirse. Al registrar un desembolso, el sistema puede liquidar las comisiones del asesor y del broker.

| Espacio de trabajo | Qué permite hacer |
| --- | --- |
| **Backoffice** | Gestionar clientes y oportunidades, revisar expedientes, registrar radicaciones, organizar tareas y consultar reportes. |
| **Portal del comprador** | Aceptar consentimientos, aportar datos financieros y del inmueble, cargar documentos y consultar avisos. |
| **Administración** | Configurar usuarios, constructoras, proyectos, productos bancarios, requisitos documentales y transiciones del flujo. |
| **Broker y comisiones** | Consultar prospectos y solicitudes según el rol, configurar planes, revisar liquidaciones y registrar pagos. |

![Biblioteca de componentes Umbral en tema claro](docs/images/design-system-claro.png)

La imagen muestra **Umbral**, el sistema de diseño que comparten ambas interfaces. En GitHub Pages puedes explorar los componentes y consultar el contrato de la API. [Storybook de Umbral](https://carlosdev88.github.io/real-estate-credit-backoffice/) · [Referencia de la API](https://carlosdev88.github.io/real-estate-credit-backoffice/api/)

## Arquitectura

```mermaid
flowchart LR
    Staff["Equipo de operación"] --> Web["Next.js · Backoffice y portal"]
    Buyer["Comprador"] --> Web
    Web -->|"/api/v1 · mismo origen"| API["Django REST Framework"]
    API --> DB[("PostgreSQL")]
    API -.->|genera| Contract["OpenAPI"]
    Contract -.->|genera tipos TypeScript| Web
```

- **Django y PostgreSQL.** El backend es un monolito modular organizado por dominios como identidad, expedientes, radicaciones y comisiones. El perfil local predeterminado guarda los documentos en disco y ejecuta los trabajos en el mismo proceso. El perfil completo añade Redis, Celery, SeaweedFS y ClamAV. [Backend y perfiles locales](backend/README.md)
- **Next.js y Umbral.** App Router agrupa las rutas del backoffice y el portal. TanStack Query administra los datos del servidor, y Umbral unifica los componentes con Ant Design, Tailwind y tokens de diseño. [Frontend](frontend/README.md) · [Sistema de diseño](docs/DESIGN-SYSTEM.md)
- **Contrato OpenAPI.** Django genera el contrato y el frontend deriva de él sus tipos TypeScript. CI comprueba que ambos archivos generados estén al día. [Contrato OpenAPI](contracts/openapi.json) · [Decisiones de arquitectura](docs/adr/README.md)

## Pruebas

| Capa | Qué se comprueba |
| --- | --- |
| **Backend · pytest** | Reglas del expediente y la radicación, permisos y comportamiento de la API. CI verifica también las migraciones y exige un mínimo de cobertura del 95 %. [Pruebas](backend/tests/) · [Workflow](.github/workflows/backend.yml) |
| **Frontend · Vitest y Storybook** | Comportamiento de componentes y accesibilidad de las historias de Umbral. CI comprueba además los tipos generados y la compilación de producción. [Workflow](.github/workflows/frontend.yml) |
| **Navegador · Playwright y axe** | Recorridos de radicación, respuestas bancarias y uso del portal del comprador. Estas pruebas se ejecutan localmente contra la aplicación. [Radicación](frontend/e2e/backoffice/filings.spec.ts) · [Portal](frontend/e2e/portal/portal.spec.ts) |

Los workflows publican en cada pull request un resumen de las verificaciones y el detalle de los fallos. [Ejemplo del reporte de CI](docs/images/ci-report.png)

## Auditoría de seguridad

La revisión combinó análisis automatizado, pruebas dinámicas contra la API local y revisión manual. La matriz posterior a las correcciones cubrió **236 operaciones con 9 actores**, para un total de **2.124 verificaciones sin brechas de acceso detectadas en la matriz**.

Entre la auditoría y la reevaluación se registraron **21 hallazgos, 20 corregidos y 1 aceptado**, sin hallazgos de severidad alta o crítica. El informe documenta el alcance, la evidencia y las correcciones, entre ellas las cookies seguras y la redirección a HTTPS en la configuración de producción. [Informe de seguridad](docs/SEGURIDAD.md) · [Matriz de acceso](docs/seguridad/03-matriz-acceso.md)

## Auditoría de rendimiento

La auditoría del frontend comparó mediciones de Lighthouse y Web Vitals de laboratorio en **13 páginas**. En el expediente se paralelizaron las consultas de sus secciones y se difirió la carga de pestañas y diálogos secundarios.

| Medición | Antes | Después |
| --- | ---: | ---: |
| JavaScript inicial del expediente | 480,6 kB | **337,1 kB** (−30 %) |
| LCP móvil del expediente | 5,14 s | **3,85 s** |
| INP de laboratorio al abrir «Registrar respuesta» | 360 ms | **104 ms** |

CI aplica presupuestos de tamaño por ruta y ejecuta comprobaciones de Lighthouse en las páginas públicas. [Metodología, hallazgos y resultados](docs/PERFORMANCE.md)

## Arranque local

Con Docker y Compose en ejecución, prepara la configuración desde la raíz del repositorio. En PowerShell:

```powershell
cd backend
if (-not (Test-Path .env)) { Copy-Item .env.example .env }
```

En Bash, entra en `backend/` y ejecuta `test -f .env || cp .env.example .env`.

```sh
docker compose up -d --build
```

Cuando la [API esté lista](http://localhost:8000/ready), carga los datos de ejemplo con `DJANGO_DEBUG=true`:

```sh
docker compose exec backend python manage.py seed_demo_data --new-portal-link
```

Entra al [backoffice](http://localhost:3000/login) como `asesora.lucia@demo.local` con la contraseña local `DemoUmbral2026!`. Abre **Solicitudes** y elige un expediente. Para ver el portal, abre en una ventana privada el enlace que imprime el comando de datos de ejemplo. [Guía de operación local](docs/guia/10-operacion-local.md)

## Documentación

- [Guía del proyecto](docs/guia/00-indice.md) para conocer el dominio, los módulos y los flujos.
- [Modelo de datos](docs/guia/05-modelo-de-datos.md) para seguir las relaciones entre clientes, solicitudes, radicaciones y liquidaciones.
- [Decisiones de arquitectura](docs/adr/README.md) para entender las alternativas consideradas y sus consecuencias.
