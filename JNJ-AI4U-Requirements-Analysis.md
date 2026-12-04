# J&J AI4U CS Agent — requirements and access analysis

**Prepared:** October 22, 2026  
**Version:** 0.1 — draft for requirements discussion  
**Basis:** Repository review at `2026-10-22`, commit `d34241d`; no live tenant, deployment or SAP access verified.

## 1. What the example appears to request

The example asks for a high-level requirement and the technical access needed to deliver it: **what business information is needed, which system/API exposes it, which service or identity consumes it, and who approves access**. This is a working interpretation to confirm with the person requesting the document.

The first two columns of the companion [Excel workbook](JNJ-AI4U-Requirements-Analysis.xlsx) follow the example: **Requirement High Level** and **Requirement Details**. Other sheets capture service/data access, SAP mapping questions, open decisions and acceptance checks. This draft does not establish approval or delivery commitments.

## 2. Business objective and scope

Enable internal J&J teams to understand customer-service emails, retrieve the relevant SAP facts and any approved supporting documents, prepare an accurate reply, and send only after an authorized person reviews and explicitly approves it. The first team, scenarios and recipient policy still need business confirmation.

Target workflow: **Email intake → sender/intent/identifier extraction → SAP facts and optional documents → evidence-based draft → human review → approved send → audit.**

- **Current implementation:** single-tenant Microsoft sign-in, private per-user queues, on-demand Outlook Inbox search/import, .msg/.eml/manual import, intent extraction, acknowledgement drafts, explicit approval/send action and audit events. Code presence does not demonstrate a working J&J tenant connection.
- **SAP expansion:** relevant SAP fact retrieval, inbound attachment understanding and evidence-based answers. Exact scenario/API scope remains open.
- **Conditional capabilities:** document retrieval, ATP/reliability assessment and another team's email service. Each needs a scope decision and an agreed contract.
- **Outside this draft's proposed access:** SAP order creation/change, reservations, autonomous email sending and direct SAP database/table access. Shared mailboxes and background ingestion need a separate agreed scope.

Stages in the workbook organize discussion; they are not committed project phases or dates. Owner/approver names below are proposed **roles to confirm**, not assigned people or recorded approvals.

## 3. High-level requirements

| ID | Requirement High Level | Requirement Details | Current status | Owner / approver role to confirm |
| --- | --- | --- | --- | --- |
| REQ-01 | Business scope and pilot users | Help internal J&J customer-service teams interpret emails, retrieve relevant SAP facts, and prepare replies for manual approval. Confirm the first team, request types and permitted recipients. | Target recorded; pilot scope open | Business sponsor / CS process owner |
| REQ-02 | J&J sign-in and user access | Use single-tenant Microsoft Entra sign-in and an assigned pilot group. Disable guest access for company-data use; keep each user's saved queue private. | Code present; J&J registration and validation pending | Entra administrator / app owner |
| REQ-03 | Email intake and Outlook search | Search the signed-in user's Inbox on demand and import selected messages. Keep .msg/.eml and manual entry as alternatives. Confirm whether another J&J team will instead supply incoming emails. | Outlook/manual adapters present; external contract absent | M365 owner / email integration owner |
| REQ-04 | Sender, intent and identifier extraction | Recover the original requester, identify request type and extract order/delivery references. Require review for unresolved senders or ambiguous content. Validate references against SAP when integration is added. | Email extraction present; SAP validation absent | CS process owner / app team |
| REQ-05 | Read supported inbound attachments | Interpret supported document content together with the email. Agree file types, size limits, OCR needs and unreadable/protected-file handling. | Target recorded; attachment content analysis absent | CS process owner / attachment service owner |
| REQ-06 | SAP facts through approved APIs | Retrieve relevant order, delivery, shipment or billing facts through approved S/4HANA/EWM APIs. Confirm exact services, entities, fields, identifiers and business access restrictions. | No live SAP data retrieval implemented | SAP functional/data owner / integration team |
| REQ-07 | Supporting document retrieval | If included, retrieve approved packing lists, invoices, proof of delivery or other agreed documents. Confirm repository, lookup keys, disclosure rules and whether to return files or links. | Document feature and source unconfirmed | Document repository owner / business data owner |
| REQ-08 | Availability / ATP assessment | If selected, invoke the approved availability/ATP read or simulation capability. Agree required inputs, date meanings, multi-line behavior and any deterministic reliability rules. | Historical CheckATP reference only; no implementation | SAP ATP functional owner / integration team |
| REQ-09 | Requester entitlement and disclosure | Use an approved customer/group mapping and business rules to decide which facts or documents a requester may receive. Do not use the AI requester-type guess to grant access. | Proposed control; rules and owner unresolved | CS business rule owner / SAP data owner |
| REQ-10 | Draft grounded in evidence | Draft in the appropriate language using retrieved facts and approved documents. Show missing evidence to the reviewer; never invent status, dates, quantities or document contents. | Acknowledgement drafts present; evidence-based answers absent | CS process owner / app team |
| REQ-11 | Manual review and controlled sending | An authorized reviewer edits, rejects or explicitly approves a reply. Bind approval to the final payload; changes require renewed approval. Prevent duplicate sends and reconcile uncertain provider outcomes. | Explicit approval present; version binding and send deduplication absent | CS process owner / app team / outbound service owner |
| REQ-12 | Audit, data handling and operations | Record reviewer, changes, source evidence and actual send outcome. Agree retention/deletion, protected token storage, durable database hosting, operating limits and support ownership. | Request/event/session storage present; target controls need agreement | App owner / platform owner / data owner |

