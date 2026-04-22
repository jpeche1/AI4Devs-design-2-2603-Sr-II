# ATS LTI. Artefactos de Producto y Arquitectura

## 1. Descripción breve del software LTI, valor añadido y ventajas competitivas

### 1.1 Descripción breve

**LTI ATS** es una plataforma de gestión de reclutamiento de nueva generación diseñada para coordinar, automatizar y optimizar el ciclo completo de contratación. El sistema cubre desde la creación y publicación de vacantes hasta la evaluación, entrevistas, selección y contratación final, incorporando colaboración en tiempo real, automatización contextual y asistencia de IA.

El producto está pensado para convertirse en el nuevo referente del mercado al transformar el ATS tradicional, que suele actuar como sistema de registro, en un **sistema operativo de contratación** centrado en decisión, ejecución y trazabilidad.

### 1.2 Valor añadido

El valor diferencial de LTI ATS se apoya en cuatro pilares:

1. **Eficiencia operativa para HR y Talent Acquisition**
   Reduce tareas manuales mediante automatización del screening, scheduling, seguimiento, reporting y cierre del proceso.

2. **Colaboración en tiempo real entre recruiters y hiring managers**
   Centraliza comentarios, scorecards, decisiones, tareas y bloqueos dentro del sistema, reduciendo dependencia de correo, reuniones y mensajería externa.

3. **Automatización contextual**
   Va más allá de workflows rígidos y permite automatizar acciones en función del estado del proceso, tiempos de respuesta, riesgo de fuga de candidatos y calidad del pipeline.

4. **Asistencia de IA confiable y explicable**
   La IA ayuda a redactar vacantes, resumir candidatos, recomendar siguientes pasos, preparar entrevistas y consolidar feedback, con trazabilidad y supervisión humana.

### 1.3 Ventajas competitivas

Frente a ATS tradicionales y suites modernas del mercado, LTI ATS busca competir con una propuesta superior en estos aspectos:

* **Decision Hub por candidato** con evidencia consolidada, discrepancias, recomendación y trazabilidad.
* **Hiring Manager OS**, una experiencia específica para managers, no una vista secundaria del ATS.
* **Copiloto de reclutamiento** con capacidad de sugerir y ejecutar acciones seguras.
* **Colaboración nativa en tiempo real** para feedback, debrief y decisión.
* **Motor de integridad del proceso** que detecta retrasos, scorecards incompletas, sesgos potenciales e inconsistencias.
* **Arquitectura modular y enterprise-ready**, con APIs, auditoría, seguridad y gobierno de IA.

---

## 2. Explicación de las funciones principales

### 2.1 Creación de trabajos

Permite crear vacantes de forma estructurada, con plantillas, intake guiado, aprobación interna y redacción asistida por IA.

**Capacidades clave**

* Plantillas por familia de rol
* Intake con hiring manager
* Definición de skills, ubicación, salario y modalidad
* Flujo de aprobaciones
* Generación asistida de job description

### 2.2 Publicación de trabajos

Permite publicar una vacante en múltiples canales desde un único flujo.

**Capacidades clave**

* Job boards
* Website corporativo
* Redes sociales
* Referidos internos
* Talent pools
* Tracking por fuente

### 2.3 Gestión de aplicaciones recibidas

Centraliza y normaliza todas las postulaciones entrantes.

**Capacidades clave**

* Parsing de CV
* Confirmación automática al candidato
* Detección de duplicados
* Clasificación inicial por skills y criterios
* Bandeja unificada de aplicaciones

### 2.4 Revisión de aplicaciones

Ayuda a recruiters y managers a priorizar candidatos y generar shortlist.

**Capacidades clave**

* Screening asistido por IA
* Ranking explicable
* Revisión colaborativa
* Estados del pipeline configurables
* Rechazo o avance masivo

### 2.5 Pruebas en línea

Gestiona evaluaciones técnicas, cognitivas, idiomáticas o personalizadas.

**Capacidades clave**

* Asignación automática o manual
* Integración con proveedores de assessment
* Control de tiempos
* Reglas de avance según resultado
* Consolidación de resultados en la ficha del candidato

### 2.6 Entrevistas agendadas

Orquesta la coordinación entre candidatos e interviewers.

**Capacidades clave**

* Scheduling automático
* Integración con calendarios
* Self-scheduling
* Reagendamiento inteligente
* Scorecards y brief preentrevista

### 2.7 Selección y contratación

