# Offerer and crawler architecture: v1 and proposed v2

## Status and purpose

This document compares the existing domain-file framework with the proposed
API-job framework. V2 support is implemented locally and has been staged for a
crawler 0 canary. That test was interrupted by the VPN outage before its
measurement began. V2 is not a completed production rollout, and its throughput
improvement has not been established. Current production recovery must be
verified separately when connectivity returns.

The goal is to reuse the existing API job mechanism for normal crawling, bound
accepted work through output persistence, and give the offerer visibility into
unfinished jobs. Business decisions stay in the offerer; download policies and
execution stay in the crawler.

**The proposed framework retains the existing API consumer's remaining service time
scheduling heuristic. It does not require strict FIFO execution.**

## V1: domain files for normal crawling, jobs for API downloads

```mermaid
flowchart TD
    DB[(URL frontier and scores)] --> O[Offerer: select and claim URLs]
    O --> F[Per-domain files in crawler queue]
    F --> Q[Crawler: read files into normal request queues]
    Q --> D[Shared downloader and site limits]
    D --> P[Normal HTML parser and link extraction]
    P --> W[Crawler output JSONL]
    W --> R[Router]
    R --> I[Ingestor]
    I --> DB
    DB --> S[Background scorer]
    S --> DB

    C[API client] --> A[API: create download job]
    A --> J[File-backed job partitions]
    J --> M[Bounded API job consumer]
    M --> D
    D --> H[API callback: save HTML and result metadata]
    H --> JR[Job result storage]
```

### Normal crawling

1. The offerer selects eligible domains and URLs from its assigned database
   shards, using scores and scheduling state. Claiming a URL updates its
   scheduling state in the database.
2. It publishes `domain_<id>.json` files containing a domain ID, publication
   timestamp, and URLs. URL and domain scores are not part of this contract.
3. The crawler reads a file, removes it from the ready directory, and loads the
   URLs into its request queues. Work can remain queued or processing after its
   domain file has disappeared.
4. Scrapy dispatches requests under global and per-site limits. The normal path
   uses downloader-aware, least-active-slot selection; experimental demand mode
   additionally gates admission by policy-slot availability.
5. Responses go through the normal parser and JSONL output pipeline. The router,
   ingestor, and scorer process the resulting records through their existing
   interfaces.

The ordinary refill logic mainly observes ready domain files. Their count does
not fully describe work already inside the crawler. The demand experiment adds
consumer inventory snapshots, but retains the domain-file transport and normal
request queues. See [consumer-driven allocation](docs/12-consumer-demand-scheduling.md).

### API downloads

The existing API follows a different intake path. It accepts a URL list, routes
it to the owning crawlers, and publishes a job manifest and per-worker markers.
The API consumer groups unfinished URLs by downloader slot and admits a bounded
number of requests. It saves HTML and per-URL results without running the normal
parser, extracting links, or producing ingestion records.

Both paths share the downloader and site policies, but differ in intake,
completion tracking, and response processing. A fast API-only download test
therefore does not demonstrate the same throughput for full normal crawling.

### Limitations motivating v2

- A ready-file count can fall while substantial work remains queued internally.
- Large internal queues weaken the connection between recent offerer decisions
  and the work being executed now.
- Free capacity for a valuable site does not guarantee admission: global
  downloader or scraper backpressure can pause all new requests.
- The API's bounded job lifecycle is available only to the HTML-download path.

## V2: offerer and external clients submit jobs through the API

```mermaid
flowchart TD
    DB[(URL frontier and scores)] --> O[Offerer: select and claim URLs]
    O -->|GET active jobs| A[Job API]
    O -->|POST ingest jobs| A
    C[External client] -->|POST fetch or ingest jobs| A
    A --> J[Job manifests and worker partitions]
    J --> Q[One job consumer with fetch and ingest queues]
    Q --> D[Shared downloader and site limits]
    D -->|fetch| H[Save HTML and per-URL results]
    D -->|ingest| P[Existing parser and link extraction]
    P --> W[Existing JSONL writer]
    W --> ACK[Acknowledge persisted output in job progress]
    H --> JS[Job status and result storage]
    ACK --> JS
    JS --> A
    W --> R[Existing router]
    R --> I[Existing ingestor]
    I --> DB
    DB --> S[Existing background scorer]
    S --> DB
```

