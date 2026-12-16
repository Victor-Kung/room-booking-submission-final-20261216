# Room: fictional campus booking

Students need to find a space that fits their plans without checking every room individually. Room lets them compare availability and capacity for a chosen hour, reserve shared library seats or an exclusive group room, and manage their own reservations. Its rooms and accounts are fictional project data; it makes no real school bookings.

**Status, 30 November 2026:** the **379-test application release passed on both Python runtimes**. The Azure demo passed 76 live API checks, real timer/queue processing, and managed-data audits; a [65-second deployed recording](docs/evidence/azure/deployed-journey-20261130113011314-495913.webm) is saved. [Final teardown is verified](docs/evidence/AZURE_FINAL_CLEANUP.json): all 26 tracked entries are removed, with the original empty group preserved. The load test missed its 1-second target (p95 2.88 seconds); actual spend is unavailable after Cost Management throttling. [Evidence index](docs/evidence/AZURE_DEMO_VERIFICATION.md).

**Final submission release, 16 December 2026.** This package preserves the exact application source exercised in the corrected Spain Central deployment (source identity `1ca2bd73056dbd5d3879d921fa8db7f9c7560bad9461c340494ae395485d0be0`) and consolidates the strengthened 13 December report, the six-member team roster, and the updated AI usage record. The team reports that the classroom presentation took place at **IE University Tower / Madrid**, and a later live-demo deployment was also torn down with all 26 entries removed. The opt-in group-room waitlist is documented as local follow-up pending a new hosted lifecycle. The Madrid handout deadline is **16 December at 23:59 CET**, subject to instructor updates. [Release identity](docs/evidence/SUBMISSION_EXTRACTED_CHECK.json) · [Course requirements](https://github.com/fjsuarez/cloud-computing-labs/blob/main/project/README.md#deliverable-2--repository-and-report-60).

## 1. Problem and users

Students can search by date, hour and party size, filter library/group rooms, and independently sort by availability or numerical capacity. Libraries share seats up to capacity; a group booking occupies its entire room regardless of party size. Registration creates a demo identity, separate from school identity. The [search contract](docs/SEARCH_API.md) defines stable room-ID ties, privacy, errors and stale-result handling.

Provisional policies: hourly starts 08:00 through 20:00 (last slot ends 21:00), `Europe/Madrid`, today through 30 days ahead, cancellation before slot start, and no per-user overlap restriction. Users reserve the submitted number of library seats or group attendees. These are project policies, not school rules.

## 2. Architecture and rationale

```mermaid
flowchart LR
  Student[Student browser] -->|HTTPS + session/CSRF| Web[Azure Container Apps: FastAPI + static UI]
  Registry[Own ACR: project Dockerfile] -->|managed identity pull| Web
  Web -->|atomic allocation + booking + outbox| Data[(Managed Storage Table)]
  Timer[Functions: timer dispatcher] -->|read/claim durable outbox| Data
  Timer -->|minimal event envelope| Queue[Storage Queue]
  Queue -->|queue trigger| Worker[Functions: confirmation processor]
  Worker -->|atomic simulated receipt + status| Data
  Queue -->|retry exhaustion| Poison[Poison queue handler]
  Poison -->|failed status| Data
  Poison -->|malformed poison after retries| Quarantine[Terminal quarantine Queue: manual inspection]
  Web --> Monitor[Azure Monitor / Log Analytics]
  Worker --> Monitor
```

This is the implemented and observed Azure mapping. The corrected run verified the web/own-ACR/managed-data path and actual timer/queue processing; see the linked evidence index. Local development substitutes file-backed SQLite for Table Storage. Azure mode never silently falls back. Both modes use conditional transactions; process-local locks do not arbitrate reservations. The outbox shares the date partition with bookings, so a committed booking always retains event intent.

| Component | Azure service and purpose | Behavior | Rationale against alternative |
| --- | --- | --- | --- |
| Web/API/UI | Container Apps Consumption; own Python 3.12 Dockerfile, 0.5 vCPU/1 GiB, min 0/max 2 | Request driven; scales to zero | Less VM patching; retains a real container unlike static-only hosting |
| Registry | ACR Basic; own run-specific tag and identity pull | Persistent registry | Required own registry; avoids public-image credentials |
| Booking state | StorageV2 Standard_LRS Table; accounts, sessions, date-scoped allocation/bookings/outbox/receipts | Managed persistent data | Same-partition ETag transactions fit small inventory; simpler than SQL, at cost of partition scans |
| Events | Storage Queue with nonexpiring message TTL | Event buffer | Decouples booking from worker outages; Service Bus features exceed current needs |
| Dispatcher/processor/poison | Functions Flex/Python 3.12; timer, Queue and poison Queue triggers | Event driven | No always-running poller container; timer and queue invocations observed |
| Host/deployment storage | Separate StorageV2 Standard_LRS account, private blobs | Managed coordination/artifacts | Isolates host permissions from booking data |
| Logs/control | Application Insights/Log Analytics; tracked default Smart Detection action group disabled without receivers | Telemetry and configuration | Actual timer/queue diagnosis; suppress unused notifications and retain complete cleanup ownership |
| Identity/budget | Separate managed identities and resource-group budget | Configuration/control | Scoped secretless data access; alerts assist monitoring but never cap spending |

The [worker guide](src/functions/README.md) documents lease recovery, duplicate delivery, suppression, poison handling, and explicit recovery. Its output is a durable **simulated confirmation receipt**, never an email-delivery claim. Web booking does not wait for it.

Consider two students competing for the last group room. The first successful version-checked write (ETag-protected Table entity-group transaction) reserves all four places and creates an outbox event alongside the booking inside the same date partition. The second request sees the newer slot version or receives a capacity conflict (HTTP 409). Both students can still use the same library room by reserving seats within its capacity. Persisting event intent with the booking avoids the gap where a separate request to publish could fail after the database confirms a booking. Storage Queue absorbs asynchronous work and the Function returns a saved receipt for an event it already processed. The timer, Queue and receipt operate outside the student request. [Course queue lab](https://github.com/fjsuarez/cloud-computing-labs/blob/main/session-07/README.md#part-3--a-queue-between-the-request-and-the-work) · [Managed-data lab](https://github.com/fjsuarez/cloud-computing-labs/blob/main/session-12/README.md).

## 3. Azure ↔ AWS

| Azure component | AWS equivalent |
| --- | --- |
| Container Apps | ECS on Fargate with ALB and autoscaling |
| ACR | ECR |
| Storage Table | DynamoDB with conditional/transact writes; adapter redesign required |
| Storage Queue | SQS Standard |
| Functions timer / Queue trigger | Lambda + EventBridge schedule / SQS event source |
| Host/deployment Blob storage | S3; Lambda coordination differs |
| Managed identity / scoped RBAC | IAM roles and resource policies |
| Application Insights / Log Analytics / disabled action group | CloudWatch logs, metrics, tracing and alarm/SNS action configuration |
| Resource-group budget | AWS Budgets with cost allocation tags |

These are architectural counterparts, not drop-in API compatibility.

## 4. Run, deploy and tear down

For a portable teammate handoff, [the submission-bundle guide](docs/SUBMISSION_BUNDLE.md) explains the local source/evidence ZIP, private-file exclusions, exported-document normalization and hash manifest. It does not replace the required human fresh-clone deployment or create a Git submission.

An operator-run clean extraction passed [403 tests on Python 3.12](docs/evidence/SUBMISSION_EXTRACTED_PYTHON312_TESTS.txt), including 24 added packaging boundary checks, with the original application identity unchanged. The run reused installed locked dependencies; it is not another person's fresh-clone deployment. [Validation scope](docs/evidence/SUBMISSION_EXTRACTED_CHECK.json).

From this project directory (the submission repository root), install Python 3.12 and `uv`. Fresh-checkout commands:

```bash
uv venv --python 3.12 .venv312
uv pip sync --python .venv312/bin/python requirements-dev.lock
uv pip install --python .venv312/bin/python --no-deps -e .
mkdir -p .cache
.venv312/bin/python -m pytest --basetemp=.cache/pytest
.venv312/bin/python -m uvicorn booking_app.main:create_app --factory --host 127.0.0.1 --port 8000 --no-proxy-headers
```

Open [the app](http://127.0.0.1:8000/) or [API documentation](http://127.0.0.1:8000/docs). Existing validated environment during development is `.venv312/`; tests were also verified on Python 3.14. `uv pip sync` removes unlisted distributions, so always run the editable install afterwards. No `.env` is loaded automatically. Default development storage is `.data/bookings.sqlite3` relative to the working directory. Stop Uvicorn with Ctrl+C. Delete only disposable local test data deliberately; it is not Azure cleanup.

For browser acceptance, install Node.js 20 or newer and Chrome (tested with Node.js 22.14.0); then:

```bash
npm ci
PLAYWRIGHT_BROWSERS_PATH=.cache/playwright npx playwright install ffmpeg
PLAYWRIGHT_BROWSERS_PATH=.cache/playwright npm run test:browser
```

The browser tests start isolated real servers on localhost 8765/8766, use fictional accounts and temporary databases, and capture screenshots/video. Chrome is selected by channel; install it separately if absent. [Browser evidence](docs/evidence/P1_BROWSER_ACCEPTANCE.md) includes desktop/375px screenshots and a local booking recording. It is not the deployed presentation backup.

Container commands:

```bash
docker build -f src/web/Dockerfile -t campus-booking:dev .
docker volume create campus-booking-dev-data
docker run --rm --name campus-booking-dev -p 127.0.0.1:8000:8000 -e APP_ENV=development --mount source=campus-booking-dev-data,target=/app/.data campus-booking:dev
```

Stop any host server using port 8000 first. Ctrl+C removes this named container because of `--rm`, but preserves the volume. Reuse it to retain accounts/bookings. `docker volume rm campus-booking-dev-data` deliberately removes that local data after the container is stopped. [Actual container acceptance](docs/evidence/CONTAINER_CHECK.json) verified nonroot UID 10001, Python 3.12.16, health/readiness, static assets, both booking modes, and sessions/bookings after container removal/recreation with a mounted volume. The native host build is arm64. A separate Linux/amd64 build also passed the same health/volume acceptance; see [Linux preparation evidence](docs/evidence/P2_LINUX_PREPARATION.md). The first Azure run also had a ready revision using its own-ACR image; the corrected [digest/revision evidence](docs/evidence/AZURE_INFRASTRUCTURE_VERIFICATION.json) is retained.

Configuration: `APP_ENV`, `STORAGE_BACKEND`, `SQLITE_PATH`, `AZURE_TABLE_ENDPOINT`, `AZURE_TABLE_NAME`, optional secret `AZURE_STORAGE_CONNECTION_STRING`, `PUBLIC_ORIGIN`, `SESSION_HOURS`, `BOOKING_HORIZON_DAYS`, `MAX_REQUEST_BYTES`, `PASSWORD_WORKERS`. Production requires Azure storage, secure cookies and a canonical HTTPS origin; insecure/malformed endpoints fail before serving. Session/CSRF credentials stay out of URL/localStorage. Booking writes also require a date-scoped `Idempotency-Key`.

Deployment automation requires a POSIX system (Linux/macOS; native Windows is not supported), Azure CLI and a local Unix-socket Linux Docker engine for the default local builder.

For Azure, follow [infra/README.md](infra/README.md). The previous demo was authorized in Spain Central using an existing project group, with USD 10 total through teardown and a stricter EUR 8 budget with an 80% alert. Any new lifecycle needs a separately approved target and spending window. Private account and recipient inputs stay in local deployment settings. Offline commands:

```bash
python3 infra/deploy.py plan
python3 infra/deploy.py package
```

The target requires an explicit `image_build` choice: `local` (default Students preparation) builds Linux/amd64 and pushes to the owned ACR with isolated temporary authentication; `acr` opts into remote Tasks only when supported by the offer. Microsoft currently warns free-credit ACR Tasks can be paused; no silent fallback occurs. [Publication evidence](docs/evidence/P2_IMAGE_PUBLICATION_PREP.md).

Only after target/credit/permissions approval, `deploy --config infra/target.local.json --apply` provisions. `verify --config ...` contacts the deployed target. `destroy --config ... --apply` removes manifest-owned resources, verifies absence and retains state. Existing-group mode preserves the original group; new-group mode deletes only an owned empty group. Full exact commands, interrupted-run recovery, least privilege, CLI prerequisites and fresh-clone/cloud acceptance are in the infrastructure guide. **Prepared automation is not cloud evidence.**

## 5. Cost

See [the dated cost, reliability and scale analysis](docs/COST_RELIABILITY_SCALE.md) for the priced planning scenario, component assumptions, formulas, official sources and measurement limits. The [Spain Central demo estimate](docs/evidence/P2_SPAINCENTRAL_COST_PREFLIGHT.md) is about **USD 2.21** under its short-lifecycle assumptions, or **USD 5.39** in its two-replica sensitivity; neither is a ceiling. The USD 14.10/month Spain Central architecture comparison (and USD 14.12/month historical West Europe comparison) does not authorize ongoing hosting. Budget currency was observed as EUR and the user reported sufficient student credit. **Actual spend remains unavailable**: the [final tightly filtered query also returned 429](docs/evidence/AZURE_FINAL_COST_QUERY.json); earlier empty rows also did not prove zero spend. Compare delayed billing data with the same actual uptime window. Budgets are delayed alerts, not hard caps.

## 6. Reliability

The synchronous path is Container Apps plus managed Table storage; notification dispatch/Queue/Functions are outside booking confirmation latency. Conditional writes protect shared seats/exclusive rooms, idempotent replay and single cancellation release across processes. A storage outage returns 503 rather than fictional availability/success. Readiness checks storage; liveness checks the process.

Both deployed accounts used Standard_LRS: lower-cost in-region replicas, no asserted zone/region disaster protection. A regional disaster-recovery policy and backup/restore drill remain unimplemented. The [analysis](docs/COST_RELIABILITY_SCALE.md) retains 99.85005% as a conditional educational calculation. The reviewed current terms exclude credit-funded purchases; this Students demo claims no contractual application SLA or service-credit entitlement. No backup/geo-recovery has been tested.

Background intent survives worker outage. Publish and Table marking cannot be atomic, so duplicate messages are expected; receipts and booking updates use one ETag transaction. Creation confirmation is suppressed after cancellation or slot start. Transient consumer storage errors retry; five queue attempts send to poison. Malformed poison has a precreated terminal quarantine queue with no recursive consumer. FAILED events require inspected, explicit recovery. Simulated processing, queue acceptance and failure have different statuses; no exactly-once SMTP claim is made.

The corrected Azure run observed a simulated confirmation after **52.421 s**. That is background receipt delay for this release. The booking-path latency metric stops at the HTTP response. The verified Queue invocation and matching managed receipt show where retries can resume. [Event correlation and persistence](docs/evidence/AZURE_EVENT_PATH_CORRELATION.json).

## 7. Security

The server derives ownership from persisted opaque sessions; users cannot submit an owner ID or read/cancel another user's records. Passwords use salted scrypt; the raw session token is not stored. Cookies are HttpOnly/SameSiteStrict; production uses Secure `__Host-` cookies. Mutations require the session's CSRF token and reject foreign Origins. Search exposes aggregates only. The UI renders untrusted names/purposes as text.

Bodies are capped before JSON parsing, validation does not echo submitted secrets, and password hashing has a configurable per-process concurrency budget. The durable account limiter remains 20 requests/minute per observed client. ACA uses one Uvicorn process, an HTTP scale threshold of 20 concurrent requests, canonical Host probes, HTTPS-only ingress and no forwarded-header trust. The proxy may make that account limiter conservative across clients; a client-specific edge control is future work. Security headers include CSP/nosniff/no-store and production HSTS. Swagger alone permits its CDN asset and exact initialization-script hash; app scripts/styles stay local.

Managed identities replace runtime Storage/registry keys. Web: own-registry AcrPull plus single-Table contributor. Worker: single-Table contributor, each application/poison/quarantine Queue contributor, and BlobOwner on the separate host account. [Full scope table](infra/README.md) documents the union of worker permissions and bootstrap settings. Deploying humans need scoped resource/RBAC/budget privileges; Contributor alone cannot assign roles. No school credentials are used. Ignore rules exclude keys, environment files, local settings, state, local target and caches. All exported submission files were scanned for secrets, real emails, and local paths before packaging; initialize a clean Git submission repository from this package rather than committing private local workspace state.

## 8. Scale

A local 20-client mixed workload was defined before measurement: warm p95 ≤ 1 s, no unexpected 5xx, and persisted capacity/exclusivity invariants. It issued 494 measured operations in 1.168 s, p95 **130.61 ms**, with 94 successful bookings and 106 expected 409 conflicts; post-run active allocations were zero and matched persisted availability. This uses one fictional authenticated account and local SQLite/HTTP, excludes authentication/cold starts, and is **not an Azure capacity result**. See [raw measurements](docs/evidence/LOCAL_LOAD.json) and the repeatable `scripts/load_check.py` (remote execution requires an explicit fictional-target flag).

The shared date partition, hot-slot ETag contention, outbox scan, and replica CPU/concurrency are candidate bottlenecks. The [analysis](docs/COST_RELIABILITY_SCALE.md) sources numerical Storage targets and the prepared web/worker limits, distinguishes service targets from measured capacity, and proposes slot-based partitioning/sharded discovery or a different datastore if growth justifies it. Splitting partitions requires redesigning atomic allocation/idempotency/outbox transactions; adding replicas alone cannot remove a hot partition. The [actual bounded Azure workload](docs/evidence/azure/CLOUD_LOAD.json) recorded 138 operations, 18 creates and 42 expected conflicts without unexpected 5xx; its p95 2.88 seconds failed the predeclared target. Direct Table checks verified all 18 load bookings cancelled and selected slots at zero allocation. Cold-start and long-run capacity remain unmeasured.

The saved Azure workload used **20 logical clients × 3 attempts**, with search/create/cancel p95 of **975.967 / 2,922.149 / 4,529.898 ms**. The mixed **2,880.838 ms** p95 missed the **1,000 ms** target. Inspect request/conditional-write timings before attributing the tail to Table, compute or network. The timer has a separate configured ceiling of 100 successful claims per minute, about 1.67 events per second before scans and retries. A date-plus-room partition could spread hot-room writes. Date-based student lists and availability would then need bounded fan-out or an index. [Performance and capacity analysis](docs/COST_RELIABILITY_SCALE.md).

## 9. Limitations and next month

The corrected run passed 76 live API checks and actual timer/queue confirmation, with selected managed rows and exact event/invocation joins. All 26 corrected-run entries are removed; the original empty group is preserved. The cloud load preserved capacity but missed its 1-second latency target (p95 2.88 seconds). Actual spend remains unavailable after Cost Management 429 responses. The [deployed recording](docs/evidence/azure/deployed-journey-20261130113011314-495913.webm) is a 65-second backup, not an eight-minute human rehearsal. Teammate fresh-clone deployment, live poison recovery, controlled disaster restore, cold-start/soak and cross-replica placement remain unverified.

Accounts have no email verification/reset, school SSO or roles. Rooms are fictional, not school inventory. Notifications are explicitly simulated in-app receipts. No backups, multi-region recovery, production abuse service or retention/archival job is implemented. The outbox scan includes terminal history and rate-limit/session records need retention work. A month more would prioritize deployment evidence, recovery/retention, account lifecycle and sustained multi-replica performance before any separately authorized optional school connector.

**Follow-up after the presentation.** A student who finds an occupied group room can opt in to automatic booking. The local revision showed A reserve, B opt in, A cancel, and B receive exactly one owned booking. Replaying a cancellation after commit returns its durable outcome. A stop before commit leaves the assignment for retry. The worker checks the same slot condition used by direct bookings, so those requests can safely race. This can spare waiting students from repeatedly checking availability. The student can withdraw before assignment, and the original library-sharing policy still applies. The follow-up's hosted Queue/managed-assignment gate is open. [Redacted local timing samples](docs/evidence/REVISION_WAITLIST_MEASUREMENTS.json) · [Azure gate and later demo cleanup](docs/evidence/REVISION_AZURE_GATE.md).

## 10. Team

The six team members and their areas for the final repository handoff are listed below.

| Team member | Final handoff role | Focus |
| --- | --- | --- |
| SALMA OMAR SALEH AL-SHAGHNOBI | Managed data and report reviewer | Review how the report explains Azure Table Storage, room allocation and booking persistence. |
| PATRICIO DE LEOPOLDO PEÑAS | Booking workflow reviewer | Walk through shared-seat and whole-room reservations, capacity conflicts and cancellation. |
| VICTOR FANXI KUNG | Release and cloud architecture lead | Coordinate the final README and ZIP, and review how the report connects the web app, Azure Functions and Storage Queue. |
| MOHAMED EL AMINE DOUMBIA | Submission and documentation coordinator | Coordinate the roster update, package review and final documentation handoff. |
| KATERINA MONTARROSO TSYBULKA | User experience and test evidence reviewer | Review the desktop and mobile journeys and match the report claims to the retained tests and screenshots. |
| SVEN ARITZ HEBRARD PINEDO | Azure deployment and teardown reviewer | Review the infrastructure commands, deployment evidence and resource cleanup record. |

Documented handoff actions: Victor circulated the updated README and submission ZIP for review and coordinated the final pre-submission verification. Salma reviewed the README and suggested expanding the Table Storage explanation (incorporated in Section 2 above). Mohamed coordinated the roster update and requested a review of the submission package.

The group has already given its presentation at **IE University Tower / Madrid**. The [demo runbook](docs/DEMO_RUNBOOK.md) records the planned sequence and links to the retained demo evidence.

## 11. AI acknowledgement

I acknowledge the use of [OpenAI Codex](https://openai.com/codex/) and Google Antigravity to organize transcribed course material, plan and review the project, independently implement and test the booking app and worker, prepare Azure deployment automation and presentation walkthrough notes, strengthen the post-presentation report, and perform final pre-submission verification and packaging. The prompts used include “You are the development lead for our Cloud Computing final project”, “Start with P0.1 now, then work through unblocked P0, P1, and P2 tasks in dependency order”, the room-mode/sorting instructions, “Lead the post-presentation revision of our Cloud Computing room booking project”, “Now verify the final project, before I submit it”, and the prompts retained in [AI_USE.md](AI_USE.md). The output was used in project source/tests, architecture documentation, the final report, deployment preparation, and verification records.

Agent roles, dates, and actual checks are recorded in [AI_USE.md](AI_USE.md). No AI review is represented as a human teammate review or live deployment. The team must understand and review the submission and follow the course prohibition on AI during assessed questions.

Supporting records: [course acceptance checklist](docs/COURSE_ACCEPTANCE.md), [demo runbook](docs/DEMO_RUNBOOK.md), [priority plan](tasks/todo.md), and [durable checkpoint](docs/evidence/DEVELOPMENT_CHECKPOINT.md).
