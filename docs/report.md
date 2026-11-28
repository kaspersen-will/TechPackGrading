# Maison Grader: Assignment 2 report

Student: wnklavold.ieu2024 · Repository: https://github.com/kaspersen-will/TechPackGrading
Live URL: https://wnklavoldieu2024ui.z1.web.core.windows.net

Maison Grader keeps the measurement specs of a small fashion label's garments (specs and grading) and checks factory samples against them (sample fit review). Assignment 1 built it as one Flask app. Assignment 2 splits it into two services along the ADR-2 seam, runs it with Docker Compose, and deploys it to Azure from GitHub Actions.

## 1. Architecture before and after

### Before: the Assignment 1 monolith

One Flask process with two blueprints and one SQLite file. The seam already existed as a single function: `samples/routes.py` imported only `get_graded_spec` from `specs`, and no samples table had a foreign key into the specs tables (ADR-2, ADR-3).

```mermaid
flowchart LR
  B[Browser] -->|HTML forms| APP
  subgraph APP[Flask app, one process]
    SP[specs blueprint<br/>grading.py, store.py, Jinja pages]
    SA[samples blueprint<br/>review.py, store.py, Jinja pages]
    SA -->|get_graded_spec in-process call: the seam| SP
  end
  APP --> DB[(data/techpack.db, SQLite<br/>style, style_size, point_of_measure, grade_rule,<br/>sample_round, round_measurement)]
```

### After: two services, two databases, a static UI

```mermaid
flowchart LR
  UI[Static UI, ui/<br/>index.html, app.js, config.js] -->|HTTPS + CORS| SPECS
  UI -->|HTTPS + CORS| SAMPLES
  subgraph S1[specs service, Flask + gunicorn]
    SPECS[routes.py · grading.py · store.py]
  end
  subgraph S2[samples service, Flask + gunicorn]
    SAMPLES[routes.py · review.py · store.py]
    CL[specs_client.py<br/>timeout SPECS_TIMEOUT_S = 25 s]
    SAMPLES --> CL
  end
  CL -->|"GET /styles/{style_id}/spec/{size_label}<br/>SPECS_URL, server side: the seam"| SPECS
  SPECS --> D1[(specs database<br/>login specs_user)]
  SAMPLES --> D2[(samples database<br/>login samples_user)]
```

The seam did not move (ADR-6). Only the graded spec for one style and size crosses it. `samples` calls it server side when a round is recorded, because it must not trust spec targets sent from the browser, and stores a snapshot of it with the measurements. The UI also calls the same endpoint directly to build the new-round form. Recorded rounds never call `specs` again. Each service has its own login, which has no user in the other database. Locally both databases live in one SQL Server container, and on Azure they are two serverless databases on one logical server.

## 2. Deployment

```mermaid
flowchart LR
  DEV[Branch push / pull request] --> CI[GitHub Actions ci.yml<br/>validate · ruff · pytest ≥70% · docker build]
  MAIN[Merge to main] --> CD[cd.yml: calls ci.yml, then deploy job]
  CD -->|push image:SHA| GHCR[(GHCR<br/>ghcr.io/kaspersen-will/maison-grader-specs<br/>…/maison-grader-samples)]
  CD -->|OIDC as managed identity<br/>wnklavold-ieu2024-github| AZ
  subgraph AZ[Azure: resource group rg-wnklavold-ieu2024]
    subgraph ENV[Container Apps environment wnklavold-ieu2024-env, Consumption, Norway East]
      CA1[wnklavold-ieu2024-specs<br/>0–1 replicas]
      CA2[wnklavold-ieu2024-samples<br/>0–1 replicas]
    end
    subgraph SQL[SQL server wnklavold-ieu2024-sql-be, Belgium Central]
      DB1[(wnklavold-ieu2024-specs-db<br/>serverless 0.5–1 vCore, 2 GB)]
      DB2[(wnklavold-ieu2024-samples-db<br/>serverless 0.5–1 vCore, 2 GB)]
    end
    WEB[Storage static website wnklavoldieu2024ui<br/>the public URL]
    LA[Log Analytics workspace]
  end
  GHCR -->|pulled by SHA tag| CA1 & CA2
  CD -->|config.js + ui/ upload| WEB
  CA1 --> DB1
  CA2 --> DB2
  CA2 -->|SPECS_URL| CA1
  CA1 & CA2 -. stdout logs .-> LA
  CD -->|GET /health until 200 with this SHA, ≤6 min each| CA1 & CA2
```

Every resource is billed per use: the Container Apps per second while a replica runs, the databases per vCore-second while resumed (auto-pause after 60 minutes, the shortest Azure allows for this tier) plus storage, and the storage website and logs per GB (ADR-8). The deployment uses my own Azure for Students subscription rather than the class subscription, and the UI is a Storage static website, which is what the course's `system.schema.json` expects. ADR-8 records both, and why the SQL server is in Belgium Central and named `-sql-be`.

## 3. Database diagram per service

Each diagram matches the migrations in `services/<name>/migrations/` after the last one. `schema_migrations` is created by `migrate.py` in both databases.

### specs database (001_init, 002_health_check)

