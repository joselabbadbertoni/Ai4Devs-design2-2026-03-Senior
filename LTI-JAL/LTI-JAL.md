# LTI — El ATS del futuro

> Diseño y documentación de la primera versión del sistema **LTI** (Applicant-Tracking System).
> Autor: **José Ángel Labbad** · Iniciales: **JAL**
> Asistente de IA utilizado: **Claude (Anthropic)** — ver [`prompts.md`](./prompts.md).

---

## Índice

1. [Descripción del software, valor añadido y ventajas competitivas](#1-descripción-del-software-valor-añadido-y-ventajas-competitivas)
2. [Funciones principales](#2-funciones-principales)
3. [Modelo de negocio — Lean Canvas](#3-modelo-de-negocio--lean-canvas)
4. [Casos de uso principales](#4-casos-de-uso-principales)
5. [Modelo de datos](#5-modelo-de-datos)
6. [Diseño del sistema a alto nivel](#6-diseño-del-sistema-a-alto-nivel)
7. [Diagrama C4 — profundización en el componente de IA](#7-diagrama-c4--profundización-en-el-componente-de-ia)

---

## 1. Descripción del software, valor añadido y ventajas competitivas

### ¿Qué es LTI?

**LTI** es un **Applicant-Tracking System (ATS)** en la nube, multi-tenant y orientado a equipos de selección modernos. Cubre el ciclo completo de reclutamiento —desde la creación y publicación de una vacante hasta la contratación— y lo potencia con **asistencia de IA** y **colaboración en tiempo real** entre reclutadores y *hiring managers*.

El ciclo de reclutamiento que LTI gestiona de extremo a extremo es el siguiente:

```mermaid
flowchart LR
    A[1. Crear vacante] --> B[2. Publicar en portales,<br/>web y redes]
    B --> C[3. Recepción de<br/>candidaturas]
    C --> D[4. Cribado y revisión]
    D --> E[5. Pruebas online]
    E --> F[6. Entrevistas]
    F --> G[7. Contratación]
    G -.retroalimenta.-> A
```

### Problema que resuelve

Los departamentos de RR. HH. pierden tiempo en tareas de bajo valor: redactar ofertas, publicar manualmente en múltiples portales, leer cientos de CVs, coordinar agendas y consolidar opiniones dispersas en correos y hojas de cálculo. El resultado es un **time-to-hire** alto, una **mala experiencia de candidato** y **decisiones poco basadas en datos**.

### Valor añadido

LTI ataca esos puntos de dolor con cuatro palancas:

| Palanca | Qué aporta |
|---|---|
| **Eficiencia para RR. HH.** | Multiposting con un clic, *parsing* automático de CVs, pipelines configurables y automatizaciones que eliminan trabajo manual repetitivo. |
| **Colaboración en tiempo real** | Reclutadores y managers comparten *scorecards*, comentarios y decisiones sobre el mismo candidato, en vivo y con trazabilidad. |
| **Automatizaciones** | Reglas tipo *“cuando un candidato entra en la etapa X, haz Y”*: mover candidatos, enviar emails, solicitar pruebas o agendar entrevistas sin intervención manual. |
| **Asistencia de IA** | Generación de descripciones de puesto, *scoring* y ranking de candidatos frente a la vacante, resúmenes de CV y sugerencias de preguntas de entrevista. |

### Ventajas competitivas

- **IA explicable y nativa**, no un añadido: cada puntuación de candidato viene acompañada de los factores que la justifican, para reducir sesgos y cumplir normativa.
- **Colaboración en tiempo real de serie**, no por email: experiencia tipo documento compartido aplicada a la selección.
- **Motor de automatización sin código** configurable por el propio equipo de RR. HH.
- **Arquitectura multi-tenant y abierta** (API + webhooks) para integrarse con el stack de RR. HH. existente (HRIS, calendarios, portales de empleo).
- **Privacidad y cumplimiento por diseño** (GDPR/EEO): consentimiento, retención y auditoría integrados.

---

## 2. Funciones principales

1. **Gestión de vacantes (Job Management).** Crear, editar, clonar y versionar vacantes; plantillas reutilizables; flujo de aprobación de la vacante por el manager.
2. **Asistente de IA para descripciones.** Genera y mejora descripciones de puesto a partir de unos pocos datos (rol, seniority, skills), con tono y lenguaje inclusivo.
3. **Multiposting / publicación.** Publicación con un clic en múltiples portales de empleo, página de empleo propia y redes sociales, con sincronización del estado.
4. **Recepción y *parsing* de candidaturas.** Captura de candidaturas desde todos los canales y extracción estructurada de datos del CV (experiencia, formación, skills).
5. **Cribado y ranking con IA.** Puntuación de cada candidato frente a los requisitos de la vacante, con *shortlist* sugerida y explicación de la puntuación.
6. **Pipeline configurable (Kanban).** Etapas personalizables por vacante; arrastrar y soltar candidatos; vista de embudo y métricas por etapa.
7. **Pruebas y evaluaciones online.** Envío de tests técnicos/psicométricos y recogida automática de resultados.
8. **Programación de entrevistas.** Integración con calendarios (Google/Microsoft), disponibilidad compartida y envío automático de invitaciones.
9. **Scorecards y colaboración en tiempo real.** Evaluaciones estructuradas, comentarios y menciones (`@`) sobre el candidato, visibles al instante para todo el equipo.
10. **Motor de automatización sin código.** Reglas *“disparador → condición → acción”* para mover candidatos, enviar comunicaciones o crear tareas.
11. **Gestión de ofertas y contratación.** Generación de la oferta, aprobaciones y cierre del proceso (estado *Hired*).
12. **Analítica y reporting.** Métricas de embudo, *time-to-hire*, fuentes de candidatos y cumplimiento (diversidad, EEO).

---

## 3. Modelo de negocio — Lean Canvas

```mermaid
flowchart TB
    P["<b>PROBLEMA</b><br/>• Selección manual y lenta<br/>• Publicar en N portales cuesta tiempo<br/>• Cribar cientos de CVs no escala<br/>• Decisiones dispersas en emails/Excel"]
    S["<b>SOLUCIÓN</b><br/>• Multiposting 1 clic<br/>• Cribado y ranking con IA<br/>• Pipeline + automatizaciones<br/>• Scorecards colaborativos"]
    UVP["<b>PROPUESTA DE VALOR ÚNICA</b><br/>El ATS que combina IA explicable y colaboración en tiempo real para contratar mejor y en la mitad de tiempo"]
    UA["<b>VENTAJA INJUSTA</b><br/>• IA explicable propia<br/>• UX colaborativa en vivo<br/>• Plataforma abierta (API/webhooks)"]
    CS["<b>SEGMENTOS DE CLIENTE</b><br/>• PYMEs y scale-ups<br/>• Equipos de RR. HH. / Talent Acquisition<br/>• Agencias de selección"]
    KM["<b>MÉTRICAS CLAVE</b><br/>• Time-to-hire<br/>• Vacantes activas / cliente<br/>• Candidatos procesados<br/>• MRR y churn"]
    CH["<b>CANALES</b><br/>• SaaS self-service<br/>• Inbound/SEO + contenido RR. HH.<br/>• Partners e integraciones (HRIS)"]
    CST["<b>ESTRUCTURA DE COSTES</b><br/>• Infraestructura cloud y almacenamiento<br/>• Inferencia de IA (LLM)<br/>• I+D, soporte y fees de integraciones"]
    REV["<b>FUENTES DE INGRESO</b><br/>• Suscripción SaaS por tiers (puesto/usuario)<br/>• Add-ons de IA por consumo<br/>• Onboarding/servicios premium"]

    P --> S --> UVP --> UA --> CS
    UVP --> KM
    UVP --> CH
    CST --- REV
```

> El gráfico anterior resume los nueve bloques. A continuación se detallan:

| Bloque | Contenido |
|---|---|
| **1. Problema** | Selección manual y lenta; publicar en múltiples portales consume horas; cribar cientos de CVs no escala; las decisiones quedan dispersas en correos y hojas de cálculo. |
| **2. Segmentos de cliente** | PYMEs y *scale-ups* en fase de crecimiento, equipos de RR. HH./*Talent Acquisition* y agencias de selección. **Early adopters:** startups tech que contratan rápido. |
| **3. Propuesta de valor única** | *“El ATS que une IA explicable y colaboración en tiempo real para contratar mejor candidatos en la mitad de tiempo.”* |
| **4. Solución** | Multiposting con un clic, cribado/ranking con IA, pipeline configurable con automatizaciones y *scorecards* colaborativos. |
| **5. Canales** | SaaS *self-service*, *inbound*/SEO y contenido para RR. HH., partners e integraciones con HRIS y portales. |
| **6. Fuentes de ingreso** | Suscripción SaaS por tiers (por puesto activo/usuario), *add-ons* de IA por consumo y servicios de *onboarding* premium. |
| **7. Estructura de costes** | Infraestructura cloud y almacenamiento, coste de inferencia de IA (LLM), I+D, soporte y *fees* de integraciones. |
| **8. Métricas clave** | *Time-to-hire*, vacantes activas por cliente, candidatos procesados, MRR y *churn*. |
| **9. Ventaja injusta** | IA explicable propia, experiencia colaborativa en tiempo real y plataforma abierta difícil de replicar rápido por incumbentes. |

---

## 4. Casos de uso principales

Visión general de actores y casos de uso:

```mermaid
flowchart LR
    R(("👤 Reclutador"))
    M(("👤 Hiring Manager"))
    C(("👤 Candidato"))
    AI(("🤖 Servicio IA"))

    subgraph LTI[Sistema LTI]
      UC1([CU-1: Publicar vacante<br/>con asistencia de IA])
      UC2([CU-2: Cribar y rankear<br/>candidatos con IA])
      UC3([CU-3: Evaluar entrevista<br/>en colaboración])
    end

    R --- UC1
    M --- UC1
    AI --- UC1
    C --- UC2
    R --- UC2
    AI --- UC2
    R --- UC3
    M --- UC3
```

### CU-1 · Publicar una vacante con asistencia de IA

| Campo | Detalle |
|---|---|
| **Actor principal** | Reclutador |
| **Actores secundarios** | Hiring Manager (aprueba), Servicio de IA, Portales de empleo |
| **Objetivo** | Crear una vacante, generar su descripción con IA, aprobarla y publicarla en varios canales con un clic. |
| **Precondición** | El reclutador está autenticado y pertenece a una organización con permisos para crear vacantes. |
| **Postcondición** | La vacante queda en estado *Publicada* y visible en todos los canales seleccionados. |

**Flujo principal**

1. El reclutador inicia la creación de una vacante e introduce datos básicos (título, seniority, skills, ubicación).
2. Solicita a la IA generar la descripción del puesto.
3. La IA devuelve un borrador con lenguaje inclusivo; el reclutador lo ajusta.
4. Envía la vacante a aprobación del *hiring manager*.
5. El manager revisa y **aprueba**.
6. El reclutador selecciona los canales y pulsa **Publicar**.
7. El sistema publica en cada portal y confirma el estado.

**Flujos alternativos**

- *5a.* El manager **rechaza** con comentarios → vuelve al paso 1.
- *7a.* Un portal falla → el sistema reintenta y notifica el canal con error sin bloquear los demás.

```mermaid
sequenceDiagram
    actor R as Reclutador
    participant LTI as LTI
    participant IA as Servicio IA
    actor M as Hiring Manager
    participant JB as Portales de empleo

    R->>LTI: Crear vacante (datos básicos)
    R->>LTI: Generar descripción con IA
    LTI->>IA: Solicitar borrador (rol, skills)
    IA-->>LTI: Borrador de descripción
    LTI-->>R: Mostrar borrador editable
    R->>LTI: Ajustar y enviar a aprobación
    LTI->>M: Notificar solicitud de aprobación
    M-->>LTI: Aprobar vacante
    R->>LTI: Seleccionar canales y Publicar
    LTI->>JB: Publicar en cada portal
    JB-->>LTI: Confirmación por canal
    LTI-->>R: Vacante publicada ✅
```

### CU-2 · Cribar y rankear candidatos con IA

| Campo | Detalle |
|---|---|
| **Actor principal** | Reclutador |
| **Actores secundarios** | Candidato, Servicio de IA |
| **Objetivo** | Recibir candidaturas, extraer datos del CV automáticamente y obtener un ranking explicable de candidatos frente a la vacante. |
| **Precondición** | Existe una vacante publicada. |
| **Postcondición** | Cada candidatura queda puntuada y la *shortlist* sugerida disponible para el reclutador. |

**Flujo principal**

1. El candidato envía su candidatura (CV + datos) a una vacante.
2. LTI registra la candidatura y lanza el *parsing* del CV.
3. El servicio de IA extrae datos estructurados (experiencia, formación, skills).
4. La IA puntúa al candidato frente a los requisitos y genera la explicación.
5. LTI actualiza el ranking de la vacante y notifica al reclutador.
6. El reclutador revisa la *shortlist* y mueve candidatos de etapa.

**Flujos alternativos**

- *3a.* CV ilegible/corrupto → se marca para revisión manual.
- *4a.* Datos insuficientes → la IA devuelve baja confianza y solicita revisión humana (no se descarta automáticamente).

```mermaid
sequenceDiagram
    actor C as Candidato
    participant LTI as LTI
    participant IA as Servicio IA
    actor R as Reclutador

    C->>LTI: Enviar candidatura (CV + datos)
    LTI->>LTI: Registrar candidatura
    LTI->>IA: Parsear CV
    IA-->>LTI: Datos estructurados
    LTI->>IA: Puntuar vs. requisitos de la vacante
    IA-->>LTI: Score + explicación de factores
    LTI->>LTI: Actualizar ranking de la vacante
    LTI-->>R: Notificar shortlist actualizada
    R->>LTI: Revisar shortlist y mover de etapa
```

### CU-3 · Evaluar una entrevista en colaboración (tiempo real)

| Campo | Detalle |
|---|---|
| **Actor principal** | Reclutador / Hiring Manager (entrevistadores) |
| **Actores secundarios** | Servicio de notificaciones en tiempo real |
| **Objetivo** | Que varios entrevistadores rellenen *scorecards*, comenten y decidan sobre un candidato de forma colaborativa y en vivo. |
| **Precondición** | El candidato tiene una entrevista programada y *scorecards* asignados. |
| **Postcondición** | Queda registrada una decisión colegiada (avanzar / rechazar / oferta) con su trazabilidad. |

**Flujo principal**

1. Tras la entrevista, cada entrevistador abre el *scorecard* del candidato.
2. Rellenan criterios y dejan comentarios; los cambios se propagan en tiempo real al resto.
3. Un entrevistador menciona (`@`) a un compañero para pedir su opinión.
4. El sistema notifica al mencionado al instante.
5. Cuando todos completan su evaluación, el sistema consolida las puntuaciones.
6. El *hiring manager* registra la decisión final.

**Flujos alternativos**

- *2a.* Dos entrevistadores editan a la vez → se resuelve por bloqueo de campo / fusión sin pérdida de datos.
- *5a.* Hay empate o discrepancia fuerte → el sistema marca el caso como *“requiere debate”*.

```mermaid
sequenceDiagram
    actor R as Reclutador
    actor M as Hiring Manager
    participant LTI as LTI (Colaboración)
    participant WS as Notificaciones en tiempo real

    R->>LTI: Abrir scorecard del candidato
    M->>LTI: Abrir scorecard del candidato
    R->>LTI: Rellenar criterios + comentario
    LTI->>WS: Propagar cambios
    WS-->>M: Actualización en vivo del scorecard
    R->>LTI: Mencionar @Manager
    LTI->>WS: Notificar mención
    WS-->>M: Aviso de mención
    M->>LTI: Completar evaluación
    LTI->>LTI: Consolidar puntuaciones
    M->>LTI: Registrar decisión final ✅
```

---

## 5. Modelo de datos

El modelo es **multi-tenant**: toda entidad de negocio cuelga de una `Organization`. Las entidades clave, sus atributos (nombre y tipo) y relaciones se muestran a continuación.

```mermaid
erDiagram
    ORGANIZATION ||--o{ USER : "tiene"
    ORGANIZATION ||--o{ JOB : "publica"
    ORGANIZATION ||--o{ CANDIDATE : "gestiona"
    USER ||--o{ JOB : "crea (recruiter)"
    JOB ||--o{ JOB_POSTING : "se_publica_en"
    JOB ||--o{ STAGE : "define"
    JOB ||--o{ APPLICATION : "recibe"
    CANDIDATE ||--o{ APPLICATION : "presenta"
    CANDIDATE ||--o{ DOCUMENT : "adjunta"
    APPLICATION ||--o{ AI_EVALUATION : "es_evaluada_por"
    APPLICATION ||--o{ INTERVIEW : "programa"
    APPLICATION }o--|| STAGE : "está_en"
    APPLICATION ||--o{ OFFER : "deriva_en"
    INTERVIEW ||--o{ SCORECARD : "produce"
    USER ||--o{ SCORECARD : "rellena"
    APPLICATION ||--o{ COMMENT : "tiene"
    USER ||--o{ COMMENT : "escribe"
    JOB ||--o{ AUTOMATION_RULE : "configura"

    ORGANIZATION {
        uuid id PK
        string name
        string plan
        timestamp created_at
    }
    USER {
        uuid id PK
        uuid organization_id FK
        string full_name
        string email
        enum role "admin|recruiter|hiring_manager"
        boolean is_active
        timestamp created_at
    }
    JOB {
        uuid id PK
        uuid organization_id FK
        uuid created_by FK
        string title
        text description
        string seniority
        string location
        json skills
        enum status "draft|pending_approval|published|closed"
        timestamp created_at
    }
    JOB_POSTING {
        uuid id PK
        uuid job_id FK
        string channel
        string external_id
        enum status "pending|published|error"
        timestamp published_at
    }
    STAGE {
        uuid id PK
        uuid job_id FK
        string name
        int position
        enum type "screening|test|interview|offer|hired|rejected"
    }
    CANDIDATE {
        uuid id PK
        uuid organization_id FK
        string full_name
        string email
        string phone
        json parsed_skills
        timestamp created_at
    }
    APPLICATION {
        uuid id PK
        uuid job_id FK
        uuid candidate_id FK
        uuid current_stage_id FK
        enum source "job_board|career_site|referral"
        decimal ai_score
        enum status "active|hired|rejected|withdrawn"
        timestamp applied_at
    }
    DOCUMENT {
        uuid id PK
        uuid candidate_id FK
        enum type "cv|cover_letter|test_result"
        string file_url
        timestamp uploaded_at
    }
    AI_EVALUATION {
        uuid id PK
        uuid application_id FK
        decimal score
        json factors
        decimal confidence
        string model_version
        timestamp created_at
    }
    INTERVIEW {
        uuid id PK
        uuid application_id FK
        timestamp scheduled_at
        int duration_min
        string location_or_link
        enum status "scheduled|done|cancelled"
    }
    SCORECARD {
        uuid id PK
        uuid interview_id FK
        uuid interviewer_id FK
        json criteria_scores
        enum recommendation "strong_yes|yes|no|strong_no"
        text notes
        timestamp submitted_at
    }
    COMMENT {
        uuid id PK
        uuid application_id FK
        uuid author_id FK
        text body
        json mentions
        timestamp created_at
    }
    AUTOMATION_RULE {
        uuid id PK
        uuid job_id FK
        string trigger_event
        json conditions
        json actions
        boolean is_active
    }
    OFFER {
        uuid id PK
        uuid application_id FK
        decimal salary
        string currency
        date start_date
        enum status "draft|sent|accepted|declined"
    }
```

### Notas del modelo

- **`Organization`** es la raíz multi-tenant; aísla los datos de cada cliente.
- **`Application`** es la entidad central: relaciona un `Candidate` con un `Job`, guarda el `ai_score` consolidado y su etapa (`current_stage_id`) dentro del pipeline definido por `Stage`.
- **`AI_EVALUATION`** desacopla el detalle de cada evaluación de IA (factores, confianza, versión del modelo) de la candidatura, permitiendo re-evaluaciones y auditoría.
- **`Scorecard`** + **`Comment`** soportan la colaboración: varios usuarios evalúan y comentan la misma candidatura.
- **`AutomationRule`** materializa el motor *“disparador → condición → acción”* a nivel de vacante.

---

## 6. Diseño del sistema a alto nivel

### Enfoque arquitectónico

Para la **primera versión** se propone un **monolito modular** que expone una API y delega el trabajo pesado/asíncrono (IA, integraciones, notificaciones) a **workers** a través de una **cola de mensajes / bus de eventos**. Este enfoque maximiza la velocidad de entrega del MVP manteniendo límites claros entre módulos, de modo que los más exigentes (p. ej. el de IA) puedan extraerse a microservicios cuando la escala lo justifique.

**Principios:**

- **Multi-tenant** con aislamiento lógico por `organization_id`.
- **Orientado a eventos** para las automatizaciones y el procesado asíncrono (parsing, scoring, multiposting).
- **Tiempo real** mediante WebSockets para *scorecards* y comentarios colaborativos.
- **Integraciones desacopladas** detrás de adaptadores (portales de empleo, calendarios, proveedor de IA).
- **API-first** + webhooks para extensibilidad.

### Diagrama de arquitectura

```mermaid
flowchart TB
    subgraph Clientes
      WEB["Web App (SPA)<br/>React"]
      MOB["App móvil / Email"]
    end

    GW["API Gateway<br/>(REST + WebSocket)"]

    subgraph Core["LTI Core (monolito modular)"]
      JOBS["Módulo Vacantes"]
      APPS["Módulo Candidaturas"]
      COLLAB["Módulo Colaboración<br/>(scorecards, comments)"]
      AUTO["Motor de Automatización"]
      AUTH["Auth & RBAC"]
    end

    BUS["Bus de eventos / Cola<br/>(p. ej. RabbitMQ / SQS)"]

    subgraph Workers["Workers asíncronos"]
      AISVC["Servicio de IA<br/>(parsing, scoring)"]
      INTEG["Servicio de Integraciones<br/>(multiposting, calendario)"]
      NOTIF["Servicio de Notificaciones<br/>(email, push, WS)"]
    end

    subgraph Datos
      DB[("PostgreSQL<br/>(datos de negocio)")]
      OBJ[("Object Storage<br/>(CVs, adjuntos)")]
      CACHE[("Redis<br/>(cache + pub/sub WS)")]
      SEARCH[("Motor de búsqueda<br/>candidatos)")]
    end

    subgraph Externos
      LLM["Proveedor LLM<br/>(Claude)"]
      JB["Portales de empleo"]
      CAL["Google / Microsoft Calendar"]
    end

    WEB --> GW
    MOB --> GW
    GW --> Core
    AUTH -.protege.-> Core
    Core --> DB
    APPS --> OBJ
    Core --> CACHE
    APPS --> SEARCH
    Core --> BUS
    BUS --> AISVC
    BUS --> INTEG
    BUS --> NOTIF
    AISVC --> LLM
    AISVC --> DB
    INTEG --> JB
    INTEG --> CAL
    NOTIF --> CACHE
    CACHE -. WebSocket .-> GW
```

### Decisiones clave

| Decisión | Justificación |
|---|---|
| **Monolito modular** en el MVP | Menor coste operativo y mayor velocidad; módulos con fronteras claras para extraer servicios después. |
| **PostgreSQL** como base principal | Modelo relacional con buen soporte de `JSON` para campos flexibles (skills, factores de IA). |
| **Bus de eventos + workers** | Aísla la latencia de IA e integraciones del camino síncrono del usuario. |
| **Redis pub/sub + WebSockets** | Habilita la colaboración en tiempo real (CU-3). |
| **Object storage** para CVs | Almacenamiento barato y escalable de ficheros, fuera de la base de datos. |
| **Adaptadores de integración** | Aíslan a LTI de cambios en APIs de terceros (portales, calendarios). |

---

## 7. Diagrama C4 — profundización en el componente de IA

Se elige profundizar en el **Servicio de IA**, núcleo de la diferenciación de LTI (cribado y ranking explicable). Se presentan los tres niveles C4: **Contexto → Contenedores → Componentes**.

### Nivel 1 — Contexto del sistema

```mermaid
C4Context
    title LTI — Diagrama de contexto

    Person(recruiter, "Reclutador", "Crea vacantes y gestiona candidatos")
    Person(manager, "Hiring Manager", "Aprueba vacantes y evalúa")
    Person(candidate, "Candidato", "Aplica a vacantes")

    System(lti, "LTI", "ATS con IA y colaboración en tiempo real")

    System_Ext(llm, "Proveedor LLM (Claude)", "Genera texto y evaluaciones")
    System_Ext(boards, "Portales de empleo", "Publicación de vacantes")
    System_Ext(calendar, "Calendarios", "Google / Microsoft")

    Rel(recruiter, lti, "Usa")
    Rel(manager, lti, "Usa")
    Rel(candidate, lti, "Aplica vía")
    Rel(lti, llm, "Solicita inferencia", "HTTPS/API")
    Rel(lti, boards, "Publica vacantes", "API")
    Rel(lti, calendar, "Agenda entrevistas", "API")
```

### Nivel 2 — Contenedores

```mermaid
C4Container
    title LTI — Diagrama de contenedores

    Person(recruiter, "Reclutador")

    System_Boundary(lti, "LTI") {
        Container(spa, "Web App", "React", "Interfaz de usuario")
        Container(api, "API / Core", "Node.js", "Lógica de negocio, REST + WebSocket")
        ContainerQueue(bus, "Bus de eventos", "RabbitMQ", "Mensajería asíncrona")
        Container(ai, "Servicio de IA", "Python", "Parsing, scoring y ranking de candidatos")
        ContainerDb(db, "Base de datos", "PostgreSQL", "Datos de negocio")
        ContainerDb(obj, "Object Storage", "S3", "CVs y adjuntos")
    }

    System_Ext(llm, "Proveedor LLM (Claude)")

    Rel(recruiter, spa, "Usa", "HTTPS")
    Rel(spa, api, "Llama", "REST/WS")
    Rel(api, db, "Lee/escribe", "SQL")
    Rel(api, bus, "Publica eventos")
    Rel(bus, ai, "Entrega tareas de evaluación")
    Rel(ai, obj, "Lee CVs")
    Rel(ai, llm, "Solicita inferencia", "HTTPS")
    Rel(ai, db, "Guarda evaluaciones", "SQL")
```

### Nivel 3 — Componentes del Servicio de IA

Profundización en el contenedor **Servicio de IA**:

```mermaid
C4Component
    title Servicio de IA — Diagrama de componentes

    ContainerQueue(bus, "Bus de eventos", "RabbitMQ")
    ContainerDb(db, "PostgreSQL")
    ContainerDb(obj, "Object Storage")
    System_Ext(llm, "Proveedor LLM (Claude)")

    Container_Boundary(ai, "Servicio de IA") {
        Component(consumer, "Event Consumer", "Worker", "Escucha eventos 'application.created' y orquesta el pipeline")
        Component(parser, "CV Parser", "Módulo", "Extrae datos estructurados del CV")
        Component(scorer, "Scoring Engine", "Módulo", "Puntúa al candidato frente a los requisitos")
        Component(explain, "Explainability", "Módulo", "Genera los factores que justifican el score")
        Component(prompt, "Prompt Builder", "Módulo", "Construye prompts y parsea respuestas del LLM")
        Component(repo, "Evaluation Repository", "Módulo", "Persiste AI_EVALUATION y actualiza el ranking")
    }

    Rel(bus, consumer, "Entrega tarea", "AMQP")
    Rel(consumer, obj, "Descarga CV")
    Rel(consumer, parser, "Parsear CV")
    Rel(parser, prompt, "Usa")
    Rel(consumer, scorer, "Solicitar score")
    Rel(scorer, prompt, "Usa")
    Rel(scorer, explain, "Solicitar explicación")
    Rel(prompt, llm, "Inferencia", "HTTPS")
    Rel(scorer, repo, "Guardar resultado")
    Rel(explain, repo, "Guardar factores")
    Rel(repo, db, "Escribe", "SQL")
```

**Flujo del componente:** al publicarse el evento `application.created`, el *Event Consumer* descarga el CV del *Object Storage*, lo pasa por el *CV Parser*, solicita la puntuación al *Scoring Engine* (que se apoya en el *Prompt Builder* para hablar con el LLM), genera la explicación con *Explainability* y persiste todo mediante el *Evaluation Repository*, que actualiza el `ai_score` de la `Application` y dispara la notificación al reclutador.

---

> **Stack y diagramas:** todos los diagramas están en **Mermaid** y se renderizan directamente en GitHub. Los prompts utilizados con el asistente de IA están documentados en [`prompts.md`](./prompts.md).
