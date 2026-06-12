# LTI — Historias de Usuario

> Backlog de producto derivado del PRD [`LTI-JAL.md`](./LTI-JAL.md).
> Autor: **José Ángel Labbad** · Asistente de IA: **Claude (Anthropic)** — prompts en [`prompts.md`](./prompts.md).

---

## Cómo leer este documento

Cada historia sigue el formato **Como _\<rol\>_ quiero _\<objetivo\>_ para _\<beneficio\>_**, e incluye prioridad, fase, estimación, criterios de aceptación (Gherkin), riesgos y valor de negocio. Las historias se han redactado siguiendo **INVEST** (ver más abajo) y ninguna supera las **3 jornadas** de implementación.

### Roles (actores)

| Rol | Descripción |
|---|---|
| **Reclutador** | Crea y gestiona vacantes y candidatos. Usuario principal del día a día. |
| **Hiring Manager** | Aprueba vacantes/ofertas y evalúa candidatos. |
| **Candidato** | Aplica a vacantes y realiza pruebas. Usuario externo. |
| **Admin** | Administra la organización, usuarios y configuración (multi-tenant). |
| **Sistema / Servicio IA** | Actor no humano: parsing, scoring, automatizaciones, notificaciones. |

### Esquema de prioridad — MoSCoW

| Prioridad | Significado |
|---|---|
| **Must** | Imprescindible: sin esta historia el flujo núcleo del sistema **no funciona**. |
| **Should** | Importante para una experiencia completa, pero el flujo puede operar sin ella temporalmente. |
| **Could** | Deseable; aporta valor incremental. Se aborda si hay capacidad. |
| **Won't (now)** | Fuera del alcance de planificación actual; documentada para el futuro. |

### Fases de entrega

- **Fase 1 — MVP:** flujo extremo a extremo que valida la propuesta de valor (CU-1, CU-2, CU-3).
- **Fase 2 — Crecimiento:** integraciones externas, pruebas online, analítica, notificaciones.
- **Fase 3 — Diferenciación/escala:** automatización sin código, compliance avanzado, versionado.

### Estimación (story points, Fibonacci)

| Puntos | Esfuerzo aproximado |
|---|---|
| **1** | < 1 jornada |
| **2** | 1–2 jornadas |
| **3** | 2–3 jornadas (máximo permitido) |

### Cumplimiento INVEST

- **I**ndependiente: cada historia incluye una línea de *Dependencias* explícita cuando aplica; el orden sugerido evita bloqueos.
- **N**egociable: describen el *qué* y el *porqué*, no la implementación cerrada.
- **V**aliosa: cada historia declara su *Valor de negocio*.
- **E**stimable: alcance acotado, con criterios de aceptación claros → estimables en 1/2/3 puntos.
- **S**mall (pequeña): ninguna excede 3 puntos (2–3 días).
- **T**esteable: criterios de aceptación en formato **Dado / Cuando / Entonces** verificables.

---

## Mapa de épicas (trazabilidad con el PRD)

| Épica | Función PRD | Caso de uso |
|---|---|---|
| **E0 — Cimientos técnicos** | Arquitectura, Auth & RBAC, multi-tenant | Transversal |
| **E1 — Gestión de vacantes** | F1 | CU-1 |
| **E2 — Asistente de IA (descripciones)** | F2 | CU-1 |
| **E3 — Multiposting / Publicación** | F3 | CU-1 |
| **E4 — Recepción y parsing de candidaturas** | F4 | CU-2 |
| **E5 — Cribado y ranking con IA** | F5 | CU-2 |
| **E6 — Pipeline configurable (Kanban)** | F6 | CU-2 |
| **E7 — Pruebas y evaluaciones online** | F7 | CU-2 |
| **E8 — Programación de entrevistas** | F8 | CU-3 |
| **E9 — Scorecards y colaboración en tiempo real** | F9 | CU-3 |
| **E10 — Motor de automatización sin código** | F10 | Transversal |
| **E11 — Gestión de ofertas y contratación** | F11 | — |
| **E12 — Analítica y reporting** | F12 | — |

---

## Roadmap — resumen por fase

### Fase 1 — MVP (flujo núcleo)

| ID | Historia | Épica | MoSCoW | Pts |
|---|---|---|---|---|
| HU-001 | Aislamiento de datos multi-tenant | E0 | Must | 3 |
| HU-002 | Registro y autenticación | E0 | Must | 3 |
| HU-003 | Control de acceso por roles (RBAC) | E0 | Must | 2 |
| HU-004 | Gestión de usuarios de la organización | E0 | Should | 2 |
| HU-005 | Bus de eventos para procesado asíncrono | E0 | Must | 3 |
| HU-006 | Almacenamiento de objetos para CVs | E0 | Must | 2 |
| HU-007 | Canal de tiempo real (WebSocket + pub/sub) | E0 | Must | 3 |
| HU-009 | Crear vacante (borrador) | E1 | Must | 2 |
| HU-010 | Editar vacante | E1 | Must | 1 |
| HU-011 | Aprobación de vacante por el manager | E1 | Must | 3 |
| HU-015 | Cerrar vacante | E1 | Should | 1 |
| HU-016 | Generar descripción de puesto con IA | E2 | Must | 3 |
| HU-017 | Mejorar/reescribir descripción con IA | E2 | Should | 2 |
| HU-019 | Publicar en la página de empleo propia | E3 | Must | 2 |
| HU-025 | Formulario de candidatura (career site) | E4 | Must | 2 |
| HU-027 | Parsing automático del CV | E4 | Must | 3 |
| HU-028 | Gestión de CV ilegible/corrupto | E4 | Should | 2 |
| HU-031 | Puntuar candidato frente a la vacante | E5 | Must | 3 |
| HU-032 | Explicación de la puntuación (factores) | E5 | Must | 3 |
| HU-033 | Shortlist sugerida / ranking | E5 | Must | 2 |
| HU-034 | Baja confianza → revisión humana | E5 | Must | 2 |
| HU-037 | Definir etapas del pipeline por vacante | E6 | Must | 2 |
| HU-038 | Vista Kanban del pipeline | E6 | Must | 3 |
| HU-039 | Mover candidato de etapa (drag & drop) | E6 | Must | 2 |
| HU-040 | Rechazar candidato con motivo | E6 | Must | 1 |
| HU-045 | Agendar entrevista manualmente | E8 | Must | 2 |
| HU-050 | Definir y asignar scorecard | E9 | Must | 2 |
| HU-051 | Rellenar scorecard | E9 | Must | 2 |
| HU-052 | Edición colaborativa en tiempo real | E9 | Must | 3 |
| HU-053 | Comentarios sobre la candidatura | E9 | Must | 2 |
| HU-054 | Menciones @ y notificación instantánea | E9 | Should | 2 |
| HU-055 | Resolución de edición concurrente | E9 | Should | 3 |
| HU-056 | Consolidación de puntuaciones y decisión | E9 | Must | 2 |
| HU-063 | Generar oferta | E11 | Must | 2 |
| HU-064 | Aprobación de la oferta | E11 | Should | 2 |
| HU-065 | Enviar oferta y registrar respuesta | E11 | Must | 2 |
| HU-066 | Cerrar candidatura como *Hired* | E11 | Must | 1 |

### Fase 2 — Crecimiento

| ID | Historia | Épica | MoSCoW | Pts |
|---|---|---|---|---|
| HU-008 | Registro de auditoría y trazabilidad | E0 | Should | 2 |
| HU-013 | Plantillas reutilizables de vacante | E1 | Should | 2 |
| HU-018 | Detección de lenguaje sesgado | E2 | Could | 2 |
| HU-020 | Multiposting a portales externos | E3 | Should | 3 |
| HU-021 | Sincronización de estado por canal | E3 | Should | 2 |
| HU-022 | Reintento y notificación de fallo por canal | E3 | Should | 2 |
| HU-023 | Despublicar / actualizar publicación | E3 | Could | 1 |
| HU-026 | Captura desde portales externos | E4 | Should | 3 |
| HU-029 | Deduplicación de candidatos | E4 | Should | 2 |
| HU-030 | Consentimiento GDPR y retención | E4 | Should | 3 |
| HU-035 | Re-evaluación / re-scoring bajo demanda | E5 | Could | 2 |
| HU-036 | Filtros y búsqueda de candidatos | E5 | Should | 2 |
| HU-041 | Métricas de embudo por etapa | E6 | Should | 2 |
| HU-042 | Enviar prueba a candidato | E7 | Should | 2 |
| HU-043 | Candidato realiza la prueba online | E7 | Should | 3 |
| HU-044 | Recogida automática de resultados | E7 | Should | 2 |
| HU-046 | Integración con Google/Microsoft Calendar | E8 | Should | 3 |
| HU-047 | Disponibilidad compartida y selección de slot | E8 | Should | 3 |
| HU-048 | Envío automático de invitaciones | E8 | Should | 2 |
| HU-049 | Reprogramar / cancelar entrevista | E8 | Could | 1 |
| HU-057 | Marcar caso "requiere debate" | E9 | Could | 1 |
| HU-067 | Dashboard de métricas de embudo | E12 | Should | 3 |
| HU-068 | Métrica de time-to-hire | E12 | Should | 2 |
| HU-069 | Analítica de fuentes de candidatos | E12 | Could | 2 |

### Fase 3 — Diferenciación / escala

| ID | Historia | Épica | MoSCoW | Pts |
|---|---|---|---|---|
| HU-012 | Clonar vacante | E1 | Could | 1 |
| HU-014 | Versionado de vacantes | E1 | Could | 2 |
| HU-024 | Compartir en redes sociales | E3 | Could | 2 |
| HU-058 | Crear regla disparador → condición → acción | E10 | Should | 3 |
| HU-059 | Acción: mover candidato automáticamente | E10 | Should | 2 |
| HU-060 | Acción: enviar email automático | E10 | Should | 2 |
| HU-061 | Acción: crear tarea / solicitar prueba | E10 | Could | 2 |
| HU-062 | Activar/desactivar y log de ejecución de reglas | E10 | Should | 2 |
| HU-070 | Reporte de diversidad / EEO | E12 | Could | 3 |
| HU-071 | Exportar reportes | E12 | Could | 1 |

---

# Épica E0 — Cimientos técnicos (Enablers)

> Habilitan el resto del backlog. Su valor de negocio es indirecto pero **bloqueante**: sin ellos no hay sistema multi-tenant, seguro ni colaborativo.

### HU-001 — Aislamiento de datos multi-tenant
**Como** Admin **quiero** que todos los datos de mi organización estén aislados lógicamente de otras organizaciones **para** garantizar la privacidad y el cumplimiento entre clientes.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 3 pts · **Dependencias:** —

**Criterios de aceptación**
- **Escenario: aislamiento por organización**
  - **Dado** que existen dos organizaciones A y B con datos propios
  - **Cuando** un usuario autenticado de la organización A consulta vacantes, candidatos o candidaturas
  - **Entonces** solo recibe registros cuyo `organization_id` coincide con el suyo
  - **Y** nunca puede leer ni modificar datos de la organización B.
- **Escenario: intento de acceso cruzado**
  - **Dado** un usuario de la organización A
  - **Cuando** solicita por API un recurso identificado de la organización B
  - **Entonces** el sistema responde `404 Not Found` (sin revelar existencia) y registra el intento.

**Riesgos**
- Fuga de datos entre tenants si una sola consulta omite el filtro → exigir el filtro a nivel de capa de datos (no por endpoint).
- Migraciones futuras costosas si el aislamiento se diseña mal desde el inicio.

**Valor de negocio:** Requisito legal y de confianza para un SaaS B2B; un único incidente de fuga compromete todo el negocio.

---

### HU-002 — Registro y autenticación
**Como** usuario (reclutador, manager o admin) **quiero** poder registrarme e iniciar sesión de forma segura **para** acceder solo a los recursos de mi organización.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 3 pts · **Dependencias:** HU-001

**Criterios de aceptación**
- **Escenario: inicio de sesión correcto**
  - **Dado** un usuario activo con credenciales válidas
  - **Cuando** inicia sesión
  - **Entonces** recibe un token de sesión válido y es redirigido a su panel.