### Responsibility boundaries

| Component | Responsibility |
|---|---|
| Offerer | Evaluate domain/URL value, select eligible URLs, claim them, choose job sizes, and replenish within its outstanding-work budget. |
| API | Validate submissions, normalize and deduplicate URLs within each request, determine worker ownership, publish jobs, and expose progress/results. |
| Crawler | Admit and execute accepted jobs, enforce site policies and source sharing, parse ingest responses, persist output, and acknowledge completion. |
| Router | Read normal crawl-output records and route them into the existing ingestion streams. |
| Ingestor | Apply crawl results and discoveries to the database. |
| Scorer | Continue existing inline/background scoring through the database path. |

The offerer does not read crawler QPS rules, concurrency settings, AutoThrottle
state, or hostname-specific middleware. The crawler receives no business scores
and does not decide that a named website deserves more value-based priority.

### Two processing modes

| Mode | Processing | Output | Completion boundary |
|---|---|---|---|
| `fetch` | Download the submitted URL. | HTML and per-URL metadata in job storage. | The result has been saved. |
| `ingest` | Download, parse, extract links/features, and use the normal output pipeline. | Normal crawl-output JSONL, plus per-URL job metadata. HTML is not copied into job storage. | The JSONL record has been written and fsynced, then job metadata is saved. |

`fetch` remains the default for existing API clients. Ingest jobs reuse the
existing parser pool and JSON writer; they do not introduce another parser,
writer process pool, router, or ingestor.

HTTP and network failures in ingest jobs produce the usual failure records.
Those URLs count as failed after their failure records have been persisted.
Parser or output infrastructure failures leave work unfinished for retry.

### Offerer/API contract

The offerer submits through the existing endpoint:

```http
POST /v1/manual-bulk-crawls
Content-Type: application/json
```

```json
{
  "urls": ["https://example.com/article"],
  "processing_mode": "ingest",
  "client_reference": "offerer/0/domain/123"
}
```

The response contains a `job_id`. `client_reference` identifies the offerer and
domain for bookkeeping; it conveys no domain value and is not an exactly-once
idempotency key. The API retains responsibility for routing URLs to workers.

Before claiming more URLs, the offerer queries its pending and running jobs:

```http
GET /v1/manual-bulk-crawls?crawler_id=0&client_prefix=offerer/0/&limit=200
```

The response contains `jobs` and `next_cursor`. Further pages use `after`.
Finished job history is excluded. The offerer computes outstanding work as:

```text
sum(total_urls - completed_urls)
```

This includes queued, downloading, parsing, and writing URLs because ingest
completion is acknowledged after output persistence. The offerer excludes
domains with active jobs and caps additional claims using
`max_outstanding_job_urls`.

The offerer communicates with the API over HTTP. It does not need the API job
directory mounted into `scheduler_control`. A small local dispatch outbox in
its existing IPC storage retains submitted URL claims across HTTP failures.

### Crawler scheduling: retain the existing heuristic

Jobs are discovered in submission order and URLs retain their order within a
source/site queue. **Execution across sites is not strict FIFO.** Among eligible
slots, the consumer retains the existing estimate:

```text
seconds_per_url = max(slot_delay, observed_latency / slot_concurrency)
remaining_service_time = remaining_URLs * seconds_per_url
```

It prefers the largest estimated remaining service time, with the existing small
fixed random jitter for ties. This estimates remaining work; it is not a URL or
domain business score. Latency uses the existing smoothed time-to-headers
measurement, so the estimate is imperfect for slow response bodies.

A site at its admission cap yields to other eligible sites. Global concurrency,
site delays, AutoThrottle, robots policies, and shared concurrency leases remain
in force. Scrapy's downloader-aware source queues are also retained: v2 does not
remove every least-active-slot decision inside Scrapy.

