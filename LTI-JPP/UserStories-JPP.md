# Entregable de Producto. Sistema de Gestión de Candidatos

## 1. User Stories

A partir del PRD del sistema de gestión de candidatos, se definieron las siguientes 5 user stories base:

1. **Como recruiter, quiero crear y publicar una vacante en múltiples canales desde un único flujo para reducir el tiempo operativo y ampliar el alcance de candidatos cualificados.**

2. **Como recruiter, quiero revisar y priorizar candidaturas con ayuda de screening asistido por IA para identificar más rápido a los perfiles con mejor ajuste al puesto.**

3. **Como hiring manager, quiero colaborar en la validación de candidatos mediante comentarios y shortlist compartida para tomar decisiones de selección con mayor rapidez y trazabilidad.**

4. **Como recruiter, quiero asignar pruebas en línea y consolidar sus resultados en la ficha del candidato para evaluar objetivamente a los postulantes antes de avanzar a entrevista.**

5. **Como recruiter, quiero coordinar entrevistas con scheduling automático y scorecards estructurados para agilizar el proceso y asegurar feedback consistente de todos los entrevistadores.**

---

## 2. Backlog de Producto Priorizado

### 2.1 Criterio de priorización aplicado

Se priorizó considerando:

- impacto directo en la operación diaria del recruiter,
- capacidad de activar el funnel de contratación de punta a punta,
- dependencia entre módulos,
- foco especial en:
  - publicación de vacantes,
  - pruebas en línea,
  - coordinación de entrevistas.

### 2.2 Backlog de Producto

| Prioridad | ID | Épica | Ítem de backlog | Tipo | Usuario principal | Valor de negocio |
|---|---:|---|---|---|---|---|
| P1 | PB-01 | Gestión de vacantes | Crear vacante con campos estructurados | Historia | Recruiter | Permite iniciar el proceso de contratación de forma ordenada |
| P1 | PB-02 | Gestión de vacantes | Definir perfil del puesto: skills, ubicación, salario y modalidad | Historia | Recruiter / Hiring Manager | Mejora calidad de la vacante y precisión del matching |
| P1 | PB-03 | Gestión de vacantes | Redacción asistida por IA de job description | Historia | Recruiter | Reduce tiempo operativo y acelera publicación |
| P1 | PB-04 | Publicación | Publicar vacante en múltiples canales desde un único flujo | Historia | Recruiter | Maximiza alcance y reduce trabajo manual |
| P1 | PB-05 | Publicación | Seleccionar canales de publicación: job boards, web corporativa y redes | Historia | Recruiter | Permite distribución controlada por canal |
| P1 | PB-06 | Publicación | Registrar tracking por fuente de candidatos | Historia | Recruiter | Permite medir rendimiento de canales |
| P1 | PB-07 | Aplicaciones | Recibir postulaciones en una bandeja unificada | Historia | Recruiter | Centraliza la operación de revisión |
| P1 | PB-08 | Aplicaciones | Parsing automático de CV | Historia | Recruiter | Ahorra tiempo y estructura información de candidatos |
| P1 | PB-09 | Aplicaciones | Detección de candidatos duplicados | Historia | Recruiter | Evita reprocesos e inconsistencias |
| P1 | PB-10 | Revisión | Screening inicial y priorización de candidatos | Historia | Recruiter | Acelera shortlist inicial |
| P2 | PB-11 | Revisión | Ranking explicable asistido por IA | Historia | Recruiter / Hiring Manager | Mejora calidad y transparencia de decisión |
| P2 | PB-12 | Revisión | Compartir shortlist con hiring manager | Historia | Recruiter | Facilita colaboración y validación |
| P2 | PB-13 | Assessments | Asignar pruebas en línea manualmente a candidatos | Historia | Recruiter | Habilita evaluación objetiva inicial |
| P2 | PB-14 | Assessments | Asignar pruebas en línea automáticamente por etapa o tipo de vacante | Historia | Recruiter | Reduce operación manual |
| P2 | PB-15 | Assessments | Integración con proveedores de assessment | Historia técnica / funcional | Sistema / Recruiter | Hace viable el flujo de evaluación |
| P2 | PB-16 | Assessments | Controlar tiempos y estado de pruebas enviadas | Historia | Recruiter | Permite seguimiento operativo |
| P2 | PB-17 | Assessments | Consolidar resultados de pruebas en la ficha del candidato | Historia | Recruiter / Hiring Manager | Centraliza evidencia para decisión |
| P2 | PB-18 | Assessments | Definir reglas de avance según resultado obtenido | Historia | Recruiter | Estandariza criterios de avance |
| P1 | PB-19 | Entrevistas | Agendar entrevistas desde la ficha del candidato | Historia | Recruiter | Reduce fricción en coordinación |
| P1 | PB-20 | Entrevistas | Scheduling automático con disponibilidad de participantes | Historia | Recruiter | Reduce tiempos de coordinación |
| P1 | PB-21 | Entrevistas | Integración con calendarios corporativos | Historia técnica / funcional | Recruiter / Interviewers | Hace posible el scheduling automático |
| P1 | PB-22 | Entrevistas | Enviar invitaciones de entrevista a candidato y entrevistadores | Historia | Recruiter | Asegura comunicación centralizada |
| P2 | PB-23 | Entrevistas | Permitir self-scheduling por parte del candidato | Historia | Candidate / Recruiter | Mejora experiencia y reduce intercambio manual |
| P2 | PB-24 | Entrevistas | Reagendamiento inteligente de entrevistas | Historia | Recruiter | Disminuye cancelaciones y tiempos muertos |
| P2 | PB-25 | Entrevistas | Crear scorecards estructurados por entrevista | Historia | Interviewer / Recruiter | Estandariza feedback |
| P2 | PB-26 | Entrevistas | Disponibilizar brief preentrevista al panel | Historia | Interviewer | Mejora preparación y consistencia |
| P2 | PB-27 | Colaboración | Registrar feedback y comentarios sobre candidatos | Historia | Recruiter / Hiring Manager / Interviewer | Mejora trazabilidad |
| P3 | PB-28 | Selección | Comparar candidatos finalistas | Historia | Hiring Manager / Recruiter | Mejora decisión final |
| P3 | PB-29 | Oferta y contratación | Generar oferta laboral | Historia | Recruiter | Permite cierre del proceso |
| P3 | PB-30 | Analítica | Visualizar rendimiento por fuente | Historia | Recruiter / Admin | Optimiza inversión en canales |
| P3 | PB-31 | Analítica | Medir time-to-fill y conversión por etapa | Historia | Recruiter / Leadership | Permite gestión del funnel |