- **Escenario: credenciales inválidas**
  - **Dado** un usuario que introduce contraseña incorrecta
  - **Cuando** intenta iniciar sesión
  - **Entonces** se rechaza con un mensaje genérico (sin revelar si el email existe)
  - **Y** tras 5 intentos fallidos la cuenta se bloquea temporalmente.
- **Escenario: usuario desactivado**
  - **Dado** un usuario con `is_active = false`
  - **Cuando** intenta iniciar sesión
  - **Entonces** el acceso es denegado.

**Riesgos**
- Vulnerabilidades de autenticación (fuerza bruta, tokens débiles) → usar estándar probado (hash fuerte, expiración, rotación).
- Gestión de secretos y almacenamiento de contraseñas.

**Valor de negocio:** Puerta de entrada al producto; la seguridad es condición de venta en B2B.

---

### HU-003 — Control de acceso por roles (RBAC)
**Como** Admin **quiero** que cada usuario tenga un rol (admin, recruiter, hiring_manager) con permisos definidos **para** que cada quien solo pueda ejecutar las acciones que le corresponden.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-002

**Criterios de aceptación**
- **Escenario: acción permitida**
  - **Dado** un reclutador
  - **Cuando** crea una vacante
  - **Entonces** la acción se ejecuta correctamente.
- **Escenario: acción no permitida**
  - **Dado** un hiring_manager (sin permiso para publicar)
  - **Cuando** intenta publicar una vacante
  - **Entonces** el sistema deniega con `403 Forbidden` y no altera el estado.
- **Escenario: matriz de permisos consistente**
  - **Dado** cualquier rol
  - **Cuando** se evalúa una acción
  - **Entonces** la decisión sigue la matriz de permisos documentada.

**Riesgos**
- Escalada de privilegios por permisos mal definidos.
- Complejidad creciente si los permisos no se centralizan.

**Valor de negocio:** Separación de responsabilidades; condición para clientes con gobernanza y auditoría.

---

### HU-004 — Gestión de usuarios de la organización
**Como** Admin **quiero** invitar, editar y desactivar usuarios de mi organización **para** controlar quién tiene acceso al ATS.
**Prioridad:** Should · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-003

**Criterios de aceptación**
- **Escenario: invitar usuario**
  - **Dado** un admin
  - **Cuando** invita a un email con un rol asignado
  - **Entonces** se crea un usuario pendiente y se le envía una invitación para fijar su contraseña.
- **Escenario: desactivar usuario**
  - **Dado** un usuario activo
  - **Cuando** el admin lo desactiva
  - **Entonces** el usuario pierde el acceso inmediatamente y sus datos históricos se conservan.

**Riesgos**
- Invitaciones a dominios no autorizados → validar dominio/lista permitida.
- Pérdida de trazabilidad si se borran usuarios en lugar de desactivarlos.

**Valor de negocio:** Autonomía del cliente para gestionar su equipo sin soporte; reduce coste operativo.

---

### HU-005 — Bus de eventos para procesado asíncrono
**Como** Sistema **quiero** publicar y consumir eventos de dominio (p. ej. `application.created`) a través de un bus/cola **para** desacoplar las tareas pesadas (parsing, scoring, multiposting) del camino síncrono del usuario.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 3 pts · **Dependencias:** —

**Criterios de aceptación**
- **Escenario: publicación de evento**
  - **Dado** que se crea una candidatura
  - **Cuando** el core persiste la `Application`
  - **Entonces** publica el evento `application.created` en el bus con su payload mínimo (ids y tenant).
- **Escenario: consumo y reintento**
  - **Dado** un worker suscrito a un evento
  - **Cuando** el procesamiento falla
  - **Entonces** el mensaje se reintenta con backoff y, tras N intentos, se envía a una *dead-letter queue* sin perderse.

**Riesgos**
- Pérdida o duplicación de mensajes → diseñar consumidores idempotentes.
- Complejidad operativa de la infraestructura de colas.

**Valor de negocio:** Mantiene la UI ágil aunque la IA o un portal externo sean lentos; base de la escalabilidad y de las automatizaciones.

---

### HU-006 — Almacenamiento de objetos para CVs y adjuntos
**Como** Sistema **quiero** almacenar CVs y documentos en un object storage **para** guardar ficheros de forma escalable y segura fuera de la base de datos.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-001

**Criterios de aceptación**
- **Escenario: subida de documento**
  - **Dado** un candidato que adjunta un CV (PDF/DOCX dentro de los límites de tamaño y tipo)
  - **Cuando** se sube
  - **Entonces** el fichero se guarda en el storage y se registra un `Document` con su `file_url`, tipo y candidato.
- **Escenario: acceso controlado**
  - **Dado** un fichero almacenado
  - **Cuando** un usuario autorizado de la organización propietaria solicita verlo
  - **Entonces** obtiene una URL temporal firmada; un usuario de otra organización no obtiene acceso.
- **Escenario: tipo/tamaño no válido**
  - **Cuando** se intenta subir un fichero no permitido o demasiado grande
  - **Entonces** se rechaza con un mensaje claro.

**Riesgos**
- Acceso indebido a CVs (datos personales) → URLs firmadas con expiración y cifrado en reposo.
- Costes de almacenamiento sin política de retención.

**Valor de negocio:** Almacenamiento barato y seguro de información sensible; habilita el parsing y la auditoría.

---

### HU-007 — Canal de tiempo real (WebSocket + pub/sub)
**Como** Sistema **quiero** un canal de tiempo real autenticado por organización **para** propagar cambios de scorecards, comentarios y notificaciones al instante.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 3 pts · **Dependencias:** HU-002

**Criterios de aceptación**
- **Escenario: suscripción autenticada**
  - **Dado** un usuario autenticado
  - **Cuando** abre una vista colaborativa (p. ej. un scorecard)
  - **Entonces** se suscribe a un canal restringido a su organización y al recurso.
- **Escenario: propagación de cambio**
  - **Dado** dos usuarios viendo el mismo recurso
  - **Cuando** uno realiza un cambio
  - **Entonces** el otro recibe la actualización en < 1 s sin recargar.
- **Escenario: reconexión**
  - **Dado** una caída de conexión
  - **Cuando** se restablece
  - **Entonces** el cliente se re-sincroniza con el estado actual.

**Riesgos**
- Fuga de eventos entre tenants si el canal no valida `organization_id`.
- Escalado de conexiones concurrentes.

**Valor de negocio:** Habilita la colaboración en tiempo real (CU-3), diferenciador clave del producto.

---

### HU-008 — Registro de auditoría y trazabilidad
**Como** Admin **quiero** un registro inmutable de acciones sensibles (cambios de estado, decisiones, accesos a datos personales) **para** cumplir normativa y poder investigar incidentes.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 2 pts · **Dependencias:** HU-003

**Criterios de aceptación**
- **Escenario: registro de acción**
  - **Dado** un usuario que cambia el estado de una candidatura o registra una decisión
  - **Cuando** la acción se ejecuta
  - **Entonces** se guarda un evento de auditoría con actor, acción, recurso, timestamp y organización.
- **Escenario: consulta de auditoría**
  - **Dado** un admin
  - **Cuando** filtra el log por recurso o usuario
  - **Entonces** ve la cronología completa y los registros no son editables.

**Riesgos**
- Volumen de logs y coste de almacenamiento → política de retención.
- No registrar datos personales innecesarios en el propio log.

**Valor de negocio:** Requisito GDPR/EEO y de confianza empresarial; reduce riesgo legal.

---

# Épica E1 — Gestión de vacantes

### HU-009 — Crear vacante (borrador)
**Como** Reclutador **quiero** crear una vacante con sus datos básicos **para** iniciar un proceso de selección.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-003

**Criterios de aceptación**
- **Escenario: creación válida**
  - **Dado** un reclutador autenticado
  - **Cuando** introduce título, seniority, ubicación y skills y guarda
  - **Entonces** se crea la vacante en estado `draft` asociada a su organización y a él como `created_by`.
- **Escenario: datos obligatorios ausentes**
  - **Cuando** falta el título
  - **Entonces** el guardado se rechaza indicando el campo requerido.

**Riesgos**
- Campos `skills` en JSON poco estructurados que dificulten el scoring posterior → definir taxonomía mínima.

**Valor de negocio:** Punto de partida de todo el ciclo; sin vacante no hay flujo.

---

### HU-010 — Editar vacante
**Como** Reclutador **quiero** editar una vacante existente **para** corregir o ampliar su información antes de publicarla.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 1 pt · **Dependencias:** HU-009

**Criterios de aceptación**
- **Escenario: edición en borrador**
  - **Dado** una vacante en `draft`
  - **Cuando** el reclutador modifica campos y guarda
  - **Entonces** los cambios se persisten.
- **Escenario: edición de vacante publicada**
  - **Dado** una vacante `published`
  - **Cuando** se editan campos que afectan a la publicación
  - **Entonces** el sistema advierte que requerirá re-sincronizar los canales.

**Riesgos**
- Inconsistencia entre la vacante editada y lo ya publicado en portales.

**Valor de negocio:** Agilidad para mantener ofertas correctas sin recrearlas.

---

### HU-011 — Aprobación de vacante por el manager
**Como** Reclutador **quiero** enviar la vacante a aprobación del hiring manager **para** publicarla solo con su visto bueno.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 3 pts · **Dependencias:** HU-009, HU-003

**Criterios de aceptación**
- **Escenario: envío a aprobación**
  - **Dado** una vacante en `draft`
  - **Cuando** el reclutador la envía a aprobación
  - **Entonces** pasa a `pending_approval` y se notifica al manager asignado.
- **Escenario: aprobación**
  - **Dado** una vacante `pending_approval`
  - **Cuando** el manager la aprueba
  - **Entonces** queda lista para publicar (habilita HU-019/HU-020).
- **Escenario: rechazo con comentarios**
  - **Dado** una vacante `pending_approval`
  - **Cuando** el manager la rechaza con comentarios
  - **Entonces** vuelve a `draft` y el reclutador ve los comentarios (alineado con el flujo alternativo 5a de CU-1).

**Riesgos**
- Cuellos de botella si el manager no responde → recordatorios/escalado.
- Ambigüedad sobre quién es el aprobador → definir asignación explícita.

**Valor de negocio:** Control de calidad y gobernanza antes de exponer la marca empleadora.

---

### HU-012 — Clonar vacante
**Como** Reclutador **quiero** clonar una vacante existente **para** crear roles similares sin empezar de cero.
**Prioridad:** Could · **Fase:** Fase 3 · **Estimación:** 1 pt · **Dependencias:** HU-009

**Criterios de aceptación**
- **Escenario: clonado**
  - **Dado** una vacante existente
  - **Cuando** el reclutador la clona
  - **Entonces** se crea una nueva en `draft` con los mismos datos y etapas, sin candidaturas ni publicaciones.

**Riesgos**
- Arrastrar datos obsoletos de la vacante origen.

**Valor de negocio:** Ahorro de tiempo en organizaciones que abren roles repetitivos.

---

### HU-013 — Plantillas reutilizables de vacante
**Como** Reclutador **quiero** guardar y reutilizar plantillas de vacante **para** estandarizar y acelerar la creación.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 2 pts · **Dependencias:** HU-009

**Criterios de aceptación**
- **Escenario: guardar plantilla**
  - **Dado** una vacante
  - **Cuando** el reclutador la guarda como plantilla
  - **Entonces** queda disponible para la organización.
- **Escenario: crear desde plantilla**
  - **Cuando** crea una vacante a partir de una plantilla
  - **Entonces** los campos se precargan y son editables.

**Riesgos**
- Plantillas desactualizadas que propaguen errores.

**Valor de negocio:** Consistencia de marca y eficiencia a escala.

---

### HU-014 — Versionado de vacantes
**Como** Reclutador **quiero** ver el historial de versiones de una vacante **para** entender qué cambió y revertir si es necesario.
**Prioridad:** Could · **Fase:** Fase 3 · **Estimación:** 2 pts · **Dependencias:** HU-010, HU-008