## 4. Service and data access matrix

The **consumer** is the application service that needs access; the **provider** is the system exposing the data. SAP physical tables are not the same as OData entity sets. Proposed SAP access is through approved APIs; the SAP team must supply exact deployed service/entity names and any underlying table/CDS mapping required by its intake process. No SAP table or service name is confirmed by the available repository.

| ID | Provider / data | Consumer / service | API or table | Access requested / current queries | Approver role to confirm |
| --- | --- | --- | --- | --- | --- |
| ACC-01 | Microsoft Entra ID: Employee identity and sign-in | AI4U backend authentication | Authorization-code flow with PKCE; exact tenant and callback to be registered | openid, profile, offline_access; confidential backend credential | Entra administrator |
| ACC-02 | Microsoft Graph: Signed-in profile / mailbox address | AI4U backend Graph adapter | GET /me | Delegated User.Read | M365 / Entra administrator |
| ACC-03 | Microsoft Graph / Exchange Online: Signed-in user's Inbox messages and message bodies | AI4U backend Graph adapter | GET /me/mailFolders/inbox/messages; GET /me/messages/{id} | Delegated Mail.Read; requested UI behavior is own Inbox on demand | M365 / mailbox owner |
| ACC-04 | Microsoft Graph / Exchange Online: Approved outbound message from signed-in mailbox | AI4U backend after explicit review action | POST /me/sendMail | Delegated Mail.Send | M365 / outbound mail owner |
| ACC-05 | SAP AI Core: Email content supplied for classification and drafting | AI4U backend orchestration SDK | Configured AI Core orchestration service; model from deployment configuration | Backend service binding or approved service credential | AI Core platform owner / data owner |
| ACC-06 | SAP S/4HANA — system/client TBD: Sales order header/items and relevant status; entities/tables TBD | Proposed SAP integration adapter or middleware | Approved OData/API name, version, entity sets and metadata TBD | Read access to agreed fields and organizational scope; identity/role TBD | SAP SD functional/data owner / SAP security / integration owner |
| ACC-07 | S/4HANA and/or EWM — ownership TBD: Delivery/shipment/tracking facts; entities/tables TBD | Proposed SAP integration adapter or middleware | Approved delivery/shipment OData/API service TBD | Read access within approved customer/organizational scope; identity/role TBD | Logistics functional/data owner / SAP security |
| ACC-08 | SAP billing source — system/client TBD: Invoice reference and billing facts; entities/tables TBD | Proposed SAP integration adapter or middleware | Approved billing OData/API service TBD | Read access; invoice disclosure rules and role TBD | Billing functional/data owner / SAP security |
| ACC-09 | Enterprise document repository — TBD: Packing list, invoice, POD or agreed document file/link | Proposed document retrieval adapter | Repository API, document type, object ID and version mapping TBD | Read/download or permitted link access; entitlement role TBD | Document repository owner / business data owner |
| ACC-10 | SAP ATP source — system/client TBD: Availability / ATP result; business object and inputs TBD | Proposed availability adapter | CheckATP mentioned in prior requirements; deployed service/path unverified | Read/simulation only; technical method and role TBD; no updates/reservations | SAP ATP owner / SAP security / integration owner |
| ACC-11 | Other J&J team's email service — optional: Message/attachment references, approved payload and send acknowledgements | Other team intake/outbound service and AI4U backend | Inbound/outbound contract and auth method TBD | Separate receive/send permissions; send only approved payload | Email service owner / app owner |
| ACC-12 | Application PostgreSQL: requests: imported email/body, attachment metadata, analysis, draft and owner | AI4U backend request repository | backend/db.js; requests table | Current queries: SELECT, INSERT, UPDATE; access filtered by owner_account_id | App owner / database platform owner |
| ACC-13 | Application PostgreSQL: audit_events: request, actor, action, timestamp and details | AI4U backend audit repository | backend/db.js; audit_events table | Current queries: SELECT, INSERT; audit reads check related request ownership | App owner / database platform owner |
| ACC-14 | Application PostgreSQL: msal_cache: serialized account token cache, including refresh tokens | Backend MSAL token cache | backend/db.js; msal_cache table | Current queries: SELECT, INSERT, UPDATE; backend only | Identity/app owner / database platform owner |
| ACC-15 | Application PostgreSQL: web_sessions: session ID, account ID, username and creation time | Backend session management | backend/db.js; web_sessions table | Current queries: SELECT, INSERT, UPDATE, DELETE; backend only | Identity/app owner / database platform owner |

