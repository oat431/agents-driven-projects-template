# AGENTS.md — project-batch (Spring Boot Batch Processor)

<!-- Example. Spring Boot 4 + Spring Batch 6 + RabbitMQ. Tier 4 (small production). -->

## Project

- **Name:** batch-processor
- **Purpose:** Background job processing. Order fulfillment, email dispatch, report generation, data cleanup.
- **Repo:** github.com/panomete/batch-processor
- **Trigger:** RabbitMQ messages + cron schedules
- **Tier:** 4 (small production)

## Stack

- **Language:** Java 25 (LTS)
- **Framework:** Spring Boot 4.0 + Spring Batch 6 (`spring-boot-starter-batch`)
- **Messaging:** RabbitMQ (job queue)
- **Database:** PostgreSQL 18 (JDBC job repository + business data)
- **Dedup store:** Valkey 9 (processed `message_id`s)
- **Scheduling:** Cron (Spring `@Scheduled`); `spring.batch.job.enabled: false`, jobs are launched by the scheduler or a message
- **Container:** Docker

## Project Map

```
src/main/java/com/panomete/batch/
├── BatchApplication.java         — Entrypoint (not a web server)
├── config/
│   ├── BatchConfig.java          — @EnableJdbcJobRepository, TaskExecutor
│   └── RabbitConfig.java         — Queue bindings
├── job/                           — Batch jobs
│   ├── OrderFulfillmentJob.java
│   ├── ReportGenerationJob.java
│   └── DataCleanupJob.java
├── step/                          — Individual steps within jobs
│   ├── ValidateOrderStep.java
│   ├── ProcessPaymentStep.java
│   └── SendNotificationStep.java
├── listener/
│   ├── JobExecutionListener.java — Log start/end, counts, duration; alert on failure
│   └── SkipListener.java         — Write skipped items to the quarantine table
└── scheduler/
    └── JobScheduler.java          — Cron triggers for periodic jobs

src/main/resources/
├── application.yml
└── db/migration/                  — Batch schema + business tables
```

## Commands

```bash
./mvnw clean package -DskipTests
./mvnw verify             # Unit + @SpringBatchTest job tests (Testcontainers; needs Docker)
./mvnw spring-boot:run    # Starts listening for messages
```

## Key Concepts

### Job Structure

```
Job
├── Step 1: Validate     (skip on validation error)
├── Step 2: Process      (retry 3x on transient failure)
└── Step 3: Notify       (always runs, even if previous steps failed)
```

### Idempotency

Every job must be idempotent. Duplicate messages happen. Use:

- `message_id` deduplication in Valkey
- Optimistic locking on entity version
- `WHERE status = 'PENDING'` in update queries

### Error Handling

| Failure Type | Strategy |
|-------------|----------|
| Transient (timeout, deadlock) | Retry 3x with exponential backoff |
| Validation (bad data) | Skip (skip limit per step) + write to quarantine table |
| Permanent (broken config) | Fail job + alert on-call |
| Poison message | Move to DLQ after 3 retries |

## Constraints

- No REST endpoints. This is a worker, not a web server.
- No long-running transactions. Chunk-based processing (100 items/chunk).
- Memory: never load entire dataset. Stream or paginate.
- Jobs must report progress (items processed, failures, duration). Spring Batch publishes `spring.batch.*` metrics through Actuator/Micrometer — don't reinvent them.
- Production uses the JDBC job repository so failed jobs restart from the last committed chunk. One-shot destructive jobs use `preventRestart()`.
- Job inputs (date range, tenant) go in `JobParameters`, not in fields or static state.
- Tests launch jobs and steps with `@SpringBatchTest` against real PostgreSQL (Testcontainers), not H2.

## Checklists

Where a checklist has a tier matrix, work to the **🟢 Small Prod** column. Launch checklists are ticked in full.

- While building: [Batch](https://github.com/oat431/swe-knowledge/blob/main/checklist/batch-checklist/batch.md) · [Spring Batch](https://github.com/oat431/swe-knowledge/blob/main/checklist/batch-checklist/spring-boot-batch.md) · [PostgreSQL](https://github.com/oat431/swe-knowledge/blob/main/checklist/database-checklist/postgresql.md)
- Before first production release: [Ops](https://github.com/oat431/swe-knowledge/blob/main/checklist/ops-checklist/ops.md) (alerts and on-call for failed jobs). Record the result in `docs/ops/O1-Release-and-Deployment.md` §5.
- Every release: [Release](https://github.com/oat431/swe-knowledge/blob/main/checklist/release-checklist/release.md)

## Docs (v2 kit)

- Start at `docs/software/SRS/SRS-00-Overview.md`: the feature list.
- Feature **F-NN** uses the same NN everywhere: `SRS-NN`, `SDD-NN`, `UX-NN`, `TP-NN` (+ `SEC-NN` if sensitive).
- Project-wide rules: `docs/software/construction/` · Ops: `docs/ops/`.
- Raise questions in the feature's `SRS-NN` §6. Never edit a file your persona does not own.