**Criterios de aceptación**
- **Escenario: registro de versión**
  - **Cuando** se guarda un cambio relevante
  - **Entonces** se almacena una versión con autor y fecha.
- **Escenario: comparar/revertir**
  - **Cuando** el reclutador compara dos versiones
  - **Entonces** ve las diferencias y puede restaurar una anterior.

**Riesgos**
- Crecimiento de almacenamiento; definir qué cambios versionar.

**Valor de negocio:** Trazabilidad y reducción de errores en equipos grandes.

---

### HU-015 — Cerrar vacante
**Como** Reclutador **quiero** cerrar una vacante **para** dejar de recibir candidaturas cuando el proceso termina.
**Prioridad:** Should · **Fase:** MVP · **Estimación:** 1 pt · **Dependencias:** HU-009

**Criterios de aceptación**
- **Escenario: cierre**
  - **Dado** una vacante `published`
  - **Cuando** el reclutador la cierra
  - **Entonces** pasa a `closed`, deja de aceptar candidaturas nuevas y se retira de los canales (cuando aplique HU-023).
- **Escenario: candidaturas en curso**
  - **Dado** que hay candidaturas activas al cerrar
  - **Entonces** estas se conservan y se pueden seguir gestionando.

**Riesgos**
- Cerrar por error una vacante con proceso activo → confirmación.

**Valor de negocio:** Higiene del pipeline y métricas correctas de vacantes activas.

---

# Épica E2 — Asistente de IA para descripciones

### HU-016 — Generar descripción de puesto con IA
**Como** Reclutador **quiero** generar la descripción del puesto con IA a partir de unos datos básicos **para** ahorrar tiempo y publicar ofertas de calidad.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 3 pts · **Dependencias:** HU-009, HU-005

**Criterios de aceptación**
- **Escenario: generación**
  - **Dado** una vacante con rol, seniority y skills
  - **Cuando** el reclutador solicita generar la descripción
  - **Entonces** la IA devuelve un borrador editable con lenguaje inclusivo (alineado con CU-1, pasos 2-3).
- **Escenario: edición del borrador**
  - **Cuando** el reclutador modifica el texto generado
  - **Entonces** sus cambios se conservan como descripción final.
- **Escenario: fallo del proveedor de IA**
  - **Dado** que el servicio de IA no responde
  - **Cuando** se solicita la generación
  - **Entonces** el sistema informa del error y permite redactar manualmente (sin bloquear la creación).

**Riesgos**
- Contenido inexacto o con sesgos generado por el LLM → revisión humana obligatoria antes de publicar.
- Latencia/coste de inferencia → procesar de forma asíncrona y cachear.

**Valor de negocio:** Reduce drásticamente el tiempo de redacción; palanca central de eficiencia y de la propuesta de valor (IA nativa).

---

### HU-017 — Mejorar/reescribir descripción con IA
**Como** Reclutador **quiero** pedir a la IA que mejore el tono o la inclusividad de una descripción **para** elevar la calidad sin reescribir desde cero.
**Prioridad:** Should · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-016

**Criterios de aceptación**
- **Escenario: reescritura por instrucción**
  - **Dado** una descripción existente
  - **Cuando** el reclutador pide "hazla más concisa" o "más inclusiva"
  - **Entonces** la IA devuelve una versión revisada y el reclutador puede aceptarla o descartarla.

**Riesgos**
- Pérdida de información clave al resumir → permitir comparar antes/después.

**Valor de negocio:** Mejora la calidad y la marca empleadora con mínimo esfuerzo.

---

### HU-018 — Detección de lenguaje sesgado
**Como** Reclutador **quiero** que el sistema señale términos potencialmente sesgados o excluyentes **para** publicar ofertas más justas y conformes.
**Prioridad:** Could · **Fase:** Fase 2 · **Estimación:** 2 pts · **Dependencias:** HU-016

**Criterios de aceptación**
- **Escenario: detección**
  - **Dado** un texto de descripción
  - **Cuando** se analiza
  - **Entonces** se resaltan los términos problemáticos con una sugerencia de alternativa.
- **Escenario: texto limpio**
  - **Cuando** no hay términos problemáticos
  - **Entonces** se indica que no se detectaron incidencias.

**Riesgos**
- Falsos positivos que generen ruido → permitir ignorar sugerencias.

**Valor de negocio:** Refuerza el diferenciador de diversidad/EEO y reduce riesgo legal.

---

# Épica E3 — Multiposting / Publicación

### HU-019 — Publicar en la página de empleo propia
**Como** Reclutador **quiero** publicar la vacante aprobada en la página de empleo de mi organización **para** empezar a recibir candidaturas de inmediato.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-011

**Criterios de aceptación**
- **Escenario: publicación**
  - **Dado** una vacante aprobada
  - **Cuando** el reclutador la publica en el career site
  - **Entonces** pasa a `published`, queda visible públicamente y acepta candidaturas (habilita HU-025).
- **Escenario: vacante no aprobada**
  - **Cuando** se intenta publicar una vacante en `draft` o `pending_approval`
  - **Entonces** la acción se rechaza.

**Riesgos**
- Exponer datos internos por error (rangos salariales no deseados).

**Valor de negocio:** Canal propio sin coste por publicación; base del flujo de captación.

---

### HU-020 — Multiposting a portales externos
**Como** Reclutador **quiero** publicar la vacante en varios portales de empleo con un clic **para** maximizar el alcance sin trabajo manual.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 3 pts · **Dependencias:** HU-019, HU-005

**Criterios de aceptación**
- **Escenario: publicación multicanal**
  - **Dado** una vacante publicada y varios canales seleccionados
  - **Cuando** el reclutador confirma
  - **Entonces** se crea un `JobPosting` por canal en estado `pending` y se procesa de forma asíncrona.
- **Escenario: confirmación por canal**
  - **Cuando** un portal confirma la publicación
  - **Entonces** ese `JobPosting` pasa a `published` con su `external_id` (CU-1, paso 7).

**Riesgos**
- APIs heterogéneas de portales → aislar con adaptadores.
- Límites de cuota/coste por portal.

**Valor de negocio:** Ahorra horas de publicación manual; alcance = más candidatos por vacante.

---

### HU-021 — Sincronización de estado por canal
**Como** Reclutador **quiero** ver el estado de publicación en cada portal **para** saber dónde está realmente visible mi vacante.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 2 pts · **Dependencias:** HU-020

**Criterios de aceptación**
- **Escenario: panel de estado**
  - **Dado** una vacante publicada en varios canales
  - **Cuando** el reclutador abre el detalle de publicación
  - **Entonces** ve por canal el estado (`pending`/`published`/`error`) y la fecha.

**Riesgos**
- Estados desactualizados si el portal no notifica → reconciliación periódica.

**Valor de negocio:** Visibilidad y confianza; evita asumir que algo está publicado cuando falló.

---

### HU-022 — Reintento y notificación de fallo por canal
**Como** Reclutador **quiero** que el sistema reintente automáticamente los canales que fallan y me avise **para** no perder alcance por errores transitorios.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 2 pts · **Dependencias:** HU-020

**Criterios de aceptación**
- **Escenario: reintento sin bloquear**
  - **Dado** que un portal falla al publicar
  - **Cuando** ocurre el error
  - **Entonces** el sistema reintenta con backoff, los demás canales no se ven afectados y el canal en error se marca y notifica (CU-1, flujo alternativo 7a).
- **Escenario: fallo persistente**
  - **Cuando** se agotan los reintentos
  - **Entonces** el canal queda en `error` con un mensaje accionable y opción de reintento manual.

**Riesgos**
- Reintentos que dupliquen publicaciones → idempotencia por `external_id`.

**Valor de negocio:** Resiliencia; protege el alcance y la experiencia del reclutador.

---

### HU-023 — Despublicar / actualizar publicación
**Como** Reclutador **quiero** despublicar o actualizar una vacante en los canales **para** mantener coherencia cuando cambia o se cierra.
**Prioridad:** Could · **Fase:** Fase 2 · **Estimación:** 1 pt · **Dependencias:** HU-020, HU-015

**Criterios de aceptación**
- **Escenario: despublicar al cerrar**
  - **Dado** una vacante con publicaciones activas
  - **Cuando** se cierra
  - **Entonces** se solicita la retirada en cada canal y se refleja el resultado.

**Riesgos**
- Portales que no soportan retirada vía API → marcar para acción manual.

**Valor de negocio:** Evita candidaturas a vacantes ya cubiertas; protege la reputación.

---

### HU-024 — Compartir en redes sociales
**Como** Reclutador **quiero** compartir la vacante en redes sociales **para** ampliar el alcance orgánico.
**Prioridad:** Could · **Fase:** Fase 3 · **Estimación:** 2 pts · **Dependencias:** HU-019

**Criterios de aceptación**
- **Escenario: compartir**
  - **Dado** una vacante publicada
  - **Cuando** el reclutador elige compartir en una red
  - **Entonces** se genera un enlace/post con la información de la vacante.

**Riesgos**
- Cambios en APIs de redes sociales; permisos de cuenta.

**Valor de negocio:** Canal de captación de bajo coste.

---

# Épica E4 — Recepción y parsing de candidaturas

### HU-025 — Formulario de candidatura (career site)
**Como** Candidato **quiero** postularme a una vacante adjuntando mi CV y mis datos **para** ser considerado en el proceso.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-019, HU-006

**Criterios de aceptación**
- **Escenario: candidatura válida**
  - **Dado** una vacante publicada
  - **Cuando** el candidato completa el formulario y adjunta un CV válido
  - **Entonces** se crean/actualizan el `Candidate` y la `Application` (`source = career_site`, estado `active`) y se confirma la recepción.
  - **Y** se publica el evento `application.created` (HU-005).
- **Escenario: datos obligatorios o CV ausentes**
  - **Cuando** falta un campo requerido o el CV
  - **Entonces** se impide el envío con un mensaje claro.

**Riesgos**
- Spam/bots → captcha y rate limiting.
- Recoger datos personales sin base legal → enlazar consentimiento (HU-030).

**Valor de negocio:** Entrada de candidatos al embudo; sin ella no hay nada que cribar.

---

### HU-026 — Captura desde portales externos
**Como** Reclutador **quiero** que las candidaturas recibidas en portales externos entren automáticamente en LTI **para** gestionarlas todas en un solo lugar.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 3 pts · **Dependencias:** HU-020

**Criterios de aceptación**
- **Escenario: ingesta multicanal**
  - **Dado** una candidatura recibida en un portal integrado
  - **Cuando** llega a LTI (webhook/sondeo)
  - **Entonces** se crea la `Application` con `source = job_board` y se dispara el mismo flujo que una candidatura propia.

**Riesgos**
- Formatos y campos dispares entre portales → normalización vía adaptadores.
- Duplicados con candidaturas propias → ver HU-029.

**Valor de negocio:** Centraliza el pipeline; elimina el trasvase manual entre sistemas.

---

### HU-027 — Parsing automático del CV
**Como** Reclutador **quiero** que el CV se convierta automáticamente en datos estructurados (experiencia, formación, skills) **para** no tener que transcribirlos a mano.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 3 pts · **Dependencias:** HU-005, HU-006

**Criterios de aceptación**
- **Escenario: parsing correcto**
  - **Dado** el evento `application.created`
  - **Cuando** el worker de IA procesa el CV
  - **Entonces** extrae datos estructurados y los guarda en `Candidate.parsed_skills` y campos asociados (CU-2, paso 3).
- **Escenario: idempotencia**
  - **Cuando** el mismo evento se procesa dos veces
  - **Entonces** no se duplican datos.

**Riesgos**
- Variedad de formatos/idiomas de CV → medir precisión y permitir corrección manual.
- Privacidad de los datos extraídos.

**Valor de negocio:** Elimina trabajo manual de baja aportación; habilita el scoring (HU-031).

---

### HU-028 — Gestión de CV ilegible/corrupto
**Como** Reclutador **quiero** que los CVs que no se pueden parsear se marquen para revisión manual **para** que ninguna candidatura se pierda silenciosamente.
**Prioridad:** Should · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-027