**Access boundaries:** the Graph rows describe requested delegated scopes and current `/me` usage. The limited Inbox UI does not itself narrow the granted permission scope. No application permissions or Mail.ReadWrite are requested in the current IT request. AI Core credentials do not provide S/4HANA data access. PostgreSQL table names above are verified application tables, not SAP tables.

The backend currently initializes its PostgreSQL schema at startup with DDL. Separate schema administration from the intended runtime data privileges when agreeing the rollout database role. The operations listed in the matrix describe existing queries; they do not assert that a least-privilege role is already configured.

## 5. SAP data mapping to complete with the integration team

These are candidate business objects and fields for discussion, **not a verified SAP schema or a request for every listed field**. The business owner selects the minimum data required for the first scenarios.

| Mapping | Business object | Lookup inputs to confirm | Candidate returned data | Service / entity and table mapping |
| --- | --- | --- | --- | --- |
| SAP-01 | Sales order / order status | Order/reference number; any required organizational/customer context TBD | Candidate fields: order ID, item ID, relevant status, material, quantity/UoM and requested/confirmed dates. Business owner selects the minimum needed. | TBD — exact deployed service/version, entity sets, fields and metadata required; TBD — SAP owner to map API entity/CDS to physical tables if needed |
| SAP-02 | Delivery / shipment / tracking | Order-to-delivery link; delivery/shipment number; required context TBD | Candidate fields: delivery/shipment ID, status, dates, carrier and tracking reference where available. | TBD — confirm S/4HANA versus EWM versus another logistics source; TBD — confirm authoritative business object and entity/table mapping |
| SAP-03 | Billing / invoice facts | Order/delivery-to-invoice relationship or invoice reference; context TBD | Candidate fields: billing/invoice ID, date and status; other values only if required and permitted. | TBD — approved billing service and entity names; invoice file access is separate; TBD — SAP billing owner to confirm entity/table mapping |
| SAP-04 | Supporting document | Business object/reference + document type; repository lookup keys TBD | Candidate fields: document ID, version, title/type, related business object and authorized file or link. | TBD — repository, retrieval endpoint and version semantics; TBD — repository object mapping; may not be an SAP table |
| SAP-05 | Availability / ATP (conditional) | Candidate inputs to validate: material, quantity/UoM, relevant date, plant and organizational/customer context. | Candidate outputs to validate: confirmed quantities/dates, availability messages and source reference. | TBD — deployed CheckATP or other approved service; exact version/path and input schema required; TBD — ATP owner to identify business objects; no table assumed |
| SAP-06 | Requester/customer/group entitlement | Verified requester identity, customer/group/region mapping; source TBD | Candidate fields: mapped customer/group, applicable scope, allowed fact/document types and rule version. | TBD — approved master-data API or maintained rules/configuration source; TBD — customer master or application rules store; neither selected |

For every selected SAP integration, obtain: **system/client/environment; endpoint and service/version; metadata/OpenAPI; entity and field list; business keys and relationships; optional table/CDS mapping; authentication and runtime principal; read/simulation permissions and organizational restrictions; network route; sanitized success/error examples; named owner and access-approval reference.** Credentials belong in the approved secret channel.

## 6. Open decisions and information needed

