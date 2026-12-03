# Real Estate Credit Backoffice

**Un backoffice de crédito de vivienda y un portal para compradores en Colombia.**

El comprador carga sus soportes en el portal y el asesor trabaja sobre el mismo expediente. Desde el backoffice puede ver qué falta, preparar la radicación y seguir las respuestas del banco hasta el desembolso.

**2.124 verificaciones de acceso a la API** · **30 % menos JavaScript inicial en el expediente** · **CI con un mínimo de cobertura del 95 % en backend**

[![CI del backend](https://github.com/CarlosDev88/real-estate-credit-backoffice/actions/workflows/backend.yml/badge.svg)](https://github.com/CarlosDev88/real-estate-credit-backoffice/actions/workflows/backend.yml)
[![CI del frontend](https://github.com/CarlosDev88/real-estate-credit-backoffice/actions/workflows/frontend.yml/badge.svg)](https://github.com/CarlosDev88/real-estate-credit-backoffice/actions/workflows/frontend.yml)

[![Storybook de Umbral](https://img.shields.io/badge/Storybook-Umbral-FF4785?logo=storybook&logoColor=white)](https://carlosdev88.github.io/real-estate-credit-backoffice/)
[![Referencia de la API](https://img.shields.io/badge/API-Redoc-6BA539?logo=openapiinitiative&logoColor=white)](https://carlosdev88.github.io/real-estate-credit-backoffice/api/)

**[Abrir la documentación pública de la API en GitHub Pages](https://carlosdev88.github.io/real-estate-credit-backoffice/api/)**

[Video y capturas](#demo-del-producto) · [Qué hace el proyecto](#del-prospecto-al-desembolso) · [Storybook y API publicados](#storybook-y-api-publicados) · [Arquitectura](#arquitectura) · [Pruebas](#pruebas) · [Seguridad](#auditoría-de-seguridad) · [Rendimiento](#auditoría-de-rendimiento) · [Arranque local](#arranque-local)

## Demo del producto

**[Ver la demo en YouTube (3:50)](https://youtu.be/s6NmwocUDGA)**

[![Miniatura del video Crédito de vivienda en acción](docs/images/demo/miniatura-youtube.png)](https://youtu.be/s6NmwocUDGA)

La demo muestra cómo el comprador carga un documento desde el portal y cómo el asesor revisa el expediente en el backoffice.

![Expediente de crédito con monto, financiación, etapa y requisitos pendientes](docs/images/demo/expediente.jpg)

*El resumen del expediente reúne el estado de la solicitud, las condiciones del crédito y lo que falta para poder radicarla.*

| Portal del comprador | Revisión documental |
| --- | --- |
| [![Acceso del comprador y consentimientos](docs/images/demo/portal.jpg)](docs/images/demo/portal.jpg) | [![Checklist de documentos en el expediente](docs/images/demo/documentos.jpg)](docs/images/demo/documentos.jpg) |
| El comprador accede a su solicitud con un enlace de un solo uso y acepta los consentimientos. | El asesor consulta los requisitos y el estado de revisión de los soportes. |

| Trabajo diario del asesor | Seguimiento bancario |
| --- | --- |
| [![Bandeja Mi día con solicitudes priorizadas](docs/images/demo/mi-dia.jpg)](docs/images/demo/mi-dia.jpg) | [![Formulario para registrar una respuesta bancaria](docs/images/demo/registrar-respuesta-bancaria.jpg)](docs/images/demo/registrar-respuesta-bancaria.jpg) |
| «Mi día» reúne los casos que requieren atención y su siguiente acción. | El equipo registra la respuesta del banco en la radicación correspondiente. |

Las capturas usan datos ficticios. [Bandeja de solicitudes](docs/images/demo/bandeja-solicitudes.jpg) · [Tareas](docs/images/demo/tareas-asesor.jpg) · [Detalle de radicación](docs/images/demo/radicacion.jpg) · [Comisiones](docs/images/demo/comisiones.jpg)

## Del prospecto al desembolso

El expediente reúne los datos del comprador, del inmueble y de la financiación con los documentos, radicaciones y respuestas de cada banco. El comprador completa su parte desde el celular y el asesor puede ver qué está pendiente, qué se devolvió y cuál es el siguiente paso sin perder el historial del trámite.

1. **Crear y asignar la solicitud.** El equipo registra el cliente y la oportunidad comercial, los vincula al proyecto inmobiliario cuando corresponde y asigna el seguimiento a un asesor.
2. **Completar el expediente.** El comprador entra con un enlace de un solo uso, acepta los consentimientos, completa su perfil y carga los soportes. El checklist indica qué documentos exige el producto bancario y cuáles están pendientes de revisión.
3. **Radicar y gestionar devoluciones.** El asesor revisa y prepara el paquete documental, registra la radicación manual ante el banco y conserva cada respuesta. Si el banco devuelve el trámite, las observaciones quedan vinculadas a los documentos que deben corregirse.
4. **Dar seguimiento y cerrar.** El equipo consulta el historial hasta el desembolso. El registro del desembolso puede disparar la liquidación de comisiones según el plan aplicable y el reparto entre asesor y broker.

| Espacio de trabajo | Qué permite hacer |
| --- | --- |
| **Asesor y operaciones** | Priorizar expedientes en «Mi día», gestionar tareas y notas, revisar documentos y consultar el embudo, la carga de trabajo y los resultados por banco. Los reportes se pueden exportar en CSV. |
| **Portal del comprador** | Consultar el avance de la solicitud, completar los datos personales y financieros, aportar información del inmueble y la financiación, cargar documentos y leer avisos. |
| **Broker y constructora** | Dar seguimiento a los prospectos y a las solicitudes que les corresponden, y consultar los proyectos según el rol. |
| **Administración y finanzas** | Administrar invitaciones y permisos, constructoras y proyectos, catálogos, productos y reglas bancarias, requisitos documentales y transiciones. Configurar planes de comisión, revisar liquidaciones y registrar pagos. |

[Producto y roles](docs/guia/01-el-producto.md) · [Reglas de negocio](docs/guia/02-negocio.md) · [Flujos del expediente](docs/guia/07-flujos.md)

## Storybook y API publicados

**Explora ambos recursos desde el navegador.** GitHub Actions compila el Storybook de Umbral y genera la referencia Redoc desde el contrato OpenAPI. El workflow los publica juntos en GitHub Pages cuando cambian sus fuentes en `master` o se ejecuta manualmente. [Workflow de publicación](.github/workflows/storybook-pages.yml)

| Recurso | Qué puedes consultar | Documentación técnica |
| --- | --- | --- |
| **[Storybook de Umbral](https://carlosdev88.github.io/real-estate-credit-backoffice/)** | Componentes interactivos, fundamentos visuales, patrones de interfaz, estados y temas claro y oscuro. | [Guía del sistema de diseño](docs/DESIGN-SYSTEM.md) · [Tokens y recursos de diseño](design/README.md) |
| **[Referencia de la API en Redoc](https://carlosdev88.github.io/real-estate-credit-backoffice/api/)** | Operaciones agrupadas por dominio, parámetros, esquemas, ejemplos, respuestas y errores. | [Contrato OpenAPI](contracts/openapi.json) · [Especificación REST](docs/API_REST_MVP_CREDITO.md) |

![Storybook de Umbral en tema claro](docs/images/design-system-claro.png)

El Storybook y Redoc son recursos estáticos. Para recorrer el flujo con datos de ejemplo o ejecutar llamadas contra la API, usa el [arranque local](#arranque-local).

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

### Decisiones que sostienen el flujo

| Situación | Cómo se resuelve |
| --- | --- |
| Dos asesores editan la misma solicitud | El control de versión con `ETag` e `If-Match` detecta una edición obsoleta antes de sobrescribir el expediente. |
| Una operación crítica se reintenta | Los endpoints que admiten `Idempotency-Key` pueden reconocer el reintento y evitar duplicados. |
| Distintos roles consultan la misma información | La API limita las operaciones y los datos visibles según el actor. La matriz de acceso comprueba esos límites. |
| El expediente tarda en mostrar información útil | El frontend solicita secciones en paralelo y difiere pestañas y diálogos secundarios. Los presupuestos de CI vigilan el tamaño por ruta. |

[Diseño del sistema](docs/guia/04-system-design.md) · [Modelo de datos](docs/guia/05-modelo-de-datos.md)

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