**Criterios de aceptación**
- **Escenario: CV ilegible**
  - **Dado** un CV corrupto o ilegible
  - **Cuando** el parsing falla
  - **Entonces** la candidatura se marca como "requiere revisión manual" y se notifica al reclutador, sin descartarla (CU-2, flujo alternativo 3a).

**Riesgos**
- Acumulación de casos manuales si la tasa de fallo es alta → monitorizar.

**Valor de negocio:** Garantiza equidad y que no se pierdan buenos candidatos por un fallo técnico.

---

### HU-029 — Deduplicación de candidatos
**Como** Reclutador **quiero** que el sistema detecte candidatos duplicados **para** mantener un historial único por persona.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 2 pts · **Dependencias:** HU-025, HU-026

**Criterios de aceptación**
- **Escenario: candidato existente**
  - **Dado** un candidato ya registrado (mismo email)
  - **Cuando** se recibe una nueva candidatura suya
  - **Entonces** se vincula al `Candidate` existente en lugar de crear uno nuevo.
- **Escenario: posible duplicado dudoso**
  - **Cuando** la coincidencia no es exacta
  - **Entonces** se sugiere fusión para confirmación manual.

**Riesgos**
- Fusiones incorrectas que mezclen historiales → requerir confirmación en casos dudosos.

**Valor de negocio:** Datos limpios; decisiones basadas en el historial completo del candidato.

---

### HU-030 — Consentimiento GDPR y retención
**Como** Candidato **quiero** dar consentimiento explícito al tratamiento de mis datos y conocer la retención **para** que se respeten mis derechos.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 3 pts · **Dependencias:** HU-025

**Criterios de aceptación**
- **Escenario: consentimiento al aplicar**
  - **Cuando** el candidato envía su candidatura
  - **Entonces** debe aceptar la política de tratamiento, y el consentimiento queda registrado con fecha y versión.
- **Escenario: solicitud de borrado**
  - **Dado** un candidato que ejerce su derecho de supresión
  - **Cuando** lo solicita
  - **Entonces** sus datos personales se anonimizan/eliminan respetando obligaciones legales.
- **Escenario: retención**
  - **Cuando** se cumple el periodo de retención configurado
  - **Entonces** los datos se purgan o anonimizan automáticamente.

**Riesgos**
- Incumplimiento normativo con sanciones → asesoría legal sobre periodos.

**Valor de negocio:** Cumplimiento por diseño (diferenciador del PRD); evita multas y genera confianza.

---

# Épica E5 — Cribado y ranking con IA

### HU-031 — Puntuar candidato frente a la vacante
**Como** Reclutador **quiero** que cada candidatura reciba una puntuación frente a los requisitos de la vacante **para** priorizar a quién revisar primero.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 3 pts · **Dependencias:** HU-027

**Criterios de aceptación**
- **Escenario: scoring tras parsing**
  - **Dado** una candidatura con CV parseado
  - **Cuando** el worker de IA la evalúa frente a los requisitos
  - **Entonces** se crea una `AI_Evaluation` con `score`, `confidence` y `model_version`, y se actualiza `Application.ai_score` (CU-2, paso 4-5).
- **Escenario: re-evaluación versionada**
  - **Cuando** se vuelve a evaluar
  - **Entonces** se genera una nueva `AI_Evaluation` sin sobrescribir la anterior (auditoría).

**Riesgos**
- Sesgo algorítmico → no usar atributos protegidos; monitorizar equidad.
- Sobre-confianza en el score → siempre acompañado de explicación (HU-032).

**Valor de negocio:** Cribado a escala; reduce el tiempo de revisión de cientos de CVs.

---

### HU-032 — Explicación de la puntuación (factores)
**Como** Reclutador **quiero** ver qué factores justifican cada puntuación **para** confiar en ella, reducir sesgos y poder explicarla.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 3 pts · **Dependencias:** HU-031

**Criterios de aceptación**
- **Escenario: factores visibles**
  - **Dado** una candidatura puntuada
  - **Cuando** el reclutador abre el detalle
  - **Entonces** ve los factores (skills, experiencia, formación) que suman o restan al score, en lenguaje comprensible.
- **Escenario: sin datos suficientes**
  - **Cuando** faltan datos para algún factor
  - **Entonces** se indica explícitamente en vez de inventar una justificación.

**Riesgos**
- Explicaciones plausibles pero engañosas del LLM → validar coherencia con los datos reales.

**Valor de negocio:** "IA explicable" es la ventaja competitiva central del PRD; clave para adopción y cumplimiento.

---

### HU-033 — Shortlist sugerida / ranking
**Como** Reclutador **quiero** ver una shortlist ordenada por puntuación **para** centrarme en los mejores candidatos.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-031

**Criterios de aceptación**
- **Escenario: ranking por vacante**
  - **Dado** varias candidaturas puntuadas
  - **Cuando** el reclutador abre la vacante
  - **Entonces** ve los candidatos ordenados por `ai_score` descendente, con su confianza visible.
- **Escenario: empate**
  - **Cuando** dos candidatos tienen el mismo score
  - **Entonces** se aplica un criterio de desempate estable y documentado.

**Riesgos**
- Que el reclutador ignore candidatos fuera de la shortlist → mantener acceso a la lista completa.

**Valor de negocio:** Foco y velocidad; impacto directo en el time-to-hire.

---

### HU-034 — Baja confianza → revisión humana
**Como** Reclutador **quiero** que las candidaturas con baja confianza se marquen para revisión en lugar de descartarse **para** evitar perder buenos candidatos por datos insuficientes.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-031

**Criterios de aceptación**
- **Escenario: baja confianza**
  - **Dado** una evaluación con `confidence` por debajo del umbral
  - **Cuando** se completa
  - **Entonces** la candidatura se marca como "revisión humana recomendada" y **no** se descarta automáticamente (CU-2, flujo alternativo 4a).

**Riesgos**
- Umbral mal calibrado → revisar con datos reales.

**Valor de negocio:** Equidad y mitigación de sesgos; protege la marca y el cumplimiento.

---

### HU-035 — Re-evaluación / re-scoring bajo demanda
**Como** Reclutador **quiero** poder relanzar la evaluación de IA de una candidatura **para** actualizarla tras corregir datos o cambiar requisitos.
**Prioridad:** Could · **Fase:** Fase 2 · **Estimación:** 2 pts · **Dependencias:** HU-031

**Criterios de aceptación**
- **Escenario: re-scoring manual**
  - **Dado** una candidatura ya evaluada
  - **Cuando** el reclutador solicita re-evaluar
  - **Entonces** se genera una nueva `AI_Evaluation` y se actualiza el ranking, conservando el histórico.

**Riesgos**
- Coste de inferencia por re-evaluaciones masivas → límites/cuotas.

**Valor de negocio:** Mantiene la precisión cuando cambian los datos o la vacante.

---

### HU-036 — Filtros y búsqueda de candidatos
**Como** Reclutador **quiero** filtrar y buscar candidatos por skills, experiencia o score **para** localizar perfiles rápidamente.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 2 pts · **Dependencias:** HU-027

**Criterios de aceptación**
- **Escenario: filtrado**
  - **Dado** un conjunto de candidaturas
  - **Cuando** el reclutador aplica filtros (p. ej. skill = "Python", score ≥ 70)
  - **Entonces** la lista muestra solo las coincidencias dentro de su organización.
- **Escenario: búsqueda libre**
  - **Cuando** busca por texto
  - **Entonces** se devuelven resultados relevantes ordenados.

**Riesgos**
- Rendimiento con grandes volúmenes → motor de búsqueda dedicado.

**Valor de negocio:** Eficiencia operativa; reutilización de candidatos entre vacantes.

---

# Épica E6 — Pipeline configurable (Kanban)

### HU-037 — Definir etapas del pipeline por vacante
**Como** Reclutador **quiero** configurar las etapas del proceso por vacante **para** adaptar el pipeline a cada tipo de rol.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-009

**Criterios de aceptación**
- **Escenario: etapas por defecto**
  - **Dado** una vacante nueva
  - **Cuando** se crea
  - **Entonces** recibe un pipeline por defecto (screening → entrevista → oferta → contratado/rechazado).
- **Escenario: personalización**
  - **Cuando** el reclutador añade, renombra o reordena etapas
  - **Entonces** los cambios se reflejan respetando el `position` y los tipos válidos.

**Riesgos**
- Reordenar etapas con candidatos dentro → definir migración de candidatos.

**Valor de negocio:** Flexibilidad para distintos procesos; diferenciador frente a flujos rígidos.

---

### HU-038 — Vista Kanban del pipeline
**Como** Reclutador **quiero** ver los candidatos de una vacante en un tablero Kanban por etapas **para** tener una visión clara del estado del proceso.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 3 pts · **Dependencias:** HU-037, HU-033

**Criterios de aceptación**
- **Escenario: tablero por etapas**
  - **Dado** una vacante con candidaturas
  - **Cuando** el reclutador abre el pipeline
  - **Entonces** ve columnas por etapa con las tarjetas de candidato (nombre, score) y el conteo por columna.

**Riesgos**
- Rendimiento con muchas tarjetas → paginación/virtualización.

**Valor de negocio:** Visibilidad inmediata del embudo; base de la gestión diaria.

---

### HU-039 — Mover candidato de etapa (drag & drop)
**Como** Reclutador **quiero** arrastrar un candidato entre etapas **para** avanzar el proceso de forma intuitiva.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-038

**Criterios de aceptación**
- **Escenario: cambio de etapa**
  - **Dado** un candidato en una etapa
  - **Cuando** el reclutador lo arrastra a otra
  - **Entonces** se actualiza `current_stage_id` y se emite el evento `application.stage_changed` (disparador para HU-058).
- **Escenario: transición no permitida**
  - **Cuando** la transición no es válida según el pipeline
  - **Entonces** se impide y se informa.

**Riesgos**
- Cambios accidentales → permitir deshacer.

**Valor de negocio:** Productividad del reclutador; el movimiento de etapa alimenta métricas y automatizaciones.

---

### HU-040 — Rechazar candidato con motivo
**Como** Reclutador **quiero** rechazar un candidato indicando el motivo **para** mantener trazabilidad y poder comunicarlo.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 1 pt · **Dependencias:** HU-038

**Criterios de aceptación**
- **Escenario: rechazo**
  - **Dado** una candidatura activa
  - **Cuando** el reclutador la rechaza y selecciona un motivo
  - **Entonces** pasa a `rejected`, se registra el motivo y se mueve a la etapa de rechazo.

**Riesgos**
- Comunicación al candidato sin tacto/legalidad → plantillas revisadas.

**Valor de negocio:** Trazabilidad de decisiones y datos para análisis de embudo.

---

### HU-041 — Métricas de embudo por etapa
**Como** Reclutador **quiero** ver métricas de conversión por etapa **para** detectar cuellos de botella en el proceso.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 2 pts · **Dependencias:** HU-038

**Criterios de aceptación**
- **Escenario: conversión por etapa**
  - **Dado** una vacante con histórico de movimientos
  - **Cuando** el reclutador abre las métricas
  - **Entonces** ve el número de candidatos y la tasa de conversión entre etapas.

**Riesgos**
- Métricas engañosas con muestras pequeñas → indicar volumen.

**Valor de negocio:** Mejora continua del proceso; reduce el time-to-hire.

---

# Épica E7 — Pruebas y evaluaciones online

### HU-042 — Enviar prueba a candidato
**Como** Reclutador **quiero** enviar una prueba técnica/psicométrica a un candidato **para** evaluar sus competencias de forma objetiva.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 2 pts · **Dependencias:** HU-039

**Criterios de aceptación**
- **Escenario: envío**
  - **Dado** un candidato en una etapa de tipo `test`
  - **Cuando** el reclutador le envía una prueba
  - **Entonces** el candidato recibe un enlace único y con caducidad.

**Riesgos**
- Enlaces compartidos/fraude → token único, caducidad y un solo uso.

**Valor de negocio:** Evaluación objetiva y estandarizada; mejor calidad de contratación.

---

### HU-043 — Candidato realiza la prueba online
**Como** Candidato **quiero** realizar la prueba en línea **para** demostrar mis competencias sin fricción.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 3 pts · **Dependencias:** HU-042