| ID | Question | Answer / evidence needed | Owner role to confirm | Needed before |
| --- | --- | --- | --- | --- |
| DEC-01 | Which team, scenarios, users and recipients form the first pilot? Does the original-sender/mailing-group rule apply? | Named pilot group, first request types, examples, allowed external recipients and addressing rule. | Business sponsor / CS process owner | Before pilot acceptance |
| DEC-02 | Who will complete the J&J Entra app registration and approve delegated Graph access? | Tenant/client IDs, exact approved callback, consent, pilot assignment, credential expiry and rotation owner via approved channels. | Entra / M365 administrator | Before live Outlook validation |
| DEC-03 | Will AI4U use direct Graph or another J&J team's email service for intake and sending? | Named owner and contract covering mailbox identity, message/attachment access, threading, approved payload, duplicate/retry behavior and send outcomes. | Email integration owner / app owner | Before replacing/extending email adapters |
| DEC-04 | Which inbound attachment types and limits are required, including scans and protected files? | Supported-format matrix, size/page limits, OCR decision, sanitized examples and review behavior for failures. | CS process owner / attachment service owner | Before attachment implementation |
| DEC-05 | Which SAP system/client, service and data objects support each selected scenario? | Completed SAP mapping: endpoint, service/version, entities, exact fields, lookup keys, metadata/OpenAPI and sanitized success/error examples. Include underlying table/CDS mapping if requested. | SAP functional/data owner / integration owner | Before SAP connector implementation |
| DEC-06 | Which service identity and SAP roles authorize the application, and which data scope is allowed? | Read-only business operations, authentication method, runtime principal, roles, customer/sales-organization/plant restrictions, network route and approval reference. | SAP security / data owner / integration owner | Before SAP access testing |
| DEC-07 | Is supporting-document retrieval in scope and where do the documents live? | Confirm repository (BTP Document Management Service, DMS-100 S/4HANA or other), document types, lookup/version rules, file-versus-link behavior and disclosure permissions. | Document repository owner / CS process owner | Before document connector implementation |
| DEC-08 | Is ATP included in the next milestone, and are reliability rules also required? | Selected capability, deployed endpoint, /001 versus /0001 resolution, required inputs, date semantics, multi-line examples and approved rule owner. | SAP ATP functional owner / integration owner | Before ATP implementation |
| DEC-09 | Who may review/approve, and which requester/team/region rules govern disclosure? | Reviewer authorization model, entitlement source, allowed/denied examples, rule owner and final-payload approval/reapproval rules. | CS process owner / business data owner | Before sensitive SAP/document disclosure |
| DEC-10 | What data handling is approved for email content, model processing, tokens and audit records? | Approved model/provider/region and data use; retention/deletion periods; database/token protection; audit access and owners. | Data owner / AI Core owner / app owner | Before company-data rollout |
| DEC-11 | What runtime, database and support arrangement will host the pilot and later rollout? | Confirmed environment/route, durable database/persistence, backup/restore owner, runtime DB role, credential rotation, monitoring, support and scaling decision. | BTP platform owner / database owner / app owner | Before deployment acceptance |
| DEC-12 | How will the business accept the pilot and measure success? | Agreed email volume, response-time/accuracy targets, supported languages, expected concurrency, exception handling and UAT owner. Values remain TBD. | Business sponsor / CS process owner | Before UAT sign-off |

## 7. Acceptance checks

These are proposed acceptance criteria, not completed test results. Use synthetic examples first. Sending a test message requires the reviewer's explicit approval in the agreed test workflow.