Permite cerrar el proceso con evidencia, oferta y traspaso al sistema de RR. HH.

**Capacidades clave**

* Comparación de finalistas
* Generación de oferta
* Aprobaciones de compensación
* Registro de aceptación
* Conversión a contratado
* Handover a HRIS/onboarding

### 2.8 Analítica y gobierno

Hace visible el rendimiento del funnel y la salud del proceso.

**Capacidades clave**

* Time-to-fill
* Conversión por etapa
* Rendimiento por fuente
* SLA de feedback
* Rendimiento de hiring managers
* Auditoría y cumplimiento

---

## 3. Lean Canvas del modelo de negocio

### 3.1 Resumen Lean Canvas

| Bloque                   | Contenido                                                                                                                                           |
| ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------- |
| Problema                 | Procesos de contratación lentos, trabajo manual excesivo, baja colaboración recruiter-manager, mala trazabilidad y uso fragmentado de herramientas. |
| Segmentos de clientes    | Empresas mid-market y enterprise con hiring recurrente, equipos de Talent Acquisition, People Ops y managers distribuidos.                          |
| Propuesta única de valor | ATS colaborativo, automatizado y asistido por IA que acelera la contratación y mejora la calidad de decisión.                                       |
| Solución                 | ATS end-to-end, colaboración en tiempo real, automatización contextual, copiloto de IA, analytics y control del proceso.                            |
| Canales                  | Venta directa B2B, partners HR Tech, integradores, inbound marketing, demos, eventos HR, referrals.                                                 |
| Fuentes de ingresos      | Suscripción SaaS por módulo, por recruiter seat, por volumen de vacantes o empleados, servicios de implantación.                                    |
| Estructura de costes     | Producto e ingeniería, infraestructura cloud, IA/LLM, soporte, ventas, customer success, integraciones y seguridad.                                 |
| Métricas clave           | Time-to-fill, recruiter hours saved, manager response latency, offer acceptance rate, automation rate, adoption.                                    |
| Ventaja injusta          | Decision intelligence + collaboration layer + process integrity engine + historical hiring data + enterprise governance.                            |

### 3.2 Diagrama Lean Canvas

```mermaid
flowchart TB
    A[Problema\nProcesos lentos\nTrabajo manual\nBaja colaboración\nPoca trazabilidad] --> C[Propuesta de Valor\nATS colaborativo, automatizado y con IA]
    B[Segmentos de Clientes\nMid-market\nEnterprise\nTA\nPeople Ops\nHiring Managers] --> C
    C --> D[Solución\nATS end-to-end\nAutomation\nAI Copilot\nDecision Hub\nAnalytics]
    C --> E[Canales\nVenta directa\nPartners\nInbound\nEventos HR]
    D --> F[Fuentes de Ingresos\nSuscripción SaaS\nServicios de implantación\nMódulos premium]
    D --> G[Métricas Clave\nTime-to-fill\nHours saved\nAdoption\nOffer acceptance]
    H[Estructura de Costes\nCloud\nIngeniería\nIA\nSoporte\nVentas] --> F
    I[Ventaja Injusta\nCollaboration layer\nDecision intelligence\nProcess integrity\nGovernance] --> C
```

---

## 4. Tres casos de uso principales con diagramas

## Caso de uso 1. Crear y publicar una vacante

### Objetivo

Permitir que recruiter y hiring manager creen, aprueben y publiquen una vacante en múltiples canales.

### Actores

* Recruiter
* Hiring Manager
* Approver
* Sistema de publicación
* Copiloto de IA

### Flujo resumido

1. Recruiter inicia la vacante.
2. Hiring manager completa requisitos.
3. IA propone borrador de job description.
4. Se envía a aprobación.
5. Se publica en website, job boards y redes.

### Diagrama asociado

```mermaid
flowchart LR
    R[Recruiter] --> A[Crear vacante]
    HM[Hiring Manager] --> B[Definir perfil y requisitos]
    A --> B
    B --> AI[IA redacta y optimiza JD]
    AI --> AP[Aprobación interna]
    AP --> P[Publicación multicanal]
    P --> JB[Job Boards]
    P --> WC[Website Careers]
    P --> SM[Redes Sociales]
```

---

## Caso de uso 2. Revisar postulaciones y ejecutar evaluación inicial

### Objetivo

Permitir revisar candidatos, priorizarlos, enviar pruebas y decidir si avanzan a entrevista.

### Actores