### 2.3 Backlog ordenado por foco prioritario solicitado

#### Prioridad alta. Publicación de vacantes

1. **PB-01** Crear vacante con campos estructurados  
2. **PB-02** Definir perfil del puesto  
3. **PB-03** Redacción asistida por IA de la vacante  
4. **PB-04** Publicar vacante en múltiples canales  
5. **PB-05** Seleccionar canales de publicación  
6. **PB-06** Tracking por fuente  

#### Prioridad alta. Coordinación de entrevistas

7. **PB-19** Agendar entrevistas desde la ficha del candidato  
8. **PB-20** Scheduling automático  
9. **PB-21** Integración con calendarios  
10. **PB-22** Envío de invitaciones  
11. **PB-23** Self-scheduling  
12. **PB-24** Reagendamiento inteligente  
13. **PB-25** Scorecards estructurados  
14. **PB-26** Brief preentrevista  

#### Prioridad alta-media. Pruebas en línea

15. **PB-13** Asignación manual de pruebas  
16. **PB-15** Integración con proveedores de assessment  
17. **PB-16** Seguimiento de tiempos y estado  
18. **PB-17** Consolidación de resultados en ficha del candidato  
19. **PB-18** Reglas de avance según resultado  
20. **PB-14** Asignación automática de pruebas  

#### Prioridad media. Recepción y revisión de candidaturas

21. **PB-07** Bandeja unificada de postulaciones  
22. **PB-08** Parsing de CV  
23. **PB-09** Detección de duplicados  
24. **PB-10** Screening inicial  
25. **PB-11** Ranking explicable con IA  
26. **PB-12** Compartir shortlist con hiring manager  
27. **PB-27** Registrar feedback y comentarios  

#### Prioridad media-baja. Cierre y analítica

28. **PB-28** Comparar finalistas  
29. **PB-29** Generar oferta laboral  
30. **PB-30** Visualizar rendimiento por fuente  
31. **PB-31** Medir time-to-fill y conversión por etapa  

### 2.4 Recomendación de releases

#### Release 1. MVP operativo recruiter
- PB-01 a PB-10
- PB-19 a PB-22
- PB-13, PB-15, PB-16, PB-17

