# Arquitectura del MVP

## Propósito y estado

Este documento propone una arquitectura inicial para el MVP descrito en [product-context.md](product-context.md) y [scope.md](scope.md), con Windows de escritorio como plataforma objetivo. Es un borrador de diseño; las decisiones marcadas como pendientes requieren revisión antes de implementar la funcionalidad correspondiente.

La arquitectura sigue el estándar de [tecnologías aprobadas por West Monroe](https://westmonroepartners1.sharepoint.com/sites/AILab/AI%20Lab%20Assets/AI%20Builders/Builder%20Skills/Official%20Skills/wm-proactive-developer-agent/standards/approved-technologies.md?web=1). No introduce frameworks, proveedores ni servicios externos que no estén aprobados.

## Principios

- Entregar una aplicación de escritorio para Windows con interfaces de chat y dashboard.
- Validar toda entrada, incluida la generada por IA, antes de modificar datos.
- No mostrar en el dashboard actividades que aún no cumplen sus campos mínimos.
- Conservar trazabilidad cuando se completan actividades.
- Usar únicamente datos sintéticos; no conectar Outlook, Teams u otros sistemas externos.
- Mantener la lógica de negocio en el servidor para que la IA no escriba directamente en la base de datos.

## Tecnologías aprobadas propuestas

| Área | Tecnología | Uso en el MVP |
|---|---|---|
| Runtime del servidor | Bun | Ejecutar la API y tareas del servidor. |
| Framework del servidor | Hono | Exponer rutas para chat, actividades, hábitos, registros y dashboard. |
| Interfaz | React + TypeScript en modo estricto | Construir la experiencia web accesible para personas sin conocimientos técnicos. |
| Framework y rutas web | Vike (`vike-react`) | Aplicación web y rutas de interfaz; usa Vite mediante Vike. |
| Estilos | Tailwind CSS | Estilizar chat, dashboard, formularios y vistas adaptables. |
| Base de datos inicial | SQLite | Persistir los datos sintéticos del prototipo con una configuración pequeña. |
| ORM | Drizzle | Definir el esquema y consultar la base de datos desde el servidor. |
| Validación | Zod | Validar solicitudes, campos mínimos y argumentos de herramientas de IA. |
| Integración de IA | Vercel AI SDK (`ai`) | Interpretar solicitudes conversacionales y proponer acciones estructuradas. |
| Estado de interfaz | React Context; Zustand solo si resulta insuficiente | Compartir estado de filtros, fecha seleccionada y conversación. |
| Datos remotos | TanStack Query + `fetch` nativo | Consultar y actualizar datos de la API desde la interfaz. |
| Contenedor de escritorio para Windows | Pendiente | El estándar consultado no especifica una tecnología aprobada para empaquetar y ejecutar una UI como aplicación Windows. No se selecciona una tecnología adicional sin revisión. |

SQLite es una elección inicial apropiada para un MVP con datos sintéticos y un solo prototipo. Si los requisitos de despliegue o concurrencia cambian, la selección de base de datos debe revisarse; PostgreSQL también figura como aprobado. MongoDB requiere una justificación condicional y no se propone aquí.

## Componentes

```mermaid
flowchart TD
    U[Persona usuaria en Windows] --> HOST[Host de escritorio para Windows<br/>tecnología pendiente de aprobación]
    HOST --> WEB[Interfaz React + Vike]
    WEB -->|fetch| API[API Hono en Bun]
    WEB --> CHAT[Chat en la interfaz]
    CHAT --> API
    API --> APP[Servicios de aplicación]
    APP --> VALID[Esquemas Zod]
    APP --> DB[Drizzle]
    DB --> SQL[(SQLite)]
    APP --> AI[Vercel AI SDK]
    AI -->|acciones estructuradas| APP
    APP --> DASH[Consultas del dashboard]
    APP --> LOG[Registro diario/semanal]
    APP --> STAGE[Área de preparación]
```

### Aplicación de escritorio para Windows

Windows de escritorio es la plataforma objetivo. React + TypeScript y Vike proporcionan la interfaz para el dashboard diario, el chat, los formularios manuales, los filtros y el área de preparación. La interfaz consume la API mediante `fetch`; TanStack Query puede gestionar lecturas, actualizaciones y refresco de las vistas.

La API Hono sobre Bun y SQLite con Drizzle pueden ejecutarse localmente en el equipo. Sin embargo, el estándar aprobado no define un host o empaquetador que presente la interfaz Vike como una aplicación instalable de Windows y gestione el ciclo de vida del proceso local. Por tanto, el host de escritorio es una decisión abierta: no se asumirá una tecnología de contenedor ni se considerará resuelto el formato de distribución hasta que una opción esté aprobada.

### API y servicios de aplicación

Hono en Bun expone operaciones de dominio. Los servicios de aplicación validan datos con Zod, aplican reglas del producto y acceden a SQLite mediante Drizzle. La API también construye el contexto que el chat necesita para responder consultas por fecha y sobre el registro de actividades completadas.

Rutas conceptuales iniciales:

- `GET /api/dashboard?date=...`: calendario y actividades visibles para una fecha.
- `GET /api/activities`: listar y filtrar actividades.
- `POST /api/activities`: crear una actividad manual o desde una acción validada del chat.
- `PATCH /api/activities/:id`: editar o cambiar el estado de una actividad.
- `DELETE /api/activities/:id`: eliminar una actividad según las reglas del producto.
- `GET|POST /api/habits`: consultar o crear hábitos y su frecuencia.
- `GET /api/logs?period=day|week&date=...`: consultar registros de finalización.
- `GET|POST /api/staging`: consultar elementos incompletos y proporcionar los datos que faltan.
- `POST /api/chat`: responder consultas o proponer acciones estructuradas.

Estas rutas son una propuesta lógica, no un contrato de API definitivo.

### Asistencia conversacional

El servidor invoca el modelo mediante Vercel AI SDK. El modelo puede devolver una respuesta conversacional o solicitar una acción estructurada, como crear, editar, consultar o completar una actividad. Las acciones pasan por esquemas Zod y reglas de negocio en el servidor; el modelo no accede directamente a Drizzle ni a la base de datos.

Cuando faltan los datos mínimos para una actividad, el servidor guarda una entrada de preparación y devuelve una pregunta concreta para completar lo requerido. Los campos opcionales pueden añadirse después. El proveedor de modelo y su configuración no están determinados por el estándar consultado y requieren aprobación antes de seleccionar una dependencia o servicio concreto.

### Persistencia y registros

El esquema de Drizzle debería contemplar como mínimo:

- **Activity:** tipo, título o descripción, fecha o momento cuando aplique, estado y marcas de creación/actualización.
- **Habit:** nombre, frecuencia y estado.
- **HabitOccurrence:** ocurrencia fechada de un hábito y su estado.
- **StagedActivity:** borrador estructurado, campos faltantes y conversación/contexto mínimo necesario para completarlo.
- **CompletionLog:** registro de la actividad completada, su fecha y los datos necesarios para mostrar el resumen diario o semanal.

Los atributos mínimos varían según el tipo de actividad y aún no están definidos. Antes de implementar los esquemas finales, deben acordarse esos requisitos y validarlos con Zod. El dashboard consultará solo actividades que cumplan los requisitos; los elementos incompletos quedarán en preparación.

Al completar una actividad, el servicio de aplicación crea un registro de finalización para dar soporte a las consultas diarias y semanales. La política para editar o eliminar actividades después de completarlas debe definirse antes de cerrar el modelo de trazabilidad.

## Flujos principales

### Crear una actividad

1. La persona introduce la actividad en el chat o en el formulario manual.
2. La API normaliza y valida los datos con Zod.
3. Si falta un campo mínimo, guarda el borrador en `StagedActivity`, identifica el dato faltante y solicita completarlo; no lo incluye en dashboard.
4. Cuando la actividad cumple los requisitos, el servicio la guarda como `Activity` y aparece en las consultas del dashboard.

### Completar y consultar trabajo realizado

1. La persona marca una actividad como completa.
2. La API verifica la transición y registra la finalización en `CompletionLog`.
3. Las consultas del dashboard actualizan el estado y los endpoints de registros agrupan finalizaciones por día o semana.
4. El chat consulta esos mismos servicios y presenta el resumen solicitado; no genera registros a partir de información que no esté almacenada.

### Programar hábitos

1. La persona agrega un hábito y define su frecuencia.
2. La API valida la frecuencia y la guarda en `Habit`.
3. El servicio de aplicación calcula o materializa las ocurrencias que correspondan y las presenta en el dashboard de cada fecha.

## Avisos de escritorio

El alcance solicita avisos que no dependan de que el dashboard esté abierto. La API y el modelo de datos pueden preparar las actividades y sus momentos de aviso, pero el estándar aprobado no especifica cómo una aplicación de escritorio debe enviar notificaciones de Windows cuando la ventana está cerrada. El host de escritorio y el mecanismo de notificación deben resolverse juntos; no se selecciona una dependencia no aprobada en este borrador.

Antes de implementar avisos fuera de la ventana de la aplicación, se debe revisar con el equipo qué mecanismo de Windows está permitido y qué significa que la app esté “cerrada” (ventana cerrada, proceso finalizado o equipo apagado). Si el mecanismo requiere una tecnología no listada, debe evaluarse y aprobarse según el estándar antes de incorporarla. Hasta entonces, los avisos fuera de la ventana quedan como una decisión pendiente.

## Autenticación y despliegue

La distribución como aplicación de Windows y el lugar donde se ejecuta cada componente todavía no están definidos. Si la aplicación o alguno de sus servicios se sirve en la nube, el estándar requiere usar el gateway SSO compartido para autenticar y autorizar las solicitudes antes de que lleguen a la aplicación. No se asumirá un servicio en la nube para el MVP ni se implementará una autenticación alternativa o almacenamiento propio de credenciales sin decisión aprobada.

El proveedor de hosting no aplica a los componentes que se ejecuten completamente en el equipo, pero sí deberá decidirse si el modelo de IA u otro componente se ofrece como servicio remoto. La tecnología de empaquetado/distribución de Windows debe aprobarse antes de crear un instalador.

## Decisiones pendientes de revisión humana

1. **Modelo de IA:** elegir el modelo y confirmar una opción de proveedor compatible con Vercel AI SDK y aprobada para el entorno West Monroe.
2. **Campos mínimos:** definir atributos requeridos por tipo de actividad y los datos necesarios para hábitos recurrentes.
3. **Host de escritorio y distribución:** aprobar una tecnología compatible con el estándar para ejecutar y distribuir la interfaz como aplicación Windows junto con el proceso local Bun/Hono.
4. **Avisos de Windows:** definir el comportamiento cuando la ventana se cierre y seleccionar un mecanismo permitido para avisos de escritorio; revisar dependencias y permisos.
5. **Servicios remotos y autenticación:** decidir si el MVP usará un modelo de IA remoto u otros servicios alojados; si hay componentes cloud-served, confirmar gateway SSO y hosting permitido.
6. **Trazabilidad tras edición o borrado:** decidir cómo afectan los cambios y eliminaciones posteriores a `CompletionLog`.
7. **Persistencia sintética:** acordar cómo se reinician o restauran los datos de demostración y si cada usuario o sesión necesita un conjunto aislado.

## Fuera de esta arquitectura

No se incorporan integraciones con Outlook, Teams, Jira, Word o ServiceNow; datos reales de calendario o correo; ni automatizaciones que modifiquen sistemas externos. La plataforma de escritorio especificada es Windows; el soporte para otros sistemas operativos queda fuera del alcance actual.
