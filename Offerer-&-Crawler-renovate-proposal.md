# Old normal-crawling flow and the two proposed changes

Solid arrows show the **old normal operation**. The two orange annotations mark
proposed changes; they are not additional steps in the old flow. Configuration
values such as watermarks, batch sizes, and concurrency limits are omitted here
because they are tunable.

```mermaid
flowchart TB
    DB[(Database: URL frontier, domain state, scores)]

    subgraph OFFERER[Offerer: choose what to crawl]
        OT[Start refill cycle for this offerer's shard range]
        OF[Scan ready domain files in the assigned crawler directory]
        OW{Ready-file count below refill watermark?}
        OP[Peek eligible domains and URLs within assigned shards]
        OR[Order candidates using database scores and scheduling state]
        ON{More candidates and free file slots?}
        OC[Claim a bounded URL batch for one domain]
        OU[Recheck eligibility and pause state; skip locked rows]
        OD[Commit scheduling updates: should_crawl=false, scheduling time and counters]
        OE{Claim returned URLs?}
        PUB[Atomically publish domain_ID.json: timestamp, domain ID, URL list]
        OS[Wait for next configured refill cycle]

        OT --> OF --> OW
        OW -->|No| OS
        OW -->|Yes| OP --> OR --> ON
        ON -->|No| OS
        ON -->|Yes| OC --> OU --> OD --> OE
        OE -->|No| ON
        OE -->|Yes| PUB --> ON
        OS --> OT
    end

    DB --> OP
    DB --> OU
    OD --> DB

    FILES[(Ready domain files on shared IPC storage)]
    PUB --> FILES
    FILES --> OF

    subgraph INTAKE[Crawler: old normal-work intake]
        CT[Startup, periodic top-up, completion or idle event]
        CW{Domain watermark permits loading, or forced intake?}
        CR[Choose ready files; exclude domains already owned by the crawler]
        READ[Read a domain's URL list and delete its ready file]
        RES[Increment pending URL and per-domain ownership counters]
        BUILD[Build normal Scrapy requests with parse callback and error callback]
        NQ[Normal request queues]

        CT --> CW
        CW -->|No| CT
        CW -->|Yes| CR --> READ --> RES --> BUILD --> NQ
    end

    FILES --> CR

    subgraph DISPATCH[Crawler: scheduling and downloading]
        ENGINE{Can the engine admit another request?}
        PAUSE[Wait: global downloader capacity or scraper response-buffer threshold reached]
        SOURCE[Select normal or API/manual source using configured sharing policy]
        SLOT[Downloader-aware scheduling: choose a least-active queued slot]
        POLICY[Apply site headers and middleware, robots rules, and shared concurrency leases]
        LIMIT[Wait as needed for the site's slot delay and concurrency allowance]
        HTTP[Perform HTTP request and receive response body]
        RETRY{Retry or redirect required and allowed?}
        ROUTE{Which callback owns this request?}

        NQ --> ENGINE
        ENGINE -->|No| PAUSE --> ENGINE
        ENGINE -->|Yes| SOURCE --> SLOT --> POLICY --> LIMIT --> HTTP
        HTTP --> RETRY
        RETRY -->|Yes: retain source| SOURCE
        RETRY -->|No: final response or failure| ROUTE
    end

    API[Existing API download jobs: separate bounded job consumer]
    MQ[API/manual request queues]
    API --> MQ --> SOURCE

    subgraph PROCESS[Crawler: old normal response processing]
        RESULT{Final result}
        HTML{Accepted HTML content type?}
        PARSE[Parse HTML using configured parser pool or inline parser]
        EXTRACT[Extract title, links, anchors and page features]
        ITEM[Build normal page-result item]
        FAIL[Build normal failure item: HTTP, network or non-HTML result]
        OWN[Release normal pending and per-domain ownership counters]
        PIPE[Run existing JSON output pipeline]
        WRITE[Append record to normal time-bucketed crawl-output JSONL]

        ROUTE -->|Normal request| RESULT
        RESULT -->|Response| HTML
        RESULT -->|Error callback| FAIL
        HTML -->|Yes| PARSE --> EXTRACT --> ITEM
        HTML -->|No| FAIL
        ITEM --> OWN
        FAIL --> OWN
        OWN --> PIPE --> WRITE
        OWN -->|May trigger top-up| CT
        WRITE -->|Processing progress allows further admission| ENGINE
    end

    FETCH[Existing API callback: save HTML and per-URL job metadata; no normal parsing]
    ROUTE -->|API/manual request| FETCH
    FETCH --> APIRESULT[(API job result storage)]

    subgraph DOWNSTREAM[Existing downstream processing]
        OUTPUT[(Normal crawl-output JSONL)]
        SCAN[Router scans output and waits for eligible time folders]
        ROUTER[Route crawl results and discovered links to ingestion streams]
        INGEST[Ingestor reads routed records and writes database batches]
        INLINE[Inline scoring where applicable, UPSERTs, history and commit]
        SCORE[Background scorer refreshes due URL scores]

        WRITE --> OUTPUT --> SCAN --> ROUTER --> INGEST --> INLINE --> DB
        DB --> SCORE --> DB
    end

    C1["CHANGE 1 — Offerer publication and refill visibility<br/>Replace domain-file publication/counting with HTTP ingest-job submission<br/>Query active jobs to count queued plus processing URLs"]
    C2["CHANGE 2 — Crawler intake and completion boundary<br/>Replace normal domain-file loading with the existing bounded API job consumer<br/>Add ingest mode using the same parser and JSONL writer<br/>Keep work outstanding until its output is persisted"]

    C1 -.-> OF
    C1 -.-> PUB
    C2 -.-> READ
    C2 -.-> RES
    C2 -.-> OWN
    C2 -.-> PIPE

    classDef change fill:#fff3cd,stroke:#b45309,stroke-width:2px,color:#111827;
    classDef target fill:#fffbeb,stroke:#b45309,stroke-width:2px;
    class C1,C2 change;
    class OF,PUB,READ,RES,OWN target;
```