**Criterios de aceptación**
- **Escenario: realización**
  - **Dado** un enlace de prueba válido
  - **Cuando** el candidato la completa dentro del tiempo
  - **Entonces** las respuestas se guardan y se confirma el envío.
- **Escenario: caducidad/abandono**
  - **Cuando** el tiempo expira o el enlace caduca
  - **Entonces** no se aceptan más respuestas y se notifica al reclutador.

**Riesgos**
- Accesibilidad y compatibilidad de dispositivos.

**Valor de negocio:** Experiencia de candidato fluida; reduce abandono.

---

### HU-044 — Recogida automática de resultados
**Como** Reclutador **quiero** que los resultados de la prueba se asocien automáticamente al candidato **para** evaluarlos sin trabajo manual.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 2 pts · **Dependencias:** HU-043

**Criterios de aceptación**
- **Escenario: resultado disponible**
  - **Dado** una prueba completada
  - **Cuando** se procesa
  - **Entonces** se guarda un `Document` de tipo `test_result` asociado al candidato y se notifica al reclutador.

**Riesgos**
- Integración con proveedores de tests externos.

**Valor de negocio:** Consolida toda la evidencia del candidato en un solo lugar.

---

# Épica E8 — Programación de entrevistas

### HU-045 — Agendar entrevista manualmente
**Como** Reclutador **quiero** agendar una entrevista indicando fecha, duración y lugar/enlace **para** coordinar la evaluación del candidato.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-039

**Criterios de aceptación**
- **Escenario: agendado**
  - **Dado** un candidato en etapa de tipo `interview`
  - **Cuando** el reclutador agenda una entrevista
  - **Entonces** se crea una `Interview` en estado `scheduled` con sus datos y entrevistadores.
- **Escenario: solape**
  - **Cuando** la franja se solapa con otra entrevista del mismo entrevistador
  - **Entonces** se advierte antes de confirmar.

**Riesgos**
- Zonas horarias mal gestionadas → almacenar en UTC y mostrar local.

**Valor de negocio:** Habilita la fase de entrevistas y los scorecards (CU-3) sin depender aún de integraciones.

---

### HU-046 — Integración con Google/Microsoft Calendar
**Como** Reclutador **quiero** que la entrevista se cree en el calendario de los participantes **para** evitar doble gestión y olvidos.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 3 pts · **Dependencias:** HU-045

**Criterios de aceptación**
- **Escenario: creación de evento**
  - **Dado** una entrevista agendada y un calendario conectado
  - **Cuando** se confirma
  - **Entonces** se crea el evento en los calendarios de los participantes con los detalles y el enlace.
- **Escenario: actualización**
  - **Cuando** la entrevista se modifica en LTI
  - **Entonces** el evento del calendario se actualiza en consecuencia.

**Riesgos**
- OAuth y permisos de calendario; sincronización bidireccional compleja.

**Valor de negocio:** Elimina coordinación manual; reduce no-shows.

---

### HU-047 — Disponibilidad compartida y selección de slot
**Como** Candidato **quiero** elegir una franja entre las disponibles **para** agendar la entrevista sin intercambio de correos.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 3 pts · **Dependencias:** HU-046

**Criterios de aceptación**
- **Escenario: autoservicio de agenda**
  - **Dado** la disponibilidad de los entrevistadores
  - **Cuando** el candidato selecciona una franja libre
  - **Entonces** se reserva, se descarta de la disponibilidad y se confirma a todos.

**Riesgos**
- Condiciones de carrera al reservar la misma franja → bloqueo atómico.

**Valor de negocio:** Reduce drásticamente la coordinación; mejor experiencia de candidato.

---

### HU-048 — Envío automático de invitaciones
**Como** Reclutador **quiero** que se envíen automáticamente las invitaciones y recordatorios **para** asegurar la asistencia sin trabajo manual.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 2 pts · **Dependencias:** HU-045

**Criterios de aceptación**
- **Escenario: invitación**
  - **Dado** una entrevista agendada
  - **Cuando** se confirma
  - **Entonces** se envían invitaciones a candidato y entrevistadores, y un recordatorio antes del evento.

**Riesgos**
- Emails marcados como spam → buena reputación de envío.

**Valor de negocio:** Menos no-shows; ahorro de tiempo administrativo.

---

### HU-049 — Reprogramar / cancelar entrevista
**Como** Reclutador **quiero** reprogramar o cancelar una entrevista **para** adaptarme a imprevistos manteniendo a todos informados.
**Prioridad:** Could · **Fase:** Fase 2 · **Estimación:** 1 pt · **Dependencias:** HU-045

**Criterios de aceptación**
- **Escenario: reprogramar**
  - **Dado** una entrevista `scheduled`
  - **Cuando** se cambia la fecha
  - **Entonces** se actualiza y se notifica a los participantes (y al calendario si aplica).
- **Escenario: cancelar**
  - **Cuando** se cancela
  - **Entonces** pasa a `cancelled` y se notifica a todos.

**Riesgos**
- Notificaciones tardías que generen confusión.

**Valor de negocio:** Flexibilidad operativa y buena experiencia de candidato.

---

# Épica E9 — Scorecards y colaboración en tiempo real

### HU-050 — Definir y asignar scorecard
**Como** Reclutador **quiero** definir los criterios de evaluación y asignar scorecards a los entrevistadores **para** estandarizar la evaluación.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-045

**Criterios de aceptación**
- **Escenario: asignación**
  - **Dado** una entrevista con entrevistadores
  - **Cuando** el reclutador asigna un scorecard con criterios
  - **Entonces** cada entrevistador ve un scorecard pendiente asociado a esa entrevista.

**Riesgos**
- Criterios poco claros que generen evaluaciones inconsistentes.

**Valor de negocio:** Decisiones estructuradas y comparables; reduce el sesgo subjetivo.

---

### HU-051 — Rellenar scorecard
**Como** Entrevistador (Reclutador/Manager) **quiero** puntuar los criterios y dar una recomendación **para** registrar mi evaluación del candidato.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-050

**Criterios de aceptación**
- **Escenario: envío de evaluación**
  - **Dado** un scorecard asignado
  - **Cuando** el entrevistador puntúa los criterios y elige una recomendación (`strong_yes`…`strong_no`) y envía
  - **Entonces** se guarda con su autor y fecha (`submitted_at`).
- **Escenario: borrador**
  - **Cuando** guarda sin enviar
  - **Entonces** se conserva como borrador editable.

**Riesgos**
- Pérdida de datos por cierre de sesión → autoguardado.

**Valor de negocio:** Captura estructurada de la opinión de cada evaluador (CU-3, paso 1-2).

---

### HU-052 — Edición colaborativa en tiempo real
**Como** Entrevistador **quiero** ver en vivo los cambios de mis compañeros en el scorecard/candidatura **para** colaborar como en un documento compartido.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 3 pts · **Dependencias:** HU-007, HU-051

**Criterios de aceptación**
- **Escenario: propagación en vivo**
  - **Dado** dos entrevistadores en el mismo scorecard
  - **Cuando** uno modifica un criterio o comentario
  - **Entonces** el otro ve el cambio en < 1 s sin recargar (CU-3, paso 2).
- **Escenario: presencia**
  - **Cuando** varios usuarios están viendo el recurso
  - **Entonces** se muestra quién está presente.

**Riesgos**
- Inconsistencias de estado en reconexiones → re-sincronización (HU-007).

**Valor de negocio:** Experiencia colaborativa en vivo, ventaja competitiva central del PRD.

---

### HU-053 — Comentarios sobre la candidatura
**Como** Entrevistador **quiero** dejar comentarios sobre una candidatura **para** compartir contexto con el equipo.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-007

**Criterios de aceptación**
- **Escenario: comentar**
  - **Dado** una candidatura
  - **Cuando** un usuario publica un comentario
  - **Entonces** se guarda con autor y fecha y aparece en tiempo real para el resto del equipo.

**Riesgos**
- Comentarios sensibles/discriminatorios → visibilidad solo interna y auditoría.

**Valor de negocio:** Centraliza la conversación (hoy dispersa en email/Excel, según el PRD).

---

### HU-054 — Menciones @ y notificación instantánea
**Como** Entrevistador **quiero** mencionar a un compañero con `@` **para** pedirle su opinión y que se entere al instante.
**Prioridad:** Should · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-053, HU-007

**Criterios de aceptación**
- **Escenario: mención**
  - **Dado** un comentario que menciona a un usuario de la organización
  - **Cuando** se publica
  - **Entonces** el mencionado recibe una notificación instantánea con el enlace al contexto (CU-3, paso 3-4).
- **Escenario: usuario no válido**
  - **Cuando** se menciona a alguien fuera de la organización
  - **Entonces** no se sugiere ni notifica.

**Riesgos**
- Exceso de notificaciones → preferencias de notificación.

**Valor de negocio:** Acelera la colaboración y la toma de decisiones.

---

### HU-055 — Resolución de edición concurrente
**Como** Entrevistador **quiero** que las ediciones simultáneas no se pisen **para** no perder información del equipo.
**Prioridad:** Should · **Fase:** MVP · **Estimación:** 3 pts · **Dependencias:** HU-052

**Criterios de aceptación**
- **Escenario: edición concurrente**
  - **Dado** dos entrevistadores editando el mismo scorecard a la vez
  - **Cuando** ambos guardan cambios
  - **Entonces** se resuelve por bloqueo de campo o fusión sin pérdida de datos (CU-3, flujo alternativo 2a).

**Riesgos**
- Complejidad de la fusión → empezar por bloqueo de campo, evolucionar a CRDT/OT si hace falta.

**Valor de negocio:** Integridad de las evaluaciones; confianza en la herramienta colaborativa.

---

### HU-056 — Consolidación de puntuaciones y decisión
**Como** Hiring Manager **quiero** ver las puntuaciones consolidadas y registrar la decisión final **para** cerrar la evaluación de forma colegiada y trazable.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-051

**Criterios de aceptación**
- **Escenario: consolidación**
  - **Dado** que todos los entrevistadores enviaron su scorecard
  - **Cuando** el manager abre la evaluación
  - **Entonces** ve las puntuaciones agregadas y las recomendaciones de cada uno (CU-3, paso 5).
- **Escenario: decisión final**
  - **Cuando** el manager registra la decisión (avanzar/rechazar/oferta)
  - **Entonces** se guarda con trazabilidad y mueve la candidatura en consecuencia (CU-3, paso 6).

**Riesgos**
- Decidir sin todas las evaluaciones → indicar evaluaciones pendientes.

**Valor de negocio:** Decisiones basadas en datos y colegiadas; cierra el bucle de CU-3.

---

### HU-057 — Marcar caso "requiere debate"
**Como** Hiring Manager **quiero** que el sistema señale discrepancias fuertes entre evaluadores **para** abrir un debate antes de decidir.
**Prioridad:** Could · **Fase:** Fase 2 · **Estimación:** 1 pt · **Dependencias:** HU-056

**Criterios de aceptación**
- **Escenario: discrepancia**
  - **Dado** evaluaciones con recomendaciones opuestas o empate
  - **Cuando** se consolidan
  - **Entonces** el caso se marca como "requiere debate" (CU-3, flujo alternativo 5a).

**Riesgos**
- Definir el umbral de "discrepancia fuerte".

**Valor de negocio:** Mejora la calidad de la decisión y reduce contrataciones fallidas.

---

# Épica E10 — Motor de automatización sin código

### HU-058 — Crear regla disparador → condición → acción
**Como** Reclutador **quiero** crear reglas "cuando ocurra X, si se cumple Y, haz Z" sin programar **para** automatizar tareas repetitivas.
**Prioridad:** Should · **Fase:** Fase 3 · **Estimación:** 3 pts · **Dependencias:** HU-005, HU-039

**Criterios de aceptación**
- **Escenario: crear regla**
  - **Dado** un reclutador
  - **Cuando** define un disparador (p. ej. `application.stage_changed`), condiciones y una acción
  - **Entonces** se guarda una `AutomationRule` asociada a la vacante, activa por defecto.