| Check | Requirements | Scenario | Expected result | Current readiness |
| --- | --- | --- | --- | --- |
| UAT-01 | REQ-02 | Sign in with assigned and unassigned/wrong-tenant users; open company mode without sign-in. | Only assigned correct-tenant users access company data; guest entry disabled for company rollout. | Pending J&J setup / execution |
| UAT-02 | REQ-02; REQ-12 | Use two users in separate browsers; try another user's request/audit URL, edit and approval action. | Each user sees only their own queue; unauthorized reads and mutations are denied. | Pending J&J execution |
| UAT-03 | REQ-03 | Find a known synthetic Inbox message, prepare it twice, and test supported .msg/.eml/manual imports. | Correct message is imported; duplicate import reuses the same user's request; no mail is sent. | Pending pilot execution |
| UAT-04 | REQ-04; REQ-10 | Import a forwarded email and a message with unresolved sender or ambiguous identifiers. | Proposed recipients follow the agreed rule; uncertainty requires review and drafts do not invent SAP facts. | Pending business examples / execution |
| UAT-05 | REQ-05 | Process agreed readable, scanned, unsupported and protected inbound attachments. | Supported content has traceable findings; unsupported/unreadable content gives a clear review reason. | Blocked by attachment scope / implementation |
| UAT-06 | REQ-06; REQ-10 | Look up approved synthetic order/delivery/billing examples; test missing IDs and an unavailable API. | Evidence and retrieval time support the draft; absent/failed evidence is visible and never fabricated. | Blocked by SAP contract / implementation |
| UAT-07 | REQ-07; REQ-09 | Request a permitted document, a prohibited document and a missing document. | Correct permitted version/file/link reaches review; prohibited data is withheld and missing data is explained. | Blocked by document and entitlement decisions |
| UAT-08 | REQ-08 | Run agreed ATP examples with missing inputs and multiple lines if supported. | Confirmed results and rule version are traceable; no order change or reservation occurs. | Blocked by ATP decision / implementation |
| UAT-09 | REQ-11 | Edit a draft after approval; approve while another user/process edits; repeat the send action. | Only the reviewed version can be sent; changed payload needs reapproval; repeated requests cannot send duplicates. | Blocked by versioning / send deduplication implementation |
| UAT-10 | REQ-11; REQ-12 | With separate explicit test-send approval, send a reviewed reply; simulate expired tokens and uncertain provider outcomes. | Provider acceptance and failures recorded accurately; uncertain outcome reconciled before retry. Acceptance is not confirmed recipient delivery. | Pilot send pending; outcome reconciliation not implemented |
| UAT-11 | REQ-02; REQ-12 | Approve in guest mode; then test sign-out and session expiry with a company user. | Guest approval is APPROVED with sent:false; logout/expiry removes workspace access; no false send claim. | Code present; pilot verification pending |
| UAT-12 | REQ-01; REQ-12 | Exercise agreed pilot volume and verify database persistence, restore, retention and support procedures. | Agreed operating targets and approved data-handling procedures are demonstrated and owned. | Blocked by operational targets / rollout controls |

## 8. Review sequence

1. **Business owner:** confirm pilot users, scenarios, recipients, required data/documents and acceptance targets (DEC-01, DEC-04, DEC-07, DEC-08, DEC-09, DEC-12).
2. **IT and integration owners:** complete the service/data matrix, SAP mappings and access approvals (DEC-02, DEC-03, DEC-05, DEC-06).
3. **App, platform and data owners:** agree processing/storage controls, deployment and support ownership (DEC-10, DEC-11).
4. **Pilot reviewers:** execute the applicable acceptance checks and record results before approving the rollout.

## 9. Source notes and known differences

The older upgrade requirements say offline approval marks a reply SENT and that request storage lacks ownership. Current code uses **APPROVED with sent:false** for demo/offline approval and includes **owner_account_id** checks. Team/shared-mailbox authorization, approval-version binding and duplicate-send protection still need work. Current send code labels a successful provider handoff SENT; the target acceptance criteria distinguish provider acceptance from recipient delivery.

Historical roadmap/briefing documents are not treated as evidence that the latest code is deployed or that J&J access is approved. Exact SAP endpoints, physical tables, service identities, approver names, target operating values and document repository details remain unverified.

| Source | Repository evidence | Use / limitation |
| --- | --- | --- |
| SRC-01 | [IT registration request](JNJ-IT-App-Registration-Request.md) | Current requested Entra/Graph setup and documented live-validation limits. |
| SRC-02 | [Target workflow / upgrade requirements](cs-agent/docs/upgrade-requirements.md) | Target workflow and open SAP/document/email-service decisions. Some implementation-gap statements are older than current code. |
| SRC-03 | [Microsoft authentication implementation](cs-agent/backend/msgraph/auth.js) | Requested scopes, tenant configuration, sessions and token-cache behavior. |
| SRC-04 | [Application API and approval implementation](cs-agent/backend/server.js) | Current review/send actions, guest approval and audit calls. |
| SRC-05 | [Application database schema and queries](cs-agent/backend/db.js) | Exact four PostgreSQL tables and ownership-filtered queries. |
| SRC-06 | [Microsoft Graph adapter](cs-agent/backend/msgraph/graph.js) | Exact Graph endpoints, bounded Inbox search and current send payload. |
| SRC-07 | [Email intake adapters](cs-agent/backend/email/ingest.js) | Current upload/manual/Graph normalization and deduplication. |
| SRC-08 | [Email analysis and drafting](cs-agent/backend/agent.js) | Current intents, addressing and acknowledgement-only drafting; no live SAP calls. |
| SRC-09 | [Application README](cs-agent/README.md) | Workflow, known requester-type limitation and recorded prior AI Core test; not a current deployment attestation. |
| SRC-10 | [AI Core adapter](cs-agent/backend/ai-core.js) and [configuration](cs-agent/backend/config.js) | Orchestration binding and configurable model; no confirmed current processing region. |
