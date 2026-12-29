# PymGrid · 20-day build log

**29 December 2026 – 17 January 2027** · Local distributed computing prototype

Can three workers on one laptop resize 100 images and finish the job if one worker stops? The test passes when every input has exactly one correctly sized output. The run report will show elapsed time, assignments and retries.

## Daily updates

### Day 1 · 29 December 2026

Reviewed the architecture diagram and mapped the path from job submission to verified output. Split the prototype into 20 daily targets and defined the worker failure test. No code or benchmarks yet.

**Next up** — Set up the Go packages for the controller, worker and CLI.

<!-- Append dated entries here. Include actual changes, commits, test results, blockers and the next step. Check off targets only when verified. -->

## Roadmap

Dates are targets. The daily entries record what actually happened.

- [x] **01 · 29 Dec** — Map the architecture and define the demo
- [ ] **02 · 30 Dec** — Set up the Go controller, worker and CLI packages
- [ ] **03 · 31 Dec** — Start PostgreSQL, Redis and MinIO with Docker Compose
- [ ] **04 · 1 Jan** — Add migrations for workers, jobs, tasks and attempts
- [ ] **05 · 2 Jan** — Implement the controller health check and authenticated API
- [ ] **06 · 3 Jan** — Register three local workers over gRPC and track heartbeats
- [ ] **07 · 4 Jan** — Report available CPU and memory and enforce contribution limits
- [ ] **08 · 5 Jan** — Submit an image folder through the CLI and create one task per image
- [ ] **09 · 6 Jan** — Schedule tasks by capacity and queue them in Redis Streams
- [ ] **10 · 7 Jan** — Dispatch tasks to eligible workers and track active assignments
- [ ] **11 · 8 Jan** — Resize a real image in an isolated worker container
- [ ] **12 · 9 Jan** — Store outputs in MinIO and verify dimensions and input IDs
- [ ] **13 · 10 Jan** — Show job progress, assignments and elapsed time in the CLI
- [ ] **14 · 11 Jan** — Reassign unfinished tasks when a worker stops responding
- [ ] **15 · 12 Jan** — Test late results and retries for duplicate or missing outputs
- [ ] **16 · 13 Jan** — Run 100 images across three workers and stop one mid-job
- [ ] **17 · 14 Jan** — Automate the recovery test and record timings and retry history
- [ ] **18 · 15 Jan** — Reproduce the demo from a clean setup and document the commands
- [ ] **19 · 16 Jan** — Add a live dashboard view if the recovery test passes
- [ ] **20 · 17 Jan** — Repeat the demo and publish measured results and open issues

## Planned architecture

```mermaid
flowchart TD
  U[User] --> UI[PymGrid Dashboard] & CLI[PymGrid CLI]
  UI & CLI --> API[API and Authentication]
  API --> C[PymGrid Controller]
  C --> DB[(PostgreSQL)]
  C --> RM[Resource Manager] --> M[Live Monitoring] --> UI
  C --> S[Task Scheduler] --> Q[Redis Queue] --> D[Task Dispatcher]
  D --> A[Worker A] & B[Worker B] & W[Worker C]
  A --> IA[Isolated Execution]
  B --> IB[Isolated Execution]
  W --> IC[Isolated Execution]
  IA & IB & IC --> R[Result Storage]
  R --> V[Result Verification] --> F[Final Output] --> UI
```

The first demo uses the CLI. Dashboard work follows a successful recovery test.