- **Escenario: validación**
  - **Cuando** la regla es incompleta o contradictoria
  - **Entonces** no se guarda y se explica el problema.

**Riesgos**
- Reglas que generen bucles o efectos masivos → límites de ejecución y detección de ciclos.

**Valor de negocio:** Motor de automatización sin código, ventaja competitiva del PRD; elimina trabajo manual.

---

### HU-059 — Acción: mover candidato automáticamente
**Como** Reclutador **quiero** que una regla mueva candidatos de etapa automáticamente **para** ahorrar gestión manual.
**Prioridad:** Should · **Fase:** Fase 3 · **Estimación:** 2 pts · **Dependencias:** HU-058

**Criterios de aceptación**
- **Escenario: movimiento automático**
  - **Dado** una regla activa con acción "mover a etapa"
  - **Cuando** se cumple su disparador y condición (p. ej. score ≥ umbral)
  - **Entonces** la candidatura se mueve y queda registrado que lo hizo una automatización.

**Riesgos**
- Movimientos no deseados por condiciones mal definidas → modo simulación/log.

**Valor de negocio:** Acelera el embudo y reduce carga operativa.

---

### HU-060 — Acción: enviar email automático
**Como** Reclutador **quiero** que una regla envíe emails automáticos a candidatos **para** comunicarme a tiempo sin esfuerzo manual.
**Prioridad:** Should · **Fase:** Fase 3 · **Estimación:** 2 pts · **Dependencias:** HU-058

**Criterios de aceptación**
- **Escenario: email automático**
  - **Dado** una regla con acción "enviar email" y una plantilla
  - **Cuando** se dispara
  - **Entonces** se envía el email personalizado al candidato y se registra el envío.

**Riesgos**
- Emails erróneos masivos → previsualización y plantillas aprobadas.

**Valor de negocio:** Mejora la experiencia de candidato con comunicación oportuna.

---

### HU-061 — Acción: crear tarea / solicitar prueba
**Como** Reclutador **quiero** que una regla cree tareas o solicite pruebas automáticamente **para** orquestar el proceso sin intervención.
**Prioridad:** Could · **Fase:** Fase 3 · **Estimación:** 2 pts · **Dependencias:** HU-058, HU-042

**Criterios de aceptación**
- **Escenario: acción compuesta**
  - **Dado** una regla con acción "solicitar prueba" o "crear tarea"
  - **Cuando** se dispara
  - **Entonces** se ejecuta la acción (p. ej. envío de prueba) y se registra.

**Riesgos**
- Dependencia de otros módulos (pruebas) que deben existir.

**Valor de negocio:** Automatización de extremo a extremo del pipeline.

---

### HU-062 — Activar/desactivar y log de ejecución de reglas
**Como** Reclutador **quiero** activar/desactivar reglas y ver su historial de ejecución **para** controlarlas y depurarlas.
**Prioridad:** Should · **Fase:** Fase 3 · **Estimación:** 2 pts · **Dependencias:** HU-058

**Criterios de aceptación**
- **Escenario: activar/desactivar**
  - **Cuando** el reclutador desactiva una regla
  - **Entonces** deja de ejecutarse pero se conserva.
- **Escenario: log**
  - **Cuando** una regla se ejecuta
  - **Entonces** se registra (disparador, resultado, candidatura afectada) y es consultable.

**Riesgos**
- Falta de visibilidad sobre por qué se ejecutó algo → log detallado.

**Valor de negocio:** Control, confianza y capacidad de auditoría del motor de automatización.

---

# Épica E11 — Gestión de ofertas y contratación

### HU-063 — Generar oferta
**Como** Reclutador **quiero** generar una oferta para un candidato **para** formalizar la propuesta de contratación.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-056

**Criterios de aceptación**
- **Escenario: crear oferta**
  - **Dado** un candidato en etapa de oferta
  - **Cuando** el reclutador genera una oferta con salario, moneda y fecha de inicio
  - **Entonces** se crea una `Offer` en estado `draft` asociada a la candidatura.

**Riesgos**
- Errores en datos económicos sensibles → validación y revisión.

**Valor de negocio:** Cierra el ciclo hacia la contratación de forma trazable.

---

### HU-064 — Aprobación de la oferta
**Como** Hiring Manager **quiero** aprobar la oferta antes de enviarla **para** asegurar el control sobre las condiciones.
**Prioridad:** Should · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-063

**Criterios de aceptación**
- **Escenario: aprobación**
  - **Dado** una oferta en `draft`
  - **Cuando** el manager la aprueba
  - **Entonces** queda lista para enviarse.
- **Escenario: rechazo**
  - **Cuando** la rechaza con comentarios
  - **Entonces** vuelve a edición.

**Riesgos**
- Cuellos de botella en la aprobación.

**Valor de negocio:** Gobernanza sobre el compromiso económico.

---

### HU-065 — Enviar oferta y registrar respuesta
**Como** Reclutador **quiero** enviar la oferta al candidato y registrar su respuesta **para** saber si se acepta o rechaza.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 2 pts · **Dependencias:** HU-063

**Criterios de aceptación**
- **Escenario: envío**
  - **Dado** una oferta lista
  - **Cuando** se envía al candidato
  - **Entonces** pasa a `sent` y el candidato la recibe.
- **Escenario: respuesta**
  - **Cuando** el candidato acepta o rechaza
  - **Entonces** la oferta pasa a `accepted`/`declined` y se notifica al equipo.

**Riesgos**
- Falta de respuesta → recordatorios y fecha límite.

**Valor de negocio:** Cierra la negociación con trazabilidad del resultado.

---

### HU-066 — Cerrar candidatura como *Hired*
**Como** Reclutador **quiero** marcar al candidato como contratado y cerrar el proceso **para** completar el ciclo y disparar métricas/automatizaciones.
**Prioridad:** Must · **Fase:** MVP · **Estimación:** 1 pt · **Dependencias:** HU-065

**Criterios de aceptación**
- **Escenario: contratación**
  - **Dado** una oferta `accepted`
  - **Cuando** el reclutador cierra el proceso
  - **Entonces** la candidatura pasa a `hired`, se calcula el time-to-hire y se puede cerrar la vacante (HU-015).

**Riesgos**
- Cerrar sin actualizar el resto de candidaturas → gestionar candidatos restantes.

**Valor de negocio:** Cierra el ciclo de extremo a extremo del PRD; alimenta la métrica clave de time-to-hire.

---

# Épica E12 — Analítica y reporting

### HU-067 — Dashboard de métricas de embudo
**Como** Hiring Manager **quiero** un dashboard con las métricas clave de mis procesos **para** tomar decisiones basadas en datos.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 3 pts · **Dependencias:** HU-039, HU-066

**Criterios de aceptación**
- **Escenario: visión global**
  - **Dado** vacantes con actividad
  - **Cuando** el manager abre el dashboard
  - **Entonces** ve candidatos por etapa, vacantes activas y conversión, filtrable por vacante y periodo, solo de su organización.

**Riesgos**
- Cálculos costosos en tiempo real → agregaciones precalculadas.

**Valor de negocio:** Decisiones basadas en datos, uno de los problemas que el PRD busca resolver.

---

### HU-068 — Métrica de time-to-hire
**Como** Hiring Manager **quiero** ver el time-to-hire por vacante y agregado **para** medir y mejorar la eficiencia de la contratación.
**Prioridad:** Should · **Fase:** Fase 2 · **Estimación:** 2 pts · **Dependencias:** HU-066

**Criterios de aceptación**
- **Escenario: cálculo**
  - **Dado** vacantes con contrataciones
  - **Cuando** se calcula
  - **Entonces** se muestra el tiempo medio desde publicación hasta contratación, por vacante y agregado.

**Riesgos**
- Definición ambigua de inicio/fin → documentar la fórmula.

**Valor de negocio:** Es la **métrica clave** del PRD; demuestra el ROI del producto ("contratar en la mitad de tiempo").

---

### HU-069 — Analítica de fuentes de candidatos
**Como** Reclutador **quiero** saber de qué fuentes vienen los mejores candidatos **para** invertir en los canales más efectivos.
**Prioridad:** Could · **Fase:** Fase 2 · **Estimación:** 2 pts · **Dependencias:** HU-067

**Criterios de aceptación**
- **Escenario: por fuente**
  - **Dado** candidaturas con `source`
  - **Cuando** se analiza
  - **Entonces** se muestran volumen, conversión y contrataciones por fuente.

**Riesgos**
- Atribución incompleta si no se captura bien la fuente.

**Valor de negocio:** Optimiza la inversión en captación.

---

### HU-070 — Reporte de diversidad / EEO
**Como** Hiring Manager **quiero** reportes de diversidad y cumplimiento EEO **para** demostrar prácticas justas y cumplir normativa.
**Prioridad:** Could · **Fase:** Fase 3 · **Estimación:** 3 pts · **Dependencias:** HU-008, HU-067

**Criterios de aceptación**
- **Escenario: reporte agregado**
  - **Dado** datos demográficos recogidos con consentimiento
  - **Cuando** se genera el reporte
  - **Entonces** se muestran métricas agregadas y anonimizadas, sin exponer individuos.

**Riesgos**
- Manejo muy sensible de datos protegidos → agregación y anonimización estrictas.

**Valor de negocio:** Cumplimiento EEO (diferenciador del PRD) y reducción de riesgo legal.

---

### HU-071 — Exportar reportes
**Como** Hiring Manager **quiero** exportar reportes (CSV/PDF) **para** compartirlos fuera de la plataforma.
**Prioridad:** Could · **Fase:** Fase 3 · **Estimación:** 1 pt · **Dependencias:** HU-067

**Criterios de aceptación**
- **Escenario: exportación**
  - **Dado** un reporte visible
  - **Cuando** el usuario lo exporta
  - **Entonces** se descarga un fichero con los mismos datos y filtros aplicados.

**Riesgos**
- Exportar datos personales fuera de control → restringir por rol y registrar la exportación.

**Valor de negocio:** Facilita reporting a stakeholders y dirección.

---

## Resumen de cobertura

- **71 historias** distribuidas en **13 épicas** (E0–E12).
- **Fase 1 — MVP:** 37 historias que cubren el flujo extremo a extremo (CU-1, CU-2, CU-3) más los enablers técnicos imprescindibles.
- **Fase 2 — Crecimiento:** 24 historias (integraciones externas, pruebas, calendarios, analítica, compliance).
- **Fase 3 — Diferenciación/escala:** 10 historias (automatización sin código, EEO, versionado).
- Todas las historias están estimadas en **1, 2 o 3 puntos** (≤ 3 jornadas), con criterios de aceptación **Dado/Cuando/Entonces**, riesgos y valor de negocio explícitos.

---

# Backlog priorizado

> Lista única y ordenada de las **71 historias**, lista para planificar sprints. El orden (`#`) refleja la prioridad ya definida y respeta las **dependencias** para que cada historia sea abordable cuando se llega a ella.

**Criterio de ordenación:**
1. **Fase** (MVP → Fase 2 → Fase 3) — entrega de valor incremental.
2. **MoSCoW** dentro de cada fase (Must → Should → Could) — qué tan necesaria es para el flujo.
3. **Dependencias** — los habilitadores y prerrequisitos van antes que lo que los necesita.

**Capacidad estimada:** 154 puntos en total · MVP = 82 pts · Fase 2 = 52 pts · Fase 3 = 20 pts.

## Bloque 1 — MVP · Must (flujo núcleo imprescindible)