* Recruiter
* Hiring Manager
* Candidate
* Motor de IA
* Sistema de assessments

### Flujo resumido

1. Llegan aplicaciones.
2. El sistema parsea CV y clasifica.
3. IA resume y prioriza perfiles.
4. Recruiter revisa y comparte shortlist.
5. Se asigna prueba en línea si aplica.
6. Se consolidan resultados.
7. Se decide avance o descarte.

### Diagrama asociado

```mermaid
flowchart LR
    C[Candidate] --> A[Aplicación recibida]
    A --> P[Parsing y normalización]
    P --> AI[Resumen y ranking con IA]
    AI --> R[Recruiter revisa]
    R --> HM[Hiring Manager valida shortlist]
    HM --> T[Asignar prueba en línea]
    T --> AS[Assessment Platform]
    AS --> RES[Resultado consolidado]
    RES --> D{¿Avanza?}
    D -->|Sí| IV[Pasar a entrevistas]
    D -->|No| RJ[Rechazo y cierre]
```

---

## Caso de uso 3. Agendar entrevistas, decidir y contratar

### Objetivo

Coordinar entrevistas, centralizar feedback y cerrar la contratación.

### Actores

* Recruiter
* Hiring Manager
* Interviewers
* Candidate
* Motor de scheduling
* HRIS

### Flujo resumido

1. Se agenda entrevista automáticamente.
2. Candidate selecciona horario o acepta propuesta.
3. Panel entrevista y completa scorecards.
4. Se consolida feedback.
5. Se comparan finalistas.
6. Se emite oferta.
7. Si acepta, se marca como contratado y se sincroniza con HRIS.

### Diagrama asociado

```mermaid
flowchart LR
    R[Recruiter] --> S[Scheduling automático]
    C[Candidate] --> S
    S --> I[Entrevistas agendadas]
    I --> P[Panel de entrevistadores]
    P --> F[Feedback y scorecards]
    F --> H[Decision Hub]
    HM[Hiring Manager] --> H
    H --> O[Generar oferta]
    O --> AC{¿Oferta aceptada?}
    AC -->|Sí| HR[Crear contratado y sincronizar HRIS]
    AC -->|No| CL[Reabrir búsqueda o mover finalista]
```

---

## 5. Modelo de datos. Entidades, atributos y relaciones

## 5.1 Entidades principales

### 5.1.1 User

| Atributo   | Tipo     |
| ---------- | -------- |
| id         | UUID     |
| first_name | String   |
| last_name  | String   |
| email      | String   |
| role       | Enum     |
| status     | Enum     |
| created_at | DateTime |
| updated_at | DateTime |

### 5.1.2 Company

| Atributo   | Tipo     |
| ---------- | -------- |
| id         | UUID     |
| name       | String   |
| industry   | String   |
| size_range | Enum     |
| created_at | DateTime |

### 5.1.3 Department

| Atributo    | Tipo   |
| ----------- | ------ |
| id          | UUID   |
| company_id  | UUID   |
| name        | String |
| cost_center | String |

### 5.1.4 JobRequisition

| Atributo          | Tipo     |
| ----------------- | -------- |
| id                | UUID     |
| company_id        | UUID     |
| department_id     | UUID     |
| hiring_manager_id | UUID     |
| recruiter_id      | UUID     |
| title             | String   |
| description       | Text     |
| location          | String   |
| employment_type   | Enum     |
| seniority         | Enum     |
| salary_min        | Decimal  |
| salary_max        | Decimal  |
| status            | Enum     |
| opened_at         | DateTime |
| closed_at         | DateTime |

### 5.1.5 JobPosting

| Atributo           | Tipo     |
| ------------------ | -------- |
| id                 | UUID     |
| requisition_id     | UUID     |
| channel            | Enum     |
| external_reference | String   |
| published_at       | DateTime |
| expires_at         | DateTime |
| status             | Enum     |

### 5.1.6 Candidate

| Atributo      | Tipo     |
| ------------- | -------- |
| id            | UUID     |
| first_name    | String   |
| last_name     | String   |
| email         | String   |
| phone         | String   |
| location      | String   |
| linkedin_url  | String   |
| portfolio_url | String   |
| source        | Enum     |
| created_at    | DateTime |

### 5.1.7 Application

| Atributo        | Tipo     |
| --------------- | -------- |
| id              | UUID     |
| candidate_id    | UUID     |
| requisition_id  | UUID     |
| source_channel  | Enum     |
| current_stage   | Enum     |
| status          | Enum     |
| applied_at      | DateTime |
| reviewed_at     | DateTime |
| rejected_reason | String   |