Con esto se habilita un flujo usable de:
**crear vacante -> publicar -> recibir candidatos -> revisar -> asignar prueba -> coordinar entrevista**

#### Release 2. Optimización y automatización
- PB-11, PB-12
- PB-14, PB-18
- PB-23, PB-24, PB-25, PB-26, PB-27

#### Release 3. Cierre y mejora continua
- PB-28, PB-29, PB-30, PB-31

### 2.5 Observaciones de Product Owner

La lógica de priorización recomendada es:

1. Primero activar el flujo de entrada: vacante y publicación.  
2. Luego reducir carga operativa del recruiter: scheduling y evaluaciones.  
3. Después mejorar calidad de decisión: IA, shortlist, scorecards y reglas automáticas.  
4. Finalmente optimizar con analítica y cierre avanzado.  

---

## 3. Tickets de trabajo técnicos

### 3.1 User Story objetivo

**Como recruiter, quiero crear y publicar una vacante en múltiples canales desde un único flujo para reducir el tiempo operativo y ampliar el alcance de candidatos cualificados.**

### 3.2 Objetivo técnico de la historia

Construir un flujo unificado que permita al recruiter:

1. crear una vacante,
2. completar su información estructurada,
3. validarla,
4. publicarla en varios canales,
5. guardar el estado y trazabilidad de la publicación.

### 3.3 Tickets técnicos por avance de implementación

## Fase 1. Base de datos y modelo de dominio

### TKT-01. Crear esquema de datos para Job Requisition
**Tipo:** Backend / Base de datos  
**Descripción:**  
Crear la entidad `JobRequisition` con los campos necesarios para soportar la creación de vacantes.  
**Incluye:**
- tabla/modelo `job_requisition`
- campos: `id`, `company_id`, `department_id`, `hiring_manager_id`, `recruiter_id`, `title`, `description`, `location`, `employment_type`, `seniority`, `salary_min`, `salary_max`, `status`, `opened_at`, `closed_at`
- índices por `status`, `department_id`, `recruiter_id`
- timestamps y soft delete si aplica  
**Dependencias:** ninguna  
**Resultado esperado:** estructura persistente para almacenar vacantes.

### TKT-02. Crear esquema de datos para Job Posting
**Tipo:** Backend / Base de datos  
**Descripción:**  
Crear la entidad `JobPosting` para registrar publicaciones por canal.  
**Incluye:**
- tabla/modelo `job_posting`
- campos: `id`, `requisition_id`, `channel`, `external_reference`, `published_at`, `expires_at`, `status`
- relación 1:N entre requisición y publicaciones
- índice por `requisition_id` y `channel`  
**Dependencias:** TKT-01  
**Resultado esperado:** capacidad de registrar múltiples publicaciones por vacante.

### TKT-03. Definir enums y catálogos de negocio
**Tipo:** Backend  
**Descripción:**  
Implementar enums reutilizables para:
- `job_requisition.status`
- `job_posting.channel`
- `job_posting.status`
- `employment_type`
- `seniority`  
**Dependencias:** TKT-01, TKT-02  
**Resultado esperado:** consistencia de reglas de negocio y validaciones.

## Fase 2. API y lógica de creación de vacantes

### TKT-04. Implementar endpoint de creación de vacante
**Tipo:** Backend / API  
**Descripción:**  
Crear endpoint `POST /job-requisitions` para alta de vacante.  
**Incluye:**
- validación de payload
- persistencia de requisición
- estado inicial `draft`
- asociación con recruiter autenticado  
**Dependencias:** TKT-01, TKT-03  
**Resultado esperado:** alta de vacante desde cliente web.

### TKT-05. Implementar endpoint de edición y guardado borrador
**Tipo:** Backend / API  
**Descripción:**  
Crear endpoint `PATCH /job-requisitions/{id}` para edición incremental de vacantes.  
**Incluye:**
- actualización parcial
- validaciones por campo
- auditoría de cambios
- control de concurrencia básico si aplica  
**Dependencias:** TKT-04  
**Resultado esperado:** soporte para flujo de edición en varios pasos.

### TKT-06. Implementar reglas de validación previas a publicación
**Tipo:** Backend  
**Descripción:**  
Crear servicio de validación que verifique que la vacante tiene la información mínima obligatoria antes de ser publicada.  
**Reglas sugeridas:**
- título obligatorio
- descripción obligatoria
- ubicación obligatoria
- tipo de empleo obligatorio
- recruiter asignado
- al menos un canal seleccionado  
**Dependencias:** TKT-04, TKT-05  
**Resultado esperado:** control de integridad antes del publish.