| # | ID | Historia | Épica | MoSCoW | Pts | Dependencias |
|---|---|---|---|---|---|---|
| 1 | HU-001 | Aislamiento de datos multi-tenant | E0 | Must | 3 | — |
| 2 | HU-002 | Registro y autenticación | E0 | Must | 3 | HU-001 |
| 3 | HU-003 | Control de acceso por roles (RBAC) | E0 | Must | 2 | HU-002 |
| 4 | HU-005 | Bus de eventos para procesado asíncrono | E0 | Must | 3 | — |
| 5 | HU-006 | Almacenamiento de objetos para CVs | E0 | Must | 2 | HU-001 |
| 6 | HU-007 | Canal de tiempo real (WebSocket + pub/sub) | E0 | Must | 3 | HU-002 |
| 7 | HU-009 | Crear vacante (borrador) | E1 | Must | 2 | HU-003 |
| 8 | HU-010 | Editar vacante | E1 | Must | 1 | HU-009 |
| 9 | HU-011 | Aprobación de vacante por el manager | E1 | Must | 3 | HU-009, HU-003 |
| 10 | HU-016 | Generar descripción de puesto con IA | E2 | Must | 3 | HU-009, HU-005 |
| 11 | HU-019 | Publicar en la página de empleo propia | E3 | Must | 2 | HU-011 |
| 12 | HU-025 | Formulario de candidatura (career site) | E4 | Must | 2 | HU-019, HU-006 |
| 13 | HU-027 | Parsing automático del CV | E4 | Must | 3 | HU-005, HU-006 |
| 14 | HU-031 | Puntuar candidato frente a la vacante | E5 | Must | 3 | HU-027 |
| 15 | HU-032 | Explicación de la puntuación (factores) | E5 | Must | 3 | HU-031 |
| 16 | HU-033 | Shortlist sugerida / ranking | E5 | Must | 2 | HU-031 |
| 17 | HU-034 | Baja confianza → revisión humana | E5 | Must | 2 | HU-031 |
| 18 | HU-037 | Definir etapas del pipeline por vacante | E6 | Must | 2 | HU-009 |
| 19 | HU-038 | Vista Kanban del pipeline | E6 | Must | 3 | HU-037, HU-033 |
| 20 | HU-039 | Mover candidato de etapa (drag & drop) | E6 | Must | 2 | HU-038 |
| 21 | HU-040 | Rechazar candidato con motivo | E6 | Must | 1 | HU-038 |
| 22 | HU-045 | Agendar entrevista manualmente | E8 | Must | 2 | HU-039 |
| 23 | HU-050 | Definir y asignar scorecard | E9 | Must | 2 | HU-045 |
| 24 | HU-051 | Rellenar scorecard | E9 | Must | 2 | HU-050 |
| 25 | HU-052 | Edición colaborativa en tiempo real | E9 | Must | 3 | HU-007, HU-051 |
| 26 | HU-053 | Comentarios sobre la candidatura | E9 | Must | 2 | HU-007 |
| 27 | HU-056 | Consolidación de puntuaciones y decisión | E9 | Must | 2 | HU-051 |
| 28 | HU-063 | Generar oferta | E11 | Must | 2 | HU-056 |
| 29 | HU-065 | Enviar oferta y registrar respuesta | E11 | Must | 2 | HU-063 |
| 30 | HU-066 | Cerrar candidatura como *Hired* | E11 | Must | 1 | HU-065 |

_Subtotal: 30 historias · 68 pts._

## Bloque 2 — MVP · Should (completan la experiencia del MVP)

| # | ID | Historia | Épica | MoSCoW | Pts | Dependencias |
|---|---|---|---|---|---|---|
| 31 | HU-004 | Gestión de usuarios de la organización | E0 | Should | 2 | HU-003 |
| 32 | HU-015 | Cerrar vacante | E1 | Should | 1 | HU-009 |
| 33 | HU-017 | Mejorar/reescribir descripción con IA | E2 | Should | 2 | HU-016 |
| 34 | HU-028 | Gestión de CV ilegible/corrupto | E4 | Should | 2 | HU-027 |
| 35 | HU-054 | Menciones @ y notificación instantánea | E9 | Should | 2 | HU-053, HU-007 |
| 36 | HU-055 | Resolución de edición concurrente | E9 | Should | 3 | HU-052 |
| 37 | HU-064 | Aprobación de la oferta | E11 | Should | 2 | HU-063 |

_Subtotal: 7 historias · 14 pts. **Total MVP: 37 historias · 82 pts.**_

## Bloque 3 — Fase 2 · Should (crecimiento)

| # | ID | Historia | Épica | MoSCoW | Pts | Dependencias |
|---|---|---|---|---|---|---|
| 38 | HU-008 | Registro de auditoría y trazabilidad | E0 | Should | 2 | HU-003 |
| 39 | HU-013 | Plantillas reutilizables de vacante | E1 | Should | 2 | HU-009 |
| 40 | HU-020 | Multiposting a portales externos | E3 | Should | 3 | HU-019, HU-005 |
| 41 | HU-021 | Sincronización de estado por canal | E3 | Should | 2 | HU-020 |
| 42 | HU-022 | Reintento y notificación de fallo por canal | E3 | Should | 2 | HU-020 |
| 43 | HU-026 | Captura desde portales externos | E4 | Should | 3 | HU-020 |
| 44 | HU-029 | Deduplicación de candidatos | E4 | Should | 2 | HU-025, HU-026 |
| 45 | HU-030 | Consentimiento GDPR y retención | E4 | Should | 3 | HU-025 |
| 46 | HU-036 | Filtros y búsqueda de candidatos | E5 | Should | 2 | HU-027 |
| 47 | HU-041 | Métricas de embudo por etapa | E6 | Should | 2 | HU-038 |
| 48 | HU-042 | Enviar prueba a candidato | E7 | Should | 2 | HU-039 |
| 49 | HU-043 | Candidato realiza la prueba online | E7 | Should | 3 | HU-042 |
| 50 | HU-044 | Recogida automática de resultados | E7 | Should | 2 | HU-043 |
| 51 | HU-046 | Integración con Google/Microsoft Calendar | E8 | Should | 3 | HU-045 |
| 52 | HU-047 | Disponibilidad compartida y selección de slot | E8 | Should | 3 | HU-046 |
| 53 | HU-048 | Envío automático de invitaciones | E8 | Should | 2 | HU-045 |
| 54 | HU-067 | Dashboard de métricas de embudo | E12 | Should | 3 | HU-039, HU-066 |
| 55 | HU-068 | Métrica de time-to-hire | E12 | Should | 2 | HU-066 |

_Subtotal: 18 historias · 43 pts._

## Bloque 4 — Fase 2 · Could

| # | ID | Historia | Épica | MoSCoW | Pts | Dependencias |
|---|---|---|---|---|---|---|
| 56 | HU-018 | Detección de lenguaje sesgado | E2 | Could | 2 | HU-016 |
| 57 | HU-023 | Despublicar / actualizar publicación | E3 | Could | 1 | HU-020, HU-015 |
| 58 | HU-035 | Re-evaluación / re-scoring bajo demanda | E5 | Could | 2 | HU-031 |
| 59 | HU-049 | Reprogramar / cancelar entrevista | E8 | Could | 1 | HU-045 |
| 60 | HU-057 | Marcar caso "requiere debate" | E9 | Could | 1 | HU-056 |
| 61 | HU-069 | Analítica de fuentes de candidatos | E12 | Could | 2 | HU-067 |

_Subtotal: 6 historias · 9 pts. **Total Fase 2: 24 historias · 52 pts.**_

## Bloque 5 — Fase 3 · Should (diferenciación)

| # | ID | Historia | Épica | MoSCoW | Pts | Dependencias |
|---|---|---|---|---|---|---|
| 62 | HU-058 | Crear regla disparador → condición → acción | E10 | Should | 3 | HU-005, HU-039 |
| 63 | HU-059 | Acción: mover candidato automáticamente | E10 | Should | 2 | HU-058 |
| 64 | HU-060 | Acción: enviar email automático | E10 | Should | 2 | HU-058 |
| 65 | HU-062 | Activar/desactivar y log de ejecución de reglas | E10 | Should | 2 | HU-058 |

_Subtotal: 4 historias · 9 pts._

## Bloque 6 — Fase 3 · Could

| # | ID | Historia | Épica | MoSCoW | Pts | Dependencias |
|---|---|---|---|---|---|---|
| 66 | HU-012 | Clonar vacante | E1 | Could | 1 | HU-009 |
| 67 | HU-014 | Versionado de vacantes | E1 | Could | 2 | HU-010, HU-008 |
| 68 | HU-024 | Compartir en redes sociales | E3 | Could | 2 | HU-019 |
| 69 | HU-061 | Acción: crear tarea / solicitar prueba | E10 | Could | 2 | HU-058, HU-042 |
| 70 | HU-070 | Reporte de diversidad / EEO | E12 | Could | 3 | HU-008, HU-067 |
| 71 | HU-071 | Exportar reportes | E12 | Could | 1 | HU-067 |

_Subtotal: 6 historias · 11 pts. **Total Fase 3: 10 historias · 20 pts.**_

---

# Tareas técnicas — HU-039 · Mover candidato de etapa (drag & drop)

> Desglose técnico de implementación de la historia **HU-039** para el equipo de desarrollo.
> **Historia de referencia:** *Como Reclutador quiero arrastrar un candidato entre etapas para avanzar el proceso de forma intuitiva.*

## Decisiones de diseño acordadas (contexto)

| Tema | Decisión |
|---|---|
| **Backend** | .NET 10 · **Clean Architecture + CQRS** (MediatR) · **Minimal APIs** · **EF Core 10** |
| **Base de datos** | **SQL Server** (concurrencia optimista con `rowversion`) |
| **Frontend** | **React** + **dnd-kit** (drag & drop accesible) + **TanStack Query** (estado de servidor y actualización optimista) |
| **Reglas de transición** | **Libres** entre etapas; solo se valida que la etapa destino pertenezca al pipeline de la vacante de la candidatura |
| **Deshacer** | **Rollback optimista en cliente** ante error (sin undo de servidor) |
| **Tiempo real** | Fuera de alcance. Solo se publica el evento de integración `application.stage_changed` en el bus (RabbitMQ, vía HU-005) |

## Requisitos transversales (aplican a todas las tareas)

- **Multi-tenant (HU-001):** toda consulta y comando se filtra por `organization_id` del usuario autenticado. Un recurso de otra organización devuelve **404** (no revela existencia).
- **Autorización (HU-003):** solo roles `recruiter` y `admin` pueden mover candidatos; `hiring_manager` recibe **403**.
- **Contrato de error:** respuestas de error en formato **RFC 7807 `ProblemDetails`** con un `code` estable para que el frontend reaccione (p. ej. `stage_not_in_pipeline`, `concurrency_conflict`, `application_terminal_state`).
- **Idempotencia/consistencia:** la actualización de etapa y la publicación del evento deben ser **atómicas** (patrón Outbox).

---

## A. Base de datos (SQL Server + EF Core 10)

### HU-039-T01 · Token de concurrencia optimista en `Application`
- **Objetivo:** evitar que dos movimientos concurrentes se pisen y soportar la detección de conflictos (riesgo de "cambios accidentales").
- **Detalle técnico:**
  - Añadir columna `RowVersion` (`rowversion`/`timestamp`) a la tabla `Applications`.
  - Configurar en EF Core como token de concurrencia: `.IsRowVersion()` en el `IEntityTypeConfiguration<Application>`.
  - Generar y revisar la **migración EF Core** (`dotnet ef migrations add Application_RowVersion`).
- **DoD:** la migración aplica en limpio y sobre datos existentes; un `SaveChanges` con `RowVersion` desactualizado lanza `DbUpdateConcurrencyException`.
- **Estimación:** 1 h · **Dependencias:** —

### HU-039-T02 · Índice para el tablero y la operación de movimiento
- **Objetivo:** rendimiento de las consultas del Kanban (filtrado por vacante y etapa) y del `load` previo al movimiento.
- **Detalle técnico:** índice no clúster sobre `Applications (JobId, CurrentStageId)` (incluyendo `Status`); revisar plan de ejecución.
- **DoD:** las consultas del tablero usan el índice (sin scans) en un dataset de prueba representativo.
- **Estimación:** 0,5 h · **Dependencias:** HU-039-T01