### 5.1.8 Resume

| Atributo     | Tipo     |
| ------------ | -------- |
| id           | UUID     |
| candidate_id | UUID     |
| file_url     | String   |
| parsed_text  | Text     |
| parsed_json  | JSON     |
| uploaded_at  | DateTime |

### 5.1.9 Assessment

| Atributo       | Tipo     |
| -------------- | -------- |
| id             | UUID     |
| application_id | UUID     |
| provider       | String   |
| type           | Enum     |
| assigned_at    | DateTime |
| completed_at   | DateTime |
| score          | Decimal  |
| result         | Enum     |
| report_url     | String   |

### 5.1.10 Interview

| Atributo        | Tipo     |
| --------------- | -------- |
| id              | UUID     |
| application_id  | UUID     |
| interview_type  | Enum     |
| stage           | String   |
| scheduled_start | DateTime |
| scheduled_end   | DateTime |
| location_mode   | Enum     |
| meeting_url     | String   |
| status          | Enum     |

### 5.1.11 InterviewParticipant

| Atributo         | Tipo |
| ---------------- | ---- |
| id               | UUID |
| interview_id     | UUID |
| user_id          | UUID |
| participant_role | Enum |

### 5.1.12 Scorecard

| Atributo       | Tipo     |
| -------------- | -------- |
| id             | UUID     |
| interview_id   | UUID     |
| interviewer_id | UUID     |
| recommendation | Enum     |
| overall_score  | Decimal  |
| summary        | Text     |
| submitted_at   | DateTime |

### 5.1.13 ScorecardCriterion

| Atributo        | Tipo    |
| --------------- | ------- |
| id              | UUID    |
| scorecard_id    | UUID    |
| competency_name | String  |
| rating          | Decimal |
| comment         | Text    |

### 5.1.14 Offer

| Atributo       | Tipo     |
| -------------- | -------- |
| id             | UUID     |
| application_id | UUID     |
| base_salary    | Decimal  |
| bonus          | Decimal  |
| equity         | Decimal  |
| currency       | String   |
| status         | Enum     |
| generated_at   | DateTime |
| accepted_at    | DateTime |

### 5.1.15 Hire

| Atributo             | Tipo     |
| -------------------- | -------- |
| id                   | UUID     |
| application_id       | UUID     |
| offer_id             | UUID     |
| employee_external_id | String   |
| hired_at             | DateTime |
| start_date           | Date     |

### 5.1.16 Comment

| Atributo       | Tipo     |
| -------------- | -------- |
| id             | UUID     |
| application_id | UUID     |
| author_user_id | UUID     |
| body           | Text     |
| visibility     | Enum     |
| created_at     | DateTime |

### 5.1.17 AuditLog

| Atributo      | Tipo     |
| ------------- | -------- |
| id            | UUID     |
| actor_user_id | UUID     |
| entity_type   | String   |
| entity_id     | UUID     |
| action        | String   |
| payload       | JSON     |
| created_at    | DateTime |

### 5.1.18 AIRecommendation

| Atributo            | Tipo     |
| ------------------- | -------- |
| id                  | UUID     |
| application_id      | UUID     |
| recommendation_type | Enum     |
| summary             | Text     |
| confidence_score    | Decimal  |
| explanation         | Text     |
| created_at          | DateTime |

## 5.2 Relaciones principales

* Company 1..N Department
* Company 1..N JobRequisition
* Department 1..N JobRequisition
* User 1..N JobRequisition como recruiter
* User 1..N JobRequisition como hiring manager
* JobRequisition 1..N JobPosting
* Candidate 1..N Application
* JobRequisition 1..N Application
* Candidate 1..N Resume
* Application 1..N Assessment
* Application 1..N Interview
* Interview 1..N InterviewParticipant
* Interview 1..N Scorecard
* Scorecard 1..N ScorecardCriterion
* Application 0..1 Offer
* Application 0..1 Hire
* Application 1..N Comment
* Application 1..N AIRecommendation

## 5.3 Diagrama del modelo de datos