## Fase 3. Frontend del flujo unificado

### TKT-07. Construir formulario UI de creación de vacante
**Tipo:** Frontend  
**Descripción:**  
Desarrollar pantalla/formulario de creación de vacante para recruiter.  
**Incluye:**
- campos estructurados
- validaciones client-side
- estados loading, error y success
- guardado borrador  
**Dependencias:** TKT-04, TKT-05  
**Resultado esperado:** recruiter puede crear una vacante desde la interfaz.

### TKT-08. Construir wizard o flujo paso a paso de publicación
**Tipo:** Frontend  
**Descripción:**  
Implementar experiencia unificada en pasos:
1. datos de vacante
2. descripción
3. selección de canales
4. revisión y confirmación  
**Dependencias:** TKT-07  
**Resultado esperado:** experiencia guiada y simple para publicar desde un único flujo.

### TKT-09. Implementar pantalla de revisión previa a publicación
**Tipo:** Frontend  
**Descripción:**  
Construir vista resumen con:
- datos clave de vacante
- canales seleccionados
- validaciones pendientes
- acción de publicar  
**Dependencias:** TKT-06, TKT-08  
**Resultado esperado:** reducción de errores de publicación.

## Fase 4. Publicación multicanal

### TKT-10. Diseñar contrato de integración para canales de publicación
**Tipo:** Backend / Arquitectura  
**Descripción:**  
Definir interfaz estándar para publicar en distintos canales.  
**Incluye:**
- método `publish(jobRequisition, channelConfig)`
- respuesta normalizada
- manejo de errores homogéneo
- soporte para `external_reference`  
**Dependencias:** TKT-02  
**Resultado esperado:** arquitectura desacoplada para múltiples canales.

### TKT-11. Implementar adaptador de publicación al portal corporativo
**Tipo:** Backend / Integración  
**Descripción:**  
Crear primer adaptador para publicar vacantes en el careers site.  
**Incluye:**
- transformación de datos
- llamada al endpoint del portal
- persistencia de respuesta
- reintentos básicos  
**Dependencias:** TKT-10  
**Resultado esperado:** primer canal operativo.

### TKT-12. Implementar adaptador de publicación a job boards
**Tipo:** Backend / Integración  
**Descripción:**  
Construir integración base con job boards externos mediante API o conector mockeado en entorno inicial.  
**Incluye:**
- mapper de payload
- autenticación con proveedor
- manejo de error por canal
- guardado de `external_reference`  
**Dependencias:** TKT-10  
**Resultado esperado:** capacidad de publicar en bolsa externa.

### TKT-13. Implementar adaptador de publicación a redes sociales
**Tipo:** Backend / Integración  
**Descripción:**  
Construir integración o mecanismo de salida para publicación en redes sociales.  
**Puede resolverse en MVP como:**
- publicación directa por API, o
- generación de asset/copy listo para publicar manualmente  
**Dependencias:** TKT-10  
**Resultado esperado:** tercer canal soportado según estrategia MVP.

### TKT-14. Implementar endpoint de publicación multicanal
**Tipo:** Backend / API  
**Descripción:**  
Crear endpoint `POST /job-requisitions/{id}/publish` que:
- valide requisición
- reciba canales seleccionados
- cree registros `JobPosting`
- ejecute publicación por canal
- devuelva resultado consolidado  
**Dependencias:** TKT-06, TKT-11, TKT-12, TKT-13  
**Resultado esperado:** publicación unificada desde un solo punto.

## Fase 5. Seguimiento de progreso y trazabilidad

### TKT-15. Implementar estados de progreso del flujo de vacante
**Tipo:** Backend / Frontend  
**Descripción:**  
Definir y exponer estados de avance del flujo.  
**Estados sugeridos:**
- draft
- ready_for_review
- ready_to_publish
- publishing
- partially_published
- published
- failed  
**Dependencias:** TKT-05, TKT-14  
**Resultado esperado:** visibilidad del progreso de cada vacante y de la publicación por canal.

### TKT-16. Mostrar progreso de publicación por canal en UI
**Tipo:** Frontend  
**Descripción:**  
Agregar componente visual de avance que muestre para cada canal:
- pendiente
- en proceso
- publicado
- error  
**Dependencias:** TKT-15  
**Resultado esperado:** recruiter puede entender rápidamente el estado real de la publicación.