### HU-039-T03 *(recomendada, soporte futuro)* · Registro de transición de etapa
- **Objetivo:** persistir el histórico origen→destino para auditoría (HU-008) y métricas de embudo (HU-041). No es estrictamente necesaria para el caso de uso, pero es barata y habilita historias posteriores.
- **Detalle técnico:** tabla `ApplicationStageTransitions` (`Id`, `ApplicationId`, `FromStageId`, `ToStageId`, `MovedByUserId`, `OccurredAt`, `OrganizationId`); insertar dentro de la **misma transacción** del movimiento.
- **DoD:** cada movimiento exitoso crea exactamente un registro de transición coherente con el evento publicado.
- **Estimación:** 1,5 h · **Dependencias:** HU-039-T01

---

## B. Dominio (Domain layer)

### HU-039-T04 · Comportamiento de dominio `MoveToStage` en el agregado `Application`
- **Objetivo:** encapsular la regla de negocio del cambio de etapa en el dominio, no en el handler.
- **Detalle técnico:**
  - Método `Application.MoveToStage(Stage destinationStage, UserId movedBy)`.
  - **Invariantes:**
    - La etapa destino debe pertenecer al **mismo `JobId`** que la candidatura → si no, `DomainException` mapeada a `stage_not_in_pipeline`.
    - La candidatura **no** puede estar en estado terminal (`hired`, `withdrawn`) → `application_terminal_state`. (Mover desde/hacia `rejected` se gestiona en HU-040.)
    - Si `destinationStage == CurrentStage` → **no-op** (operación idempotente, sin evento).
  - Al cambiar, registra el **evento de dominio** `ApplicationStageChanged(applicationId, jobId, fromStageId, toStageId, movedBy, organizationId)`.
- **DoD:** cubierto por tests unitarios (ver T12); el agregado nunca queda en estado inválido.
- **Estimación:** 2 h · **Dependencias:** —

---

## C. Aplicación (Application layer · CQRS con MediatR)

### HU-039-T05 · Command + Handler `MoveApplicationToStage`
- **Objetivo:** orquestar el caso de uso siguiendo CQRS.
- **Detalle técnico:**
  - `MoveApplicationToStageCommand { ApplicationId, ToStageId, RowVersion }` → `IRequest<MoveResultDto>`.
  - Handler:
    1. Carga la `Application` **filtrada por `organization_id`** (si no existe → resultado `NotFound`).
    2. Carga la `Stage` destino (tenant-scoped).
    3. Asigna el `RowVersion` recibido a la entidad rastreada (para que EF detecte conflicto).
    4. Invoca `application.MoveToStage(...)` (T04).
    5. Persiste vía `SaveChangesAsync`; captura `DbUpdateConcurrencyException` → resultado `Conflict`.
  - Devuelve el nuevo `RowVersion` y la etapa actual.
- **DoD:** el handler no contiene lógica de negocio (delega en el dominio) y traduce los fallos a resultados tipados (sin lanzar excepciones de control de flujo al endpoint).
- **Estimación:** 2,5 h · **Dependencias:** HU-039-T04

### HU-039-T06 · Validación de entrada (FluentValidation)
- **Objetivo:** rechazar peticiones malformadas antes de tocar el dominio.
- **Detalle técnico:** `MoveApplicationToStageCommandValidator`: `ApplicationId`/`ToStageId` no vacíos (GUID válido), `RowVersion` presente; registrado como `IPipelineBehavior` de MediatR → respuesta **400**.
- **DoD:** peticiones inválidas devuelven 400 con detalle por campo, sin alcanzar el handler.
- **Estimación:** 0,5 h · **Dependencias:** HU-039-T05

### HU-039-T07 · Autorización (RBAC + tenant) como behavior
- **Objetivo:** garantizar que solo roles permitidos ejecuten el comando.
- **Detalle técnico:** `AuthorizationBehavior`/policy `CanMoveApplications` (`recruiter`, `admin`); inyectar el `organization_id` del usuario en el contexto del comando. Rol no permitido → **403**.
- **DoD:** test de integración confirma 403 para `hiring_manager` y 200 para `recruiter`/`admin`.
- **Estimación:** 1 h · **Dependencias:** HU-039-T05

### HU-039-T08 · Publicación del evento de integración vía Outbox
- **Objetivo:** publicar `application.stage_changed` en el bus de forma **fiable y atómica** con el cambio de etapa (disparador de HU-058).
- **Detalle técnico:**
  - Mapear el evento de dominio `ApplicationStageChanged` → evento de integración `ApplicationStageChangedIntegrationEvent`.
  - Persistir el evento en una **tabla Outbox** dentro de la misma transacción que el movimiento; un publicador en background lo envía al bus (RabbitMQ / MassTransit) con reintentos.
  - **Payload:** `{ eventId, occurredAt, organizationId, applicationId, jobId, fromStageId, toStageId, movedByUserId, source: "manual_drag_drop" }`.
  - Consumidores idempotentes (`eventId` como clave de deduplicación) — alineado con HU-005.
- **DoD:** ante un fallo del bus, el evento permanece en el Outbox y se reintenta; nunca se pierde ni se duplica un cambio de etapa.
- **Estimación:** 2,5 h · **Dependencias:** HU-039-T05 (y HU-005 disponible)

---

## D. API (Minimal API endpoint)

### HU-039-T09 · Endpoint `PATCH /api/v1/applications/{applicationId}/stage`
- **Objetivo:** exponer el caso de uso al frontend.
- **Detalle técnico:**
  - Minimal API que envía el `MoveApplicationToStageCommand` a MediatR.
  - **Request:** `{ "toStageId": "<guid>", "rowVersion": "<base64>" }`.
  - **Response 200:** `{ "applicationId", "currentStageId", "rowVersion" }` (nuevo token).
  - **Mapa de códigos:**
    | Resultado | HTTP | `code` |
    |---|---|---|
    | Movimiento OK | 200 | — |
    | Entrada inválida | 400 | `validation_error` |
    | Sin permiso | 403 | `forbidden` |
    | Candidatura/etapa inexistente o de otro tenant | 404 | `not_found` |
    | Etapa destino fuera del pipeline | 422 | `stage_not_in_pipeline` |
    | Candidatura en estado terminal | 422 | `application_terminal_state` |
    | Conflicto de concurrencia | 409 | `concurrency_conflict` |
  - Documentar en **OpenAPI/Swagger**.
- **DoD:** el contrato queda publicado en Swagger y todos los códigos están cubiertos por tests de integración (T13).
- **Estimación:** 1,5 h · **Dependencias:** HU-039-T05..T08

---

## E. Frontend (React + dnd-kit + TanStack Query)

### HU-039-T10 · Drag & drop accesible en el tablero Kanban
- **Objetivo:** permitir arrastrar tarjetas de candidato entre columnas (etapas).
- **Detalle técnico:**
  - Integrar **dnd-kit** sobre el tablero de HU-038: `DndContext`, columnas como `droppable`, tarjetas como `draggable`.
  - Soporte de **teclado** y `aria-*` (dnd-kit lo provee) para accesibilidad.
  - Feedback visual: *drag overlay*, resaltado de la columna destino.
- **DoD:** se puede mover una tarjeta con ratón y con teclado; la columna destino se resalta durante el arrastre.
- **Estimación:** 2,5 h · **Dependencias:** HU-038 entregada

### HU-039-T11 · Mutación con actualización optimista y rollback ante error
- **Objetivo:** UX fluida y cumplir el riesgo "permitir deshacer" mediante rollback automático.
- **Detalle técnico:**
  - `useMutation` (TanStack Query) que llama al endpoint T09 enviando `toStageId` + `rowVersion` de la tarjeta.
  - `onMutate`: mover la tarjeta en la caché de inmediato (optimista) y guardar el estado previo.
  - `onError`: **revertir** la tarjeta a su columna original y mostrar un *toast* con el mensaje según `code`:
    - `409 concurrency_conflict` → mensaje "El tablero cambió, se actualizó la vista" + `invalidateQueries` (refetch).
    - `422 stage_not_in_pipeline` / `application_terminal_state` → mensaje explicativo; la tarjeta vuelve.
    - `403`/`404` → mensaje genérico.
  - `onSuccess`: fijar el `rowVersion` devuelto en la caché de esa tarjeta.
- **DoD:** ante caída de red o cualquier error 4xx/5xx, la tarjeta regresa visualmente a su columna de origen sin recargar; tras un 409 la vista queda sincronizada con el servidor.
- **Estimación:** 2,5 h · **Dependencias:** HU-039-T09, HU-039-T10

---

## F. Pruebas (Testing)

### HU-039-T12 · Tests unitarios de dominio y handler
- **Detalle técnico:** xUnit. Dominio (T04): mover válido emite el evento; etapa de otra vacante lanza `stage_not_in_pipeline`; estado terminal lanza `application_terminal_state`; misma etapa = no-op sin evento. Handler (T05): mapea resultados `NotFound`/`Conflict` correctamente (con dependencias *mockeadas*).
- **DoD:** cobertura de todos los caminos del dominio y de los resultados del handler; verde en CI.
- **Estimación:** 2 h · **Dependencias:** HU-039-T04, HU-039-T05

### HU-039-T13 · Tests de integración de API
- **Detalle técnico:** `WebApplicationFactory` + SQL Server (Testcontainers o LocalDB). Casos: 200 feliz; **404 cross-tenant** (usuario de org A mueve recurso de org B); **403** para `hiring_manager`; **422** etapa fuera de pipeline; **409** concurrencia (dos llamadas con el mismo `rowVersion`); verificación de que se **escribe el evento en el Outbox**.
- **DoD:** todos los códigos del mapa de T09 cubiertos; el test de Outbox confirma exactamente un evento por movimiento exitoso.
- **Estimación:** 3 h · **Dependencias:** HU-039-T09

### HU-039-T14 · Tests de frontend
- **Detalle técnico:** React Testing Library: mover tarjeta → llamada a la API con payload correcto; simular error → la tarjeta vuelve a su columna (rollback) y aparece el toast; simular 409 → se dispara refetch.
- **DoD:** verde en CI; cubre el camino feliz y el rollback ante error.
- **Estimación:** 1,5 h · **Dependencias:** HU-039-T11

---

## Resumen de tareas

| Tarea | Capa | Estimación | Dependencias |
|---|---|---|---|
| T01 · Token de concurrencia en `Application` | BD | 1 h | — |
| T02 · Índice tablero/movimiento | BD | 0,5 h | T01 |
| T03 · Registro de transición *(recomendada)* | BD | 1,5 h | T01 |
| T04 · Dominio `MoveToStage` | Dominio | 2 h | — |
| T05 · Command + Handler | Aplicación | 2,5 h | T04 |
| T06 · Validación (FluentValidation) | Aplicación | 0,5 h | T05 |
| T07 · Autorización (RBAC + tenant) | Aplicación | 1 h | T05 |
| T08 · Publicación del evento (Outbox) | Aplicación | 2,5 h | T05, HU-005 |
| T09 · Endpoint Minimal API | API | 1,5 h | T05–T08 |
| T10 · Drag & drop accesible | Frontend | 2,5 h | HU-038 |
| T11 · Mutación optimista + rollback | Frontend | 2,5 h | T09, T10 |
| T12 · Tests unitarios dominio/handler | QA | 2 h | T04, T05 |
| T13 · Tests de integración API | QA | 3 h | T09 |
| T14 · Tests de frontend | QA | 1,5 h | T11 |

**Esfuerzo total estimado:** ~26,5 h (~24 h sin la tarea recomendada T03). Encaja con la estimación de **2 puntos** de HU-039 considerando paralelización backend/frontend.

## Definición de Hecho (DoD) de HU-039

- [ ] Un reclutador puede mover una tarjeta entre etapas (ratón y teclado) y el cambio persiste (`current_stage_id`).
- [ ] Una transición a una etapa que no pertenece a la vacante se rechaza con mensaje claro (`stage_not_in_pipeline`) y la tarjeta vuelve a su sitio.
- [ ] Se publica el evento `application.stage_changed` de forma fiable (Outbox) en cada movimiento exitoso.
- [ ] Los conflictos de concurrencia (409) y los errores de red revierten la tarjeta y resincronizan la vista, sin recargar.
- [ ] Aislamiento de tenant y RBAC verificados por tests de integración.
- [ ] Endpoint documentado en OpenAPI/Swagger.
- [ ] Tests unitarios, de integración y de frontend en verde en CI.