```mermaid
erDiagram
  style ||--o{ style_size : "has sizes (cascade)"
  style ||--o{ point_of_measure : "has POMs (cascade)"
  point_of_measure ||--o{ grade_rule : "graded by (cascade)"
  style_size ||--o{ grade_rule : "step into this size"
  style {
    int id PK "IDENTITY"
    nvarchar code UK "BIN2"
    nvarchar name
    nvarchar base_size
  }
  style_size {
    int id PK "IDENTITY"
    int style_id FK
    nvarchar label "unique per style"
    int position "unique per style"
  }
  point_of_measure {
    int id PK "IDENTITY"
    int style_id FK
    nvarchar code "unique per style"
    nvarchar description
    int base_value_mm
    int tolerance_mm
  }
  grade_rule {
    int pom_id PK, FK
    int size_id PK, FK
    int increment_mm
  }
  health_check {
    int id PK "always 1"
    datetime2 checked_at
  }
  schema_migrations {
    nvarchar version PK
    char checksum "SHA-256"
    datetime2 applied_at
  }
```

### samples database (001_init, 002_health_check, 003_store_verdict)

```mermaid
erDiagram
  sample_round ||--o{ round_measurement : "has (cascade)"
  sample_round {
    int id PK "IDENTITY"
    int style_id "plain id, no FK: styles live in specs"
    nvarchar style_code "snapshot"
    nvarchar size_label
    nvarchar stage "proto | fit | pre-production"
    datetime2 recorded_at
  }
  round_measurement {
    int round_id PK, FK
    nvarchar pom_code PK
    nvarchar description "snapshot"
    int target_mm "snapshot"
    int tolerance_mm "snapshot"
    int measured_mm
    bit passes "added by 003, backfilled"
  }
  health_check {
    int id PK "always 1"
    datetime2 checked_at
  }
  schema_migrations {
    nvarchar version PK
    char checksum "SHA-256"
    datetime2 applied_at
  }
```

`sample_round.style_id` lost its link to `style` at the split. Nothing enforces it in the database. `samples` checks it once, when the round is recorded, by asking `specs` for the graded spec, and the snapshot keeps the round readable if the style is later deleted (ADR-7).

## 4. Migration evidence on Azure

Migration `003_store_verdict.sql` changes `round_measurement`, which already held data on Azure. It adds `passes` as nullable, backfills it from the inclusive-tolerance rule, then makes it `NOT NULL`, all in one transaction.

1. **Before** (`docs/evidence/migration-003-before.txt`, captured 2026-11-27 16:00 UTC at commit 1b5e261). `schema_migrations` lists 001 and 002. `round_measurement` has no `passes` column and holds six rows in two rounds (proto and fit, style size L).
2. **Deployment run**: CD run [46030101933](https://github.com/kaspersen-will/TechPackGrading/actions/runs/46030101933) on commit a4e79fa.
3. **Startup log** (`docs/evidence/migration-003-startup-log.txt`, from `az containerapp logs show`):
   `2026-11-27 16:04:29,950 INFO migrate applied migration 003_store_verdict.sql`, then gunicorn `Listening at: http://0.0.0.0:8001`.
4. **After** (`docs/evidence/migration-003-after.txt`): `schema_migrations` lists 001–003, `passes` is `bit NOT NULL`, and the same six rows are there with their verdicts backfilled (CH 575 against 560 ± 10 in the proto round is the one fail).

## 5. Partial-failure evidence

Captured on the compose stack with `docker compose stop specs`. The full transcript is in `docs/evidence/partial-failure.txt`.

| Request to `samples` while `specs` is stopped | Answer |
|---|---|
| `GET /health` | `200 {"status":"ok","db":"ok"}`: health reflects only samples' own database |
| `GET /rounds`, `GET /rounds/1002` | `200` with the recorded rounds and verdicts, read from the snapshot |
| `POST /rounds` (record a new round) | `503` in 0.21 s: `"The specs service is not responding, so this round can't be checked against its spec. Nothing was saved. Recorded rounds are unaffected; try again in a minute."` |
| `GET /rounds` afterwards | Same list as before: no partial round was written |

The UI shows the `error` field of that response in red under the new-round form, so the user sees the message above instead of a stack trace or a spinner. `samples` logs `WARNING app cross-seam call failed: specs did not answer` followed by its request line `POST /rounds 503 205.8ms`. After `docker compose start specs`, the same request returns `201`.

The failure is fast here because the `specs` hostname no longer resolves. When `specs` is reachable but slow, `SPECS_TIMEOUT_S` (25 s) bounds the wait and gives the same 503. `test_slow_specs_times_out_instead_of_hanging` in `services/samples/tests/test_specs_client.py` covers that against the stub server, and `test_specs_down_is_a_clear_503_and_saves_nothing` in `test_routes.py` covers the 503 (ADR-9).

## 6. Pipeline evidence

- **Successful CD run on main**: [46030895773](https://github.com/kaspersen-will/TechPackGrading/actions/runs/46030895773). CI (validation, lint, tests with coverage, image builds and pushes), deploy of both Container Apps and the UI, then the health check passing for commit 7665c14.
- **Failed run that was fixed**: [46020930696, attempt 1](https://github.com/kaspersen-will/TechPackGrading/actions/runs/46020930696/attempts/1), the first deploy after merging PR #1. The deploy job failed with `ExpressRevisionSuffixNotSupported`. Recent `az` versions create a Container Apps environment in Express mode, which rejects the `--revision-suffix` that `cd.yml` sets on every deploy. Fix: switch the environment to the standard Consumption (workload profiles) mode with one `az rest` PATCH, now step 5 of the README setup, then re-run the job. Attempt 2 succeeded.

## 7. AI disclosure

TODO: paste the syllabus AI-disclosure statement used in Assignment 1. Every AI-assisted change, including the Dockerfiles, compose file, workflows and migrations, is logged in `AI_USAGE.md` with what I changed and an explanation in my own words.