```mermaid
erDiagram
    COMPANY ||--o{ DEPARTMENT : has
    COMPANY ||--o{ JOB_REQUISITION : owns
    DEPARTMENT ||--o{ JOB_REQUISITION : groups
    USER ||--o{ JOB_REQUISITION : recruiter
    USER ||--o{ JOB_REQUISITION : hiring_manager
    JOB_REQUISITION ||--o{ JOB_POSTING : publishes
    CANDIDATE ||--o{ APPLICATION : submits
    JOB_REQUISITION ||--o{ APPLICATION : receives
    CANDIDATE ||--o{ RESUME : owns
    APPLICATION ||--o{ ASSESSMENT : includes
    APPLICATION ||--o{ INTERVIEW : includes
    INTERVIEW ||--o{ INTERVIEW_PARTICIPANT : has
    INTERVIEW ||--o{ SCORECARD : generates
    SCORECARD ||--o{ SCORECARD_CRITERION : details
    APPLICATION ||--o| OFFER : may_receive
    APPLICATION ||--o| HIRE : may_become
    APPLICATION ||--o{ COMMENT : contains
    APPLICATION ||--o{ AI_RECOMMENDATION : receives
```

---

## 6. Diseño del sistema a alto nivel

## 6.1 Explicación del diseño

El sistema está diseñado con una arquitectura modular orientada a dominio. Esto permite evolucionar funcionalidades clave sin bloquear escalabilidad, integraciones ni gobierno enterprise.

### Capas principales

#### 1. Experience Layer

Interfaces para recruiters, hiring managers, interviewers, candidatos y admins.

#### 2. Application Layer

Servicios de negocio que orquestan flujos centrales:

* gestión de vacantes
* publicación
* aplicaciones
* screening
* assessments
* scheduling
* entrevistas
* ofertas
* contratación
* analítica
* colaboración

#### 3. AI & Automation Layer

Incluye copiloto, motor de recomendaciones, clasificación, generación de contenido, workflow engine y reglas contextuales.

#### 4. Integration Layer

Conectores con:

* job boards
* website careers
* email y calendarios
* herramientas de assessment
* HRIS
* proveedores de firma
* mensajería

#### 5. Data Layer

Persistencia transaccional, almacenamiento documental, eventos, búsqueda y analítica.

#### 6. Governance & Security Layer

Autenticación, autorización, auditoría, observabilidad, políticas de IA, cumplimiento y trazabilidad.

## 6.2 Principios arquitectónicos

* API-first
* Event-driven en flujos críticos
* Separación entre datos transaccionales y analíticos
* IA encapsulada detrás de servicios gobernados
* Integraciones desacopladas
* Escalabilidad por módulos

## 6.3 Diagrama de arquitectura a alto nivel

```mermaid
flowchart TB
    subgraph UX[Experience Layer]
        RUI[Recruiter UI]
        HMUI[Hiring Manager UI]
        IUI[Interviewer UI]
        CUI[Candidate Portal]
        AUI[Admin Console]
    end

    subgraph APP[Application Layer]
        JR[Job Requisition Service]
        JP[Job Publishing Service]
        AP[Application Service]
        AS[Assessment Service]
        IS[Interview Service]
        OS[Offer Service]
        HS[Hiring Service]
        CS[Collaboration Service]
        AN[Analytics Service]
    end

    subgraph AI[AI and Automation Layer]
        COP[AI Copilot]
        REC[Recommendation Engine]
        WF[Workflow Engine]
        INT[Process Integrity Engine]
    end

    subgraph INTG[Integration Layer]
        JOBS[Job Boards APIs]
        CAREER[Careers Site]
        CAL[Calendar and Email]
        TEST[Assessment Providers]
        HRIS[HRIS and Onboarding]
        SIGN[E-signature]
    end

    subgraph DATA[Data Layer]
        DB[(Transactional DB)]
        SRCH[(Search Index)]
        DWH[(Analytics Warehouse)]
        EVT[(Event Bus)]
        DOC[(Document Storage)]
    end

    subgraph GOV[Governance and Security]
        AUTH[Auth and RBAC]
        AUD[Audit Log]
        OBS[Observability]
        AIP[AI Policy Controls]
    end

    RUI --> APP
    HMUI --> APP
    IUI --> APP
    CUI --> APP
    AUI --> APP

    APP --> AI
    APP --> DATA
    APP --> INTG
    APP --> GOV
    AI --> DATA
    AI --> GOV
    INTG --> DATA
```

---

## 7. Diagrama C4 con profundidad en un componente

Se profundiza en el componente **Application & Screening Service**, porque es uno de los puntos con mayor impacto en eficiencia, colaboración e IA.

## 7.1 C4. Nivel Contexto

