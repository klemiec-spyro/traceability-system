# Adsilico Traceability System - Architecture Summary
Status: working architecture note, based on validated email assumptions, Q&A, domain model, event overview, and meeting notes.

## 1. Executive conclusion
The Traceability System should be designed as an event-driven lineage and provenance hub with API access.
Its role is not to execute curation, AI, virtual population, or simulation workflows.
Its role is to capture, validate, persist, expose, and audit what happened across those workflows.
The system of record for traceability should be AWS Aurora PostgreSQL.
Traceability information should be read-only after ingestion; corrections should be represented as new events, not destructive updates.
Small ingestion delays are acceptable because TS records lifecycle facts and evidence, not transactional operations.
No relevant event should be lost; retry, idempotency, auditability, and replay must be first-class concerns.
Free-text and faceted search should be supported over traceability entities, events, metadata, and lineage links.
## 2. Confirmed architectural assumptions
TS provides end-to-end lineage from source clinical data to regulatory/business evidence.
The covered chain is: data provider -> contract -> dataset -> data batch -> data files -> AI model run -> virtual population -> cohort -> simulation workflow/run -> simulation results -> insight/report/evidence.
Lifecycle events must be captured for data changes, curation, release, versioning, AI execution, simulation execution, result creation, and downstream evidence creation.
Two interaction patterns are required:
- asynchronous event ingestion for lifecycle and processing events;
- API-based access for lineage queries, selected entity management, provenance, and downstream consumers.
Aurora PostgreSQL stores the validated traceability state and audit records.
Search can be implemented as PostgreSQL full-text/faceted indexes for MVP, with OpenSearch as a search projection if query volume or faceting complexity requires it.
## 3. Source precedence for modelling decisions
Use the most recent meeting decisions to resolve conflicts in earlier diagrams.
Validated Q&A establishes the baseline architecture and terminology.
The domain model defines useful entities and relationships, but it should be adjusted where later decisions changed semantics.
The event overview should be treated as the initial event catalogue, not as a final persistence schema.
Mock data should prove identifiers, metadata, and relationships, not realistic payload content.
## 4. Core concepts
Artefact: has identity, lifecycle, and traceable events.
Master data object: reference object whose authoritative state is usually in another system.
Process: execution that consumes inputs and creates outputs.
Container: grouping object for artefacts and processes.
Event: immutable statement that something happened in a source system or workflow.
Lineage link: relationship between upstream input, process, and downstream output.
Evidence: report, V&V document, release package, SDLC artifact, or insight used to support decisions or regulatory submissions.
## 5. Updated domain decisions
Simulation System should be treated as a conceptual source label/tag, not as a lifecycle-managed deployable entity.
Simulation Workflow is the traceable and versioned simulation-level entity.
Simulation Workflow is analogous to an AI Model at the conceptual level: executable code asset, structured inputs, outputs, lifecycle, and versions.
Simulation Run groups executions for a project/cohort/device context.
Simulation Workflow Execution is the process-level event/run instance.
Simulation Results are artefacts; result groups are containers when multiple files/logs/status messages are produced.
Insight is the furthest downstream business-facing output.
Insight is a standalone report/deliverable entity, not versioned; improved reruns should create a new insight/report.
Versioned entities: Data Batch, AI Model, Simulation Workflow.
Updated but not independently versioned entities: Client, Project, Data Provider, and other master data.
Virtual Twin, Virtual Chimera, and Virtual Population are not independently versioned unless this decision is explicitly reopened; their generation lineage points to the versioned AI Model/AI Run.
Cohort is a subset of a Virtual Population and should be identified explicitly, but not treated as a separate file artefact.
Medical Device Model can be master/reference data when it is a client-provided CAD/reference, or an artefact when Adsilico creates a derived computational model.
## 6. Target logical architecture
Source systems and registries:
- Registries: Jira projects, Confluence databases, SharePoint repositories, S3 buckets, and similar sources of truth.
- Operational systems: DCS, VPS, SIS/simulation tooling, Python scripts, GitHub Actions, third-party tools.
Ingress layer:
- Event producers emit lifecycle events from scripts, workflow runners, adapters, or source-system integrations.
- Registry adapters can query/poll source-of-truth registries where push events are unavailable.
- S3 and Jira can be event sources or registry sources, depending on the specific workflow.
Event transport:
- Recommended target: EventBridge + SQS FIFO or equivalent durable queue.
- MVP fallback: direct POST to Traceability API, if producers implement retries and idempotency.
- Migration path should keep the event contract stable so REST-only MVP can move to event bus later.
Processing layer:
- Ingestion Service validates event schema, identity references, source trust, required metadata, and idempotency key.
- Ingestion Service writes raw event, derived entity state, lineage links, and audit records transactionally where possible.
- Failed events go to a dead-letter/error queue with replay support.
Storage layer:
- Aurora PostgreSQL is the source of record for entities, lineage links, event ledger, and audit log.
- S3 stores large artefacts/evidence files; TS stores metadata and storage references, not payload contents.
- Search projection/index supports full-text and faceted search.
Access layer:
- Traceability API exposes entity lookup, lineage traversal, provenance export, search, and selected admin operations.
- Reporting/IRS consumes lineage and provenance through APIs and can link generated reports/insights back to simulation runs and results.
- Human UI can use the same APIs for search, lineage graph views, audit review, and event troubleshooting.
## 7. Recommended AWS component view
API Gateway: single external API entry point.
Cognito/OAuth2: authentication for users and service principals.
Traceability API service: read/query operations and controlled entity management.
Ingestion service: event normalization, validation, idempotency, persistence, and error routing.
EventBridge: async event intake and routing from source systems.
SQS FIFO: durable buffering, ordering where required, and retry isolation.
Aurora PostgreSQL: source-of-record relational persistence.
OpenSearch or PostgreSQL FTS: full-text and faceted search.
S3: evidence/report artefact storage and external object references.
CloudWatch/observability: ingestion metrics, DLQ alerts, replay monitoring, latency, and auditability.
## 8. Data persistence pattern
Do not model TS as only one event table or only one current-state schema.
Use both:
- immutable raw event ledger for replay, audit, and debugging;
- normalized traceability tables for queryable entities and lineage.
Core tables should include:
- trace_event: immutable received event metadata and payload reference/body;
- trace_entity: shared entity identity, type, lifecycle status, source reference;
- trace_entity_version: version rows only for versioned entities;
- trace_link: upstream/downstream lineage edges between entities/processes;
- audit_log: append-only write trail, including actor, source, purpose, timestamp;
- ingestion_error / dead_letter_event: rejected or failed events pending correction/replay.
Entity-specific tables should exist where the domain requires strong typing, for example Dataset, DataBatch, AIModel, AIModelRun, VirtualPopulation, Cohort, SimulationWorkflow, SimulationRun, SimulationResult, Insight, VvReport, ReleasePackage.
Master data updates should not delete prior traceability evidence; use metadata update events and audit records.
Deletion/discontinuation in source systems should be captured as events/tombstones, not hard deletion from TS.
## 9. Event model rules
Define events first, then map each event to one or more source implementations.
Every event must have a stable event_type, event_id/idempotency key, occurred_at, emitted_at, source_system, actor/service principal, correlation_id, and schema_version.
Every event should identify the affected entity and, when relevant, upstream inputs and downstream outputs.
Every event should carry enough metadata to rebuild lineage without parsing large files.
Event validation should reject unknown entity references unless the event type explicitly creates the missing entity.
Events should be append-only; corrections use corrective events.
Schema changes must be backward compatible or versioned.
## 10. Initial event domains
Reference/master data events:
- create/update/discontinue Data Provider, Contract, Client, Project, Dataset metadata.
Dataset and batch lifecycle events:
- register Dataset;
- register Data Batch;
- record reception;
- record quarantine;
- record curation;
- record release;
- version Data Batch;
- record deletion/retention/tombstone decision.
AI events:
- create AI Model;
- version AI Model;
- execute AI Model Run;
- create Virtual Twin or Virtual Chimera outputs;
- record AI model discontinuation without removing TS records.
Virtual population events:
- create Virtual Population as output of AI run;
- create/update Cohort membership;
- record VT/VC/VP deletion or source disappearance as tombstone event, not TS deletion.
Simulation events:
- create/version Simulation Workflow;
- execute Simulation Workflow;
- create Simulation Results;
- record result deletion/discontinuation in source storage without removing TS records.
Campaign/container events:
- create/update Simulation Campaign or equivalent grouping container;
- record campaign discontinuation/deletion decision.
Insight/evidence events:
- create Insight/report;
- attach V&V evidence, release package, SDLC artefact, or regulatory evidence;
- link evidence to AI Model, Simulation Workflow/Run, Simulation Result, Project, and Client where applicable.
## 11. Workflow integration approach
Different teams use different tooling, so event emission should not depend on one universal source system.
DCS/data curation may initially emit events through Jira/manual workflow adapters and later through curation scripts.
VPS currently works through Python scripts, so a lightweight Python SDK/package is a practical integration path.
Simulation tooling can emit events at workflow creation, execution start/finish, result creation, and failure points.
S3 events can help detect object creation/deletion, but they should be enriched with domain context before persistence.
Jira transitions can contribute status/progress events, but Jira should not be the only source of scientific lineage.
A shared Python package should provide emit_event(), validate locally, attach correlation IDs, and support retry/outbox behavior.
Folder-based event drops are acceptable as an interim mechanism only if events are durable, idempotent, and monitored.
## 12. Lineage query model
Lineage should be queryable both upstream and downstream.
Example upstream query: Insight -> report -> simulation run -> simulation workflow execution -> cohort -> VT/VC -> AI model run -> data batches -> dataset -> provider/contract/patient/file.
Example downstream query: Dataset/DataBatch -> AI model runs -> virtual populations/cohorts -> simulation runs/results -> insights/evidence.
Lineage should be stored explicitly as relationships created from events, not inferred only from naming conventions or S3 folder paths.
S3 filenames/folders can be supporting metadata, but not the primary lineage model.
## 13. Security and governance
All UI/API access should be authenticated.
Automated producers should use service principals/client credentials.
RBAC should distinguish read-only users, operators, and administrators.
Ingested traceability records should be immutable to normal application users.
Privileged correction flows must create new events and audit entries.
Database triggers or equivalent controls should protect audit and released/locked records from destructive modification.
## 14. Open decisions and required clarification
Obtain and review Kattia's dataset receiving and batch processing workflow documentation.
Review additional workflow visualisations for maintenance, AI model, and simulation processes.
Finalize event names, required parameters, trigger points, inputs, and outputs for each event type.
Decide which Jira/S3/Confluence/SharePoint data should be queried as registries and which should push events.
Confirm whether OpenSearch is required in MVP or whether Aurora PostgreSQL search is sufficient initially.
Confirm master data update policy for client/project records and whether history is audit-only or version-like.
Confirm simulation campaign metadata update rules after completion.
Confirm AI Model lifecycle stages with owners.
Resolve final naming between Simulation Run, Simulation Workflow, Workflow Execution, Simulation Result, and Insight.
Define source ownership for entity IDs and canonical identifiers across systems.
## 15. Implementation recommendation
Start with the event contract, raw event ledger, and core lineage tables.
Implement a thin Python SDK/adaptor first, because it fits VPS and future curation scripts.
Support direct API ingestion for MVP, but keep payloads compatible with EventBridge/SQS ingestion.
Add registry polling/adapters only where a system cannot reliably push events.
Use mock data to validate the full lineage chain before optimizing payload details.
Treat source-specific implementation as replaceable; keep event semantics stable.