### TKT-17. Registrar auditoría de acciones de creación y publicación
**Tipo:** Backend  
**Descripción:**  
Persistir eventos en `AuditLog` para:
- creación de vacante
- edición
- selección de canales
- publicación iniciada
- publicación exitosa o fallida  
**Dependencias:** TKT-04, TKT-05, TKT-14  
**Resultado esperado:** trazabilidad completa del flujo.

## Fase 6. Tracking y observabilidad

### TKT-18. Registrar source tracking por canal de publicación
**Tipo:** Backend  
**Descripción:**  
Persistir metadata de tracking por canal para posterior atribución de candidatos.  
**Incluye:**
- source id
- campaign params si aplica
- canal origen
- referencia externa  
**Dependencias:** TKT-02, TKT-14  
**Resultado esperado:** capacidad analítica por fuente.

### TKT-19. Exponer endpoint de consulta del estado de publicación
**Tipo:** Backend / API  
**Descripción:**  
Crear endpoint para consultar estado detallado de la vacante y publicaciones asociadas.  
**Ejemplo:** `GET /job-requisitions/{id}/publishing-status`  
**Dependencias:** TKT-15, TKT-18  
**Resultado esperado:** soporte a UI, soporte y debugging.

### TKT-20. Instrumentar logs, métricas y alertas básicas
**Tipo:** DevOps / Backend  
**Descripción:**  
Agregar observabilidad para:
- tiempo de publicación
- errores por canal
- tasa de éxito por publicación
- cantidad de vacantes creadas/publicadas  
**Dependencias:** TKT-14  
**Resultado esperado:** monitoreo operativo del flujo.

## Fase 7. Seguridad, permisos y calidad

### TKT-21. Implementar control de permisos para crear y publicar vacantes
**Tipo:** Backend / Seguridad  
**Descripción:**  
Validar que solo usuarios con rol recruiter o permisos habilitados puedan crear, editar y publicar vacantes.  
**Dependencias:** TKT-04, TKT-14  
**Resultado esperado:** seguridad del flujo.

### TKT-22. Crear pruebas unitarias del dominio de vacantes y publicación
**Tipo:** QA técnica / Backend  
**Descripción:**  
Cubrir:
- validaciones
- transición de estados
- creación de registros
- errores de publicación por canal  
**Dependencias:** TKT-06, TKT-14, TKT-15  
**Resultado esperado:** cobertura mínima del core funcional.

### TKT-23. Crear pruebas de integración para canales de publicación
**Tipo:** QA técnica  
**Descripción:**  
Validar integración entre API y adaptadores de:
- careers site
- job boards
- redes sociales o conector MVP  
**Dependencias:** TKT-11, TKT-12, TKT-13  
**Resultado esperado:** reducción de riesgo en despliegue.

### TKT-24. Crear pruebas E2E del flujo recruiter
**Tipo:** QA / Frontend  
**Descripción:**  
Automatizar escenario:
- crear vacante
- guardar borrador
- seleccionar canales
- publicar
- visualizar estado final  
**Dependencias:** TKT-08, TKT-09, TKT-14, TKT-16  
**Resultado esperado:** validación completa de negocio.

### 3.4 Orden sugerido de ejecución

#### Sprint / avance 1. Fundaciones
- TKT-01
- TKT-02
- TKT-03
- TKT-04
- TKT-05
- TKT-07

#### Sprint / avance 2. Flujo usable
- TKT-06
- TKT-08
- TKT-09
- TKT-10
- TKT-11
- TKT-14

#### Sprint / avance 3. Multicanal real
- TKT-12
- TKT-13
- TKT-15
- TKT-16
- TKT-18
- TKT-19

#### Sprint / avance 4. Hardening
- TKT-17
- TKT-20
- TKT-21
- TKT-22
- TKT-23
- TKT-24

### 3.5 Resultado esperado al cierre de la historia

Al terminar estos tickets, el sistema debería permitir que un recruiter:

- cree una vacante desde UI,
- la guarde y edite,
- seleccione varios canales,
- publique desde un solo flujo,
- vea el progreso por canal,
- disponga de trazabilidad y tracking de resultados.

### 3.6 Recomendación de implementación incremental

#### Incremento 1
- creación de vacante,
- validación,
- publicación en 1 canal real y 1 canal mock,
- estado de publicación.

#### Incremento 2
- publicación multicanal completa,
- tracking por fuente,
- observabilidad,
- recuperación ante errores parciales.