## The two details to change

| | Old operation | Proposed replacement |
|---|---|---|
| **1. Offerer publication and refill visibility** | Publish per-domain files and decide replenishment largely from the number of files still on disk. A consumed file disappears even though its URLs can remain queued or processing. | Submit `processing_mode: ingest` jobs through the API. Query pending/running jobs by offerer reference, count `total_urls - completed_urls`, and bound additional claims. The offerer needs no mount of the API job directory. |
| **2. Crawler intake and acknowledgement** | Read and delete domain files, populate normal request queues, and release ownership counters when parsing/error handling finishes, before the JSON output pipeline finishes. | Reuse the bounded API job consumer for ingest work. Download, parse, extract links, and write through the existing normal pipeline. Acknowledge each URL after its JSONL output has been written and fsynced and its job result metadata is saved. |

The second change does **not** introduce strict FIFO execution. Retain the old
API consumer's remaining-service-time heuristic, site limits, downloader-aware
scheduling, and fetch/ingest source sharing. URL/domain business values remain
inside the offerer; they are not sent to the crawler. The scheduling heuristic
estimates work from backlog, delay and latency, rather than assigning business
value to a site.

The router, ingestor and scorer keep reading the existing normal output/database
paths. They do not read API job result storage. An ingest job being completed
means its crawl output was persisted, not that database ingestion or background
scoring has finished. Retries can produce duplicates: delivery is at-least-once.

Chunk-ready notifications are a separate future change. They are not part of
these two replacements and are not shown as implemented in this old-operation
flowchart. If added, the crawler should announce persisted output chunks; the
router should announce its routed chunks. The offerer should not announce that
output is ready, and downstream processing should not wait for a whole job.

The experimental demand-snapshot path is also separate from the ordinary v1
flow above. It adds inventory feedback and different intake gates, but still
uses domain files. Its details are in
[consumer-driven allocation](docs/12-consumer-demand-scheduling.md).