```mermaid
flowchart TB
    U1[Recruiter]
    U2[Hiring Manager]
    U3[Candidate]
    U4[Interviewer]
    LTI[LTI ATS Platform]
    J[Job Boards]
    C[Calendar and Email]
    A[Assessment Providers]
    H[HRIS]

    U1 --> LTI
    U2 --> LTI
    U3 --> LTI
    U4 --> LTI
    LTI --> J
    LTI --> C
    LTI --> A
    LTI --> H
```

## 7.2 C4. Nivel Contenedores

```mermaid
flowchart LR
    UI[Web and Mobile UIs] --> API[API Gateway]
    API --> APP[ATS Core Services]
    API --> AI[AI Services]
    APP --> DB[(Transactional DB)]
    APP --> EVT[(Event Bus)]
    APP --> IDX[(Search Index)]
    APP --> DWH[(Analytics Warehouse)]
    APP --> EXT[External Integrations]
    AI --> LLM[LLM and ML Providers]
```

## 7.3 C4. Nivel Componentes del Application & Screening Service

```mermaid
flowchart TB
    UI[Recruiter UI] --> API[Application API]
    API --> ORCH[Application Orchestrator]
    ORCH --> PARSE[Resume Parsing Adapter]
    ORCH --> MATCH[Candidate Matching Engine]
    ORCH --> RANK[Screening and Ranking Engine]
    ORCH --> RULES[Eligibility Rules Engine]
    ORCH --> SHORT[Shortlist Manager]
    ORCH --> COLLAB[Reviewer Collaboration Module]
    ORCH --> AIREC[AI Recommendation Adapter]
    ORCH --> REPO[(Application Repository)]
    ORCH --> EVT[Event Publisher]

    AIREC --> LLM[LLM Service]
    PARSE --> DOC[(Resume Storage)]
    REPO --> DB[(Applications DB)]
    EVT --> BUS[(Event Bus)]
    COLLAB --> NOTIF[Notification Service]
```

## 7.4 Explicación del componente seleccionado

### Application API

Expone operaciones para recibir, consultar, actualizar y mover aplicaciones en el pipeline.

### Application Orchestrator

Coordina el flujo completo de una aplicación, desde el alta hasta la decisión de avance.

### Resume Parsing Adapter

Recibe archivos CV y los transforma en datos estructurados.

### Candidate Matching Engine

Calcula afinidad entre perfil del candidato y requisitos de la vacante.

### Screening and Ranking Engine

Aplica lógica híbrida basada en reglas, señales históricas y recomendaciones de IA.

### Eligibility Rules Engine

Valida knockout criteria, por ejemplo ubicación, permisos de trabajo, skills obligatorias o disponibilidad.

### Shortlist Manager

Construye y mantiene la shortlist compartida entre recruiter y hiring manager.

### Reviewer Collaboration Module

Gestiona comentarios, decisiones parciales, menciones y trazabilidad durante la revisión.

### AI Recommendation Adapter

Solicita a los servicios de IA resúmenes, clasificación y explicación de recomendaciones.

### Application Repository

Gestiona persistencia y consulta transaccional de aplicaciones.

### Event Publisher

Publica eventos de dominio para activar notificaciones, analytics, scheduling o nuevas automatizaciones.

---

## 8. Recomendaciones de evolución del sistema

### Fase 1. MVP competitivo

* Creación de vacantes
* Publicación multicanal
* Recepción y revisión de candidaturas
* Assessments integrados
* Scheduling
* Feedback estructurado
* Contratación final
* IA en redacción de vacantes, screening y preparación de entrevistas

### Fase 2. Diferenciación fuerte

* Candidate Decision Hub
* Hiring Manager OS
* Process Integrity Engine
* Automatización contextual avanzada
* Forecasting y analytics predictivo

### Fase 3. Ventaja de categoría

* Agentes especializados por flujo
* Benchmarking interorganizacional anonimizado
* Talent rediscovery avanzado
* Recomendaciones de estructura de proceso según outcomes

---

## 9. Conclusión

LTI ATS no debe concebirse solo como una herramienta para almacenar candidatos y moverlos entre etapas. Debe convertirse en una plataforma que reduzca trabajo operativo, mejore coordinación entre actores, aumente calidad de decisión y permita escalar contratación con control, velocidad y trazabilidad.

La combinación de colaboración nativa, automatización contextual, IA explicable y arquitectura modular posiciona a LTI ATS como una propuesta con capacidad real de superar a los ATS actuales del mercado.