Fetch jobs use the API/manual source; ingest jobs use the normal source. Separate
pending queues prevent a large, older fetch job from hiding ingest work for the
same site. Under the existing weighted policy, both sources retain their shares
while competing and can use the full relevant limit when the other has no work.
These are request/admission shares, not CPU, memory, or end-to-end QPS guarantees.

Accepted job requests remain outstanding through their processing and output
acknowledgement. This bounds prefetch rather than loading a large normal-work
backlog into Scrapy and releasing admission capacity at download completion.

## Output, acknowledgement, and recovery

The router and ingestor do **not** read API result storage. Ingest jobs write to
the same crawler output location and JSONL schema as normal crawling. The router
reads those records, the ingestor updates the database, and scoring continues
through the existing database path.

API status describes crawler work:

```text
accepted → pending → running → completed
```

`completed` means every URL has a persisted result, which may be success or
failure. It does not mean the router has processed all output, the database has
been updated, or background scoring has finished. Downstream lag must still be
measured independently.

Delivery is at-least-once. If the crawler writes a record and crashes before
saving its job checkpoint, retry can produce a duplicate record. Similarly, an
offerer reconciles a lost HTTP reply against active jobs before resubmitting;
an already-completed job may be replayed if its acceptance was never recorded.
The outbox does not make the database claim and filesystem publication a single
transaction; that boundary remains a limitation if stronger delivery guarantees
are required.

## Optional next step: ready-output notifications

Chunk-ready notifications are proposed but are not implemented in this job-path
change or included in its canary.

If added, the **crawler** should publish a durable ready marker after closing an
output chunk. The router can consume that chunk and publish its routed chunks
for the ingestor. A chunk must not be appended to after it is declared ready.
This lets completed output advance while slower URLs in the same job remain
outstanding.

The offerer should not announce that crawl output is ready: it does not own the
write-completion boundary. Whole-job completion remains useful for status, but
should not become a barrier that holds back every completed URL. Notifications
can accelerate discovery while durable files, checkpoints, and scanning provide
recovery if a notification is missed. A broker is not required for this step.

## Migration and validation

1. Deploy API and crawler support for processing modes. Ingest manifests use
   protocol version 2 so older workers cannot silently treat them as fetch jobs.
   Legacy version-1 jobs without a mode remain fetch jobs.
2. Preserve unread legacy offers and drain already-loaded normal work before
   switching a crawler. API jobs must retain their existing checkpoints.
3. Enable the crawler's `IPC_JOB_INGEST_ENABLED` setting. In job-only mode it
   bypasses the legacy domain-file reader and demand-snapshot publication.
4. Set the corresponding offerer's `job_api_url` and outstanding-work bound.
   An empty API URL retains the legacy domain-file transport for rollback.
5. Measure a canary before replacing the remaining workers.

The staged canary used the following offerer settings; these are experimental
values, not a claim about deployed production defaults:

```yaml
offerer:
  job_api_url: "http://api:8081"  # Private canary API; normal API uses port 8080.
  max_outstanding_job_urls: 2048
  per_domain_url_cap: 512
  scan_interval_sec: 5
```

Validation should compare high-value-domain normal QPS, total successful
responses, job queue wait, parser/writer backlog, CPU/RAM, downstream lag, and
errors. Separate the warmup/drain period from the timed run, and account for
different URL mixes when comparing runs. A new transport alone does not guarantee
that a domain reaches its rate ceiling: processing backpressure, source sharing,
and network latency can still constrain it.

## Implementation references

- [API endpoints](containers/api/app.py) and [job service](containers/api/service.py)
- [Offerer HTTP client](containers/scheduler_control/offerer/job_client.py)
- [Offerer selection and publication](containers/scheduler_control/offerer/service.py)
- [Shared job manifest and checkpoint contract](libs/ipc/manual_bulk_crawl.py)
- [Crawler job admission and completion](containers/crawler/crawler/manual_bulk_crawls.py)
- [Crawler source scheduling](containers/crawler/crawler/fair_scheduler.py)
- [Normal JSONL pipeline](containers/crawler/crawler/pipelines.py)
- [Existing downstream data flow](docs/03-data-flow-and-ipc.md)
