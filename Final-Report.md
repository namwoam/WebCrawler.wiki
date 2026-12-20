# Final Report — Crawler Infrastructure: From URL Selection to Durable Ingestion

**梁安哲 (An-Che Liang) · R14725077 · NTU CSIE 5376 · Fall 2026**

## 1. Business impact

Over eight matched hours, the 16-crawler fleet delivered **53.6% more successful responses** with the redesign than with the legacy pipeline. The largest gains were on the sites we prioritized. Successful response rates rose to **5.54×** the baseline for the top 20 domains and **5.96×** for the top 100.

I led two connected projects. [#163](https://github.com/NTU-CSIE5376/WebCrawler/issues/163) changed how the fleet selects, schedules and processes requests. [#171](https://github.com/NTU-CSIE5376/WebCrawler/issues/171) redesigned how the resulting pages and links reach the database. Both projects have run on production traffic and are awaiting merge.

### 1.1 Fleet throughput and top-domain utilization

![Comparison of fleet throughput and top-domain utilization across two eight-hour windows](https://raw.githubusercontent.com/wiki/namwoam/WebCrawler/final-report-assets/fleet.png)

*Figure 1. The same 16-worker fleet ran the redesign on December 19 and the legacy pipeline on December 20, from 05:00 to 13:00 Taipei time (UTC+8) on each day. The comparison uses successful HTTP responses from scheduled crawling. Manual fetches are excluded.*

| Scope | Legacy QPS | Redesign QPS | Throughput gain | Legacy utilization | Redesign utilization | Utilization gain |
|---|---:|---:|---:|---:|---:|---:|
| All domains | 463.7 | 712.0 | **+53.6%** | — | — | — |
| Top 20 (T20) | 4.93 | 27.30 | **5.54×** | 4.76% | 26.39% | **+21.63 pp** |
| Top 100 (T100) | 22.11 | 131.84 | **5.96×** | 3.41% | 20.33% | **+16.92 pp** |

The fleet completed **20.51 million** successful requests during the trial versus **13.35 million** on legacy. Of the 7.15 million additional responses, **3.16 million came from T100**. Those sites accounted for 44% of the difference. T100 includes T20, so their gains overlap.

For both windows I used the same 100 domains ranked by stored URL count and the same 48-hour peak rates. Utilization measures how much of that observed capacity the fleet used on average. Changes are in percentage points (pp). [Section 2.6](#26-measuring-how-well-we-use-the-fleet) explains the calculation.

**Scope of the comparison.** These were the first eight complete morning hours shared by both deployments after the December 20 rollback. Matching clock hours reduces time-of-day differences. Site response times, available URLs and database load could still vary between days. The comparison measures the deployed systems together and cannot isolate the effect of one PR. Successful responses can include repeat visits and do not directly measure new indexed pages.

### 1.2 Can ingestion keep up?

One fetched page can produce hundreds of outgoing links. A faster crawler only helps the rest of the search engine if ingestion can keep URL state current and release processed files.

In an earlier [six-hour integration test](https://github.com/NTU-CSIE5376/WebCrawler/issues/171), the backend checkpointed **632.17 million discoveries and 4.83 million content records**. All 256 discovery shards and 16 content workers reached the final checkpoint 5 minutes 29 seconds after cutoff. In a separate [fixed-backlog test](https://github.com/NTU-CSIE5376/WebCrawler/pull/176), they processed **97,900 discovery inputs/s** with real database writes. That test started with routed data and excluded routing time.

**Rollout recommendation.** Keep the legacy path available until an uninterrupted run verifies throughput, write completeness and recovery together. Database deadlocks interrupted a separate validation run. [Section 3.3](#33-fleet-trials-and-recovery) records the evidence and the follow-up.

### 1.3 Other work delivered this semester

Alongside the two redesigns, I shipped [ten merged changes](#32-ten-merged-contributions) across the crawler and search engine, built a [three-node crawler prototype](#28-distributed-crawler-prototype) and tested it on one million URLs. I also [moved the main database workload off the crawler host](#27-database-placement) to reduce competition for disk access.

## 2. Technical description

### 2.1 Why redesign both halves of the pipeline?

The old system could have a full queue, idle download capacity and a growing ingestion backlog at the same time. Those symptoms came from two decisions about what to count. The offerer counted **domains with a queue file** to decide when a crawler needed work. The ingestor tracked **one position per folder stream** even though processing the page and processing its outgoing links had very different costs.

Consider a high-value site that can serve six requests per second. Under the [legacy configuration](https://github.com/NTU-CSIE5376/WebCrawler/blob/1f40acf7a7d8fe7274cc6c3f6a73f481b4174593/containers/scheduler_control/config/control.yaml), a newly selected domain received at most 100 URLs per refill. At six requests per second, that supplies about **17 seconds of work**. The offerer slept for **60 seconds** after each cycle and could skip the next refill if enough other domains still had files. A busy crawler could therefore run out of work for that particular site. This example assumes no other queued work for the site.

One successful request also creates two kinds of work. A page with 200 outgoing links produces one fetch result and potentially 200 discoveries before filtering and deduplication. The old ingestor finished the discovery pass for a folder before processing the results. A slow discovery write could delay unrelated page updates. Speeding up the crawler alone would send work into that queue faster.

| Decision | Legacy pipeline | Redesign in #163 and #171 | Why it matters |
|---|---|---|---|
| When to refill | Count queued domains. Below 120, refill toward 200 and exclude domains that already have a file. | Read usable queue depth, successful response rates and processing pressure every cycle. Wait five seconds between decisions. | A delayed site can have a long queue while the worker still has room for other work. |
| Which sites receive URLs | Claim at most 100 URLs per selected domain each cycle. | Allocate a worker-wide budget by demand and domain rank, with T20 and T100 reservations. | A productive site can receive more than 100 URLs. Other sites can use any unused share. |
| How work reaches the crawler | Scheduled work arrives in per-domain files. Manual requests arrive through the API. | The offerer submits ingest jobs through the same API that accepts fetch jobs. Both modes expose progress. | The offerer can account for unfinished work after the crawler has read it. |
| Where CPU work runs | The crawler process handles download callbacks, parsing and JSON output. | Bounded parser processes and a writer process return results and acknowledgments. | Long callbacks have less opportunity to delay new downloads. |
| How data moves downstream | The router emits mixed JSONL. Each ingestor reads it twice, first for discoveries and then for page results. | The router batches pages and produces separate typed Parquet streams. Each consumer reads the columns it needs. | Workers avoid repeated JSON decoding and can process the two streams independently. |
| How workers make progress | One worker processes a group of destination shards and advances one folder checkpoint. | Each discovery shard has an ordered pipeline. Content has an independent checkpoint. Cleanup waits for all required consumers. | A slow shard still limits safe cleanup, but other shards and page results can move forward. |

The redesign kept three boundaries intact. The crawler still enforces site limits, crawler output still crosses the router boundary in ten-minute JSONL folders, and links still belong to the destination domain's shard. This let me test scheduling, file formats and database writes separately.

**One page through the redesigned pipeline.** The offerer selects a URL and submits an ingest job. The crawler downloads the page and extracts its links. The router sends the page result to its owner and each outgoing link to the owner of its destination. A link to another site may therefore reach a different database worker from the page that exposed it.

```mermaid
flowchart TB
    subgraph Frontend["Project 163 · Select and crawl"]
        R["Domain ranking and eligible URLs"] --> O["Offerer decides whether to refill"]
        O --> A["Crawl API and persisted jobs"]
        M["Manual fetch clients"] --> A
        A --> C["16 crawlers with shared site limits"]
        C --> F["Queue state and successful response rates"]
        F --> A
        A -->|Offerer reads feedback| O
        C -->|Fetch job| H["Downloadable HTML and metadata"]
        C -->|Ingest job| P["Parser pool and bounded JSON writer"]
    end
    P --> J["10-minute JSONL folders"]
    subgraph Backend["Project 171 · Route and ingest"]
        J --> B["16 routers batch pages"]
        B --> D["Discovery Parquet by destination shard"]
        B --> T["Content Parquet by page owner"]
        D --> S["256 ordered discovery pipelines"]
        T --> I["16 content workers"]
        T --> E["Feature extraction"]
        S --> U["URL state in YugabyteDB"]
        I --> U
        I --> V["Fetch history and counters"]
    end
```

*Figure 2. The API carries job instructions and feedback. The bulk data travels through files. The crawler never asks the offerer for more work.*

### 2.2 Project #163 — Keep useful work available

**Why a shorter timer was insufficient.** Before [PR #133](https://github.com/NTU-CSIE5376/WebCrawler/pull/133), workers could wait 15–19 minutes between useful refills. The database could scan millions of URL entries before selecting a few hundred domains. I changed the query to stop probing once it found eligible work. In a read-only replay across 16 shards, the summed query time fell from 948.6 to 27.8 seconds with identical ordered results. This made selection faster, but the offerer still had to decide how much work each site could use.

For example, 1,800 queued Wikipedia URLs do not occupy 1,800 download slots. The site has its own concurrency, delay and cooldown rules. Counting the entire queue as ready can suppress the next refill just when the crawler needs work from other domains.

**Separate selection from execution.** I extended the [manual crawl API](https://github.com/NTU-CSIE5376/WebCrawler/pull/84) with two job modes. A **fetch** job returns HTML and metadata to its caller. An **ingest** job follows the parsing, link extraction and persistence path. Both share downloader capacity and site policy. The offerer owns ranking and URL selection. The crawler owns when a request can run and reports what it actually completed. This lets the offerer use feedback without duplicating crawler policy.

**The refill decision.** I experimented with mixed-integer optimization and predictive control. The difficult part was estimating service capacity from a workload the offerer itself had chosen. A domain receiving few URLs could report low QPS even when it could handle more. A controller that treated that rate as a hard ceiling could keep the domain undersupplied. I replaced the [earlier planner](https://github.com/NTU-CSIE5376/WebCrawler/pull/161) with a [binary refill decision](https://github.com/NTU-CSIE5376/WebCrawler/pull/196).

1. Read the worker's queue and successful-response feedback. Wait when processing is saturated or the worker has at least **10,000 usable URLs**. Count site-delayed work only to the extent it is expected to become runnable within the coverage window.
2. When the gate opens, size one refill for 60 seconds of work. At 50 QPS this is **3,000 URLs**, subject to available demand, a 50,000-URL refill ceiling and a 100,000-URL outstanding limit. Check again five seconds after completing the decision.
3. Read eligible inventory with [four independent database sessions](https://github.com/NTU-CSIE5376/WebCrawler/pull/177). Use the domain score to rank sites and the URL score to order pages within a site.
4. Publish claimed URLs through a persistent outbox. Workers wake when a job appears and periodically check for missed notifications. The outbox allows submission retries. A crash between the database claim and the outbox write remains a recovery gap.

**Giving important domains room to grow.** Every six hours, the ranking publisher selects policy-allowed, eligible domains with score 0.95. It orders them by total stored URL count across all statuses, with domain ID breaking ties. The API exposes the same ranking at `/v1/domain-ranking`. The offerer and the dashboard can therefore refer to the same sites without repeatedly counting the frontier.

| Allocation in a full refill | Share | URLs |
|---|---:|---:|
| Ranks 1–20 | 20% reserved | 600 |
| Ranks 21–100 | 30% reserved | 900 |
| All eligible domains, including the top 100 | 50% shared | 1,500 |

Unused reservations return to the shared pool. This gives productive, high-value domains an opportunity to exceed their recent rate while letting other sites fill idle capacity. The percentages describe offered URLs. The completed response mix still depends on latency, site rules and failures.

### 2.3 Project #163 — Free the crawler to download

A Scrapy worker coordinates downloads on an event loop. CPU-intensive HTML extraction can delay the next download even when network capacity is available. I moved extraction into four parser processes per worker and bounded outstanding parse submissions to eight. Doubling the parser pool from two to four shortened the stored-page replay by 47 seconds with identical output hashes. The trade-off was real. Aggregate sampled memory rose from 601 to 955 MiB and total CPU time increased by 9%.

I then moved JSON serialization and appends into a [writer process](https://github.com/NTU-CSIE5376/WebCrawler/pull/159). It groups up to eight records or 4 MiB, flushes after 50 ms, and allows two batches in flight. Acknowledgments distinguish records submitted from records actually written. The [integrated worker](https://github.com/NTU-CSIE5376/WebCrawler/pull/195) uses a soft pace of 65 request starts/s, a generation-zero garbage collection threshold of 7,000 and five-second feedback. The target of 50 QPS counts successful responses, so the two rates have different meanings.

I also fixed an API memory problem uncovered by the longer trial. A request for one crawler's job inventory enumerated a parent directory with over 802,000 entries. Opening the requested partition directly brought anonymous memory to about 621 MiB ten minutes after deployment. I added a regression test that rejects a parent scan and set the [API memory limit](https://github.com/NTU-CSIE5376/WebCrawler/pull/194) to 12 GiB. During a separate December 20 validation run, anonymous memory peaked at 2.34 GiB and the API recorded zero OOM kills.

### 2.4 Project #171 — Make the database work smaller

Before the November memory fix, the ingestor read a whole folder into `all_recs` before splitting it into transactions. During the memory incident, one worker's input folder could contain 10–15 GiB of JSON. Multiplying that by concurrent workers made host memory depend on the size of the backlog.

I first shipped a [two-pass streaming reader](https://github.com/NTU-CSIE5376/WebCrawler/pull/153). This was the baseline for the December comparison. It handled discoveries before page results, flushed partial batches at folder boundaries and evicted the largest shard buffer under memory pressure. I later increased the [bounded discovery batch](https://github.com/NTU-CSIE5376/WebCrawler/pull/154) to 128,000 input records with a 2 GiB shared input budget per worker. Larger batches combined duplicate links before writing. The input budget excludes working memory such as Python objects and SQL parameters.

![Process memory at three input sizes and Wikipedia request throughput at four AutoThrottle targets](https://raw.githubusercontent.com/wiki/namwoam/WebCrawler/final-report-assets/limits.png)

*Figure 3. Left, the initial [streaming benchmark](https://github.com/NTU-CSIE5376/WebCrawler/pull/153). Right, [four Wikipedia experiments](https://github.com/NTU-CSIE5376/WebCrawler/pull/87) with disjoint samples. Both experiments helped choose limits. Increasing the AutoThrottle target beyond eight produced no additional throughput.*

For #171, I separated the work by what a record means. A **discovery** says that a link points to a URL. Repeated links can be aggregated while preserving counts, the first nonempty anchor and the highest-scoring parent. A **content result** describes a fetch. It carries status, history and counters whose order matters. Each path now has a dedicated worker and SQL implementation, with shared connection and transaction handling.

The router batches whole pages toward **32,768 outlinks**, resolves hosts in columns and writes separate typed Parquet streams. Arrow keeps the columns intact through filtering, aggregation and feature extraction until the SQL driver needs Python rows. Keeping the crawler's JSONL boundary let me change downstream storage independently.

In the [worker 11 production trial](https://github.com/NTU-CSIE5376/WebCrawler/pull/164), three buckets held 3.76 million discoveries and 35,991 content records. Parquet reduced routed storage from **7.97 GiB to 1.85 GiB**, a 77% reduction. The smaller files also reduced the amount of data that workers had to read.

A later [staged aggregation replay](https://github.com/NTU-CSIE5376/WebCrawler/pull/175) reduced aggregation time by 63–66% across 3.96 million discoveries with matching per-shard payloads. That replay used simulated database timing.

### 2.5 Project #171 — Keep independent shards moving

Discovery URLs were already sharded by destination. Splitting the workers alone could not remove database contention. I profiled the lookup, scoring, write, history and commit stages separately, then changed where the database spent time.

- **Fewer locked rows.** The scorer could lock per-domain candidates that the final limit discarded. On shard 218 I found transactions more than four hours old holding 969 and 997 row locks. I changed [candidate claiming](https://github.com/NTU-CSIE5376/WebCrawler/pull/155) to select the final candidates first and lock a bounded batch with `SKIP LOCKED`.
- **Narrower writes.** The discovery path already looked up which URLs existed. I used that result to split inserts from updates and avoided rewriting score columns on ordinary discoveries. In [paired production replays](https://github.com/NTU-CSIE5376/WebCrawler/pull/170), median transaction execution on shard 8 fell from 2.028 to 1.753 seconds for 8,192 URLs. The replay rolled transactions back. For the session-level join setting of 8,192, five matched pairs showed a 32.4% reduction in normalized UPDATE time and a smaller 4.9% reduction through commit.
- **Independent progress.** I first let ready batches bypass busy shards. I then gave each of 256 discovery shards its own ordered pipeline under 16 owners. A shard flushes at 64,000 distinct URLs, under memory pressure or when its ten-minute idle or age timer expires. This differs from the earlier 128,000 raw-record limit. Each owner tracks its slowest shard, and cleanup also waits for content and extraction.

My first two-hour test of the columnar workers and SQL changes showed why concurrency mattered. Discoveries became ready at about **46,223/s** while checkpoints advanced at **39,030/s**. Content kept up at 517/s against 518/s arriving. That gap directed the next round of work toward discovery scheduling and aggregation. The subsequent 97,900/s backlog test measured the redesigned workers with a full input queue. The remaining capacity test is whether they can process 30 minutes of representative live output in 15 minutes, including the slowest owner.

### 2.6 Measuring how well we use the fleet

I added dashboard views for worker throughput, host CPU, memory, disk traffic and free space. I also developed **Top Domains Bandwidth Utilization** to answer a question that fleet QPS cannot answer. When the crawlers are busy, are the sites we value getting enough service?

For a fixed cohort of domains, the hourly metric is

```text
                                  successful responses in the hour
utilization = 100% × ----------------------------------------------------------
                     3,600 × sum of each domain's peak one-minute QPS over 48 h
```

For Figure 1, I froze the December 20 09:00 ranking and used the 48 hours ending December 20 at 13:00 as the peak reference. I combined subdomain counts within each minute before taking the maximum for each site. The reference totals were **103.45 QPS for T20** and **648.63 QPS for T100**. The fleet comparison divides each cohort's eight-hour success count by 28,800 seconds and then by its reference total.

[Hourly fleet and cohort counts](https://raw.githubusercontent.com/wiki/namwoam/WebCrawler/final-report-assets/fleet-comparison.csv) · [Frozen ranking, peak counts and eight-hour totals](https://raw.githubusercontent.com/wiki/namwoam/WebCrawler/final-report-assets/domain-reference.csv)

The dashboard design holds the peak fixed across the displayed 48 hours and uses 1 QPS where a domain has no observations. T20 means the first 20 ranked domains. T100 includes T20. For before-and-after comparisons, the domain list and denominator must be identical. Ranking by observed traffic would reward a scheduler for choosing the sites it already serves.

Each domain can peak at a different minute. The sum of peaks is a reference for comparing how consistently we serve the cohort. It is not a simultaneous capacity guarantee. I kept this historical peak out of the offerer's hard limits so a domain can outperform its previous best.

### 2.7 Database placement

At the start of the semester, our [storage investigation](https://github.com/namwoam/WebCrawler/issues/1) found one host near 90% disk write utilization while the other was below 10%. I [evaluated Cassandra, CockroachDB and YugabyteDB](https://github.com/namwoam/WebCrawler/issues/3). PostgreSQL compatibility made the latter two attractive because we could retain more of the application's SQL and database tooling. My teammates carried out the initial PostgreSQL-to-YugabyteDB migration.

Later, the database used four hosts, but host 2 also handled the crawler's local files. The same disk had to absorb crawler output, routing reads and database traffic. I changed the placement of the main crawler tables from **four hosts to three** so that ordinary URL reads and writes could use hosts 1, 3 and 4. I kept host 2 in the cluster for supporting data. Grouping tables by function also made the placement rule easier to maintain as traffic changed.

| Function | Hosts | What runs there |
|---|---|---|
| Main pipeline · default placement | 1, 3, 4 | URL state, discovery writes, scoring, fetch history and other default-placement tables |
| Support · `crawler_support` | 2 | Seven tables covering sitemap state, daily domain statistics, dropped URLs, golden-parent patrol and daily summaries |
| Master quorum | 2, 3, 4 | Cluster metadata and coordination |

I verified the placement against the running cluster on December 20. All four tablet servers remained members. Both data placements used one replica, so the three masters could maintain a metadata quorum while the loss of a tablet server could still make its data unavailable. This was a change in where disk traffic landed. Its independent effect on throughput needs a comparison with the same workload and database settings.

### 2.8 Distributed crawler prototype

Before the production redesign, I built and tested a separate three-node Kubernetes prototype. The question was whether many workers could coordinate requests to the same site while keeping memory bounded. I used Valkey to track work leases and coordinate site limits across workers. Each worker checked for permission immediately before issuing a request. A durable outbox held excess work once the shared queue reached 100,000 URLs.

I instrumented the prototype with Prometheus, Grafana and Loki. In the [one-million-URL experiment](https://github.com/namwoam/WebCrawler/wiki/Midterm-Report#4-sustained-one-million-url-experiment), 100 Scrapy workers accounted for every submitted URL. There were **504,468 successful URLs and 495,532 failures**, with no worker restarts during the run and no pending URLs or active leases at the final audit.

The experiment exposed a measurement problem. During the same 35-minute portion of the run, I measured **1,280.6 HTTP attempts/s** and **202.0 successful input URLs/s**. Robots requests, redirects, retries and failed downloads all contributed to network activity. This is why I report successful responses for the production fleet and track database progress separately. The prototype used a different workload and never served as the production baseline in Figure 1.

## 3. Project archive

### 3.1 Review map

The two tracking issues link to isolated changes for each review step. The PRs build on one another, so reviewing the full diff against main at every step repeats earlier work.

| Project | Review sequence | Main responsibility |
|---|---|---|
| [#163](https://github.com/NTU-CSIE5376/WebCrawler/issues/163) · Worker | [#142](https://github.com/NTU-CSIE5376/WebCrawler/pull/142) → [#158](https://github.com/NTU-CSIE5376/WebCrawler/pull/158) → [#159](https://github.com/NTU-CSIE5376/WebCrawler/pull/159) → [#160](https://github.com/NTU-CSIE5376/WebCrawler/pull/160) | Parser processes, feedback, bounded output and ingest jobs |
| #163 · Control | [#194](https://github.com/NTU-CSIE5376/WebCrawler/pull/194) → [#195](https://github.com/NTU-CSIE5376/WebCrawler/pull/195) → [#196](https://github.com/NTU-CSIE5376/WebCrawler/pull/196) → [#177](https://github.com/NTU-CSIE5376/WebCrawler/pull/177) | Ranking, API memory fix, pacing, refill decision and parallel reads |
| [#171](https://github.com/NTU-CSIE5376/WebCrawler/issues/171) · Data path | [#169](https://github.com/NTU-CSIE5376/WebCrawler/pull/169) → [#164](https://github.com/NTU-CSIE5376/WebCrawler/pull/164) → [#170](https://github.com/NTU-CSIE5376/WebCrawler/pull/170) | Separate workers, typed Parquet, Arrow and SQL changes |
| #171 · Scheduling | [#174](https://github.com/NTU-CSIE5376/WebCrawler/pull/174) → [#175](https://github.com/NTU-CSIE5376/WebCrawler/pull/175) → [#176](https://github.com/NTU-CSIE5376/WebCrawler/pull/176) | Nonblocking writes, staged aggregation and dedicated shard pipelines |
| #171 · Integration | [#197](https://github.com/NTU-CSIE5376/WebCrawler/pull/197) → [#172](https://github.com/NTU-CSIE5376/WebCrawler/pull/172) → [#200](https://github.com/NTU-CSIE5376/WebCrawler/pull/200) | Page batching, folder readiness and handling exhausted retries |

The December 19 trial predates the rebased PR stack. A separate December 20 validation run combined [frontend revision 50b1fe6](https://github.com/namwoam/WebCrawler/commit/50b1fe6ff7c0d0316a2faea456a82c752eceb013) and [backend revision ca5bcc1](https://github.com/namwoam/WebCrawler/commit/ca5bcc1a14c48c8a40947f7aa55428bbf17a457e). The follow-up in #200 came **after** that run. The legacy input retirement and early admission release experiments were outside the benchmark configuration.

### 3.2 Ten merged contributions

I merged nine PRs in WebCrawler and one in WebSearchEngine. These changes gave the team a usable API, improvements to the existing production pipeline and measurements that informed #163 and #171.

| Merged PR | What I changed | Why it mattered |
|---|---|---|
| [WebCrawler #84](https://github.com/NTU-CSIE5376/WebCrawler/pull/84) | Built the on-demand crawl API, migrated it to FastAPI and Uvicorn, and added automated tests. | Clients can submit up to 10,000 URLs, track progress, cancel jobs and download results. Jobs expire after 14 days by default. The redesign reuses this interface. |
| [#87](https://github.com/NTU-CSIE5376/WebCrawler/pull/87) | Centralized site policy in YAML and shared limits between scheduled and manual work. | Operators can tune a site independently. A rate-limit response pauses the affected site while other downloads continue. |
| [#124](https://github.com/NTU-CSIE5376/WebCrawler/pull/124) | Grouped records by shard before batching and retried connection failures during transaction execution. | Workers can recover from a disconnect before commit without automatically replaying an uncertain commit. |
| [#130](https://github.com/NTU-CSIE5376/WebCrawler/pull/130) | Enforced domain exclusions and tuned ESPN and Yahoo request policies. | Reduced work on excluded sites and tested useful article retrieval alongside request rates. |
| [#133](https://github.com/NTU-CSIE5376/WebCrawler/pull/133) | Shortened candidate searches and published each domain batch as soon as it was ready. | The replay returned the same ordered candidates on all 16 shards with 97% less total selection time. |
| [#147](https://github.com/NTU-CSIE5376/WebCrawler/pull/147) | Batched parent-score queries and cached routing decisions per router. | Router 7 processed 104.99 input records/s versus 50.55 in the baseline windows. |
| [#153](https://github.com/NTU-CSIE5376/WebCrawler/pull/153) | Replaced whole-folder buffering with bounded streaming and added container memory limits. | On 400,000 input records, peak process memory fell from 901 to 137 MiB in the replay. |
| [#154](https://github.com/NTU-CSIE5376/WebCrawler/pull/154) | Increased bounded discovery batches and separated the record and memory limits. | More repeated links could be combined before each database write while the reader retained a finite budget. |
| [#155](https://github.com/NTU-CSIE5376/WebCrawler/pull/155) | Selected the final scoring candidates before locking them and bounded the statement duration. | The scorer stopped holding locks on candidates it would discard, reducing one source of interference with ingestion. |
| [WebSearchEngine #46](https://github.com/NTU-CSIE5376/WebSearchEngine/pull/46) | Moved exact crawler counts into YugabyteDB's storage layer. | On shard 62 the hourly query returned identical totals in 4.02 seconds versus 12.99 seconds. |

The [weekly reports](https://github.com/namwoam/WebCrawler/wiki/Weekly-Report) and [midterm report](https://github.com/namwoam/WebCrawler/wiki/Midterm-Report) document the earlier experiments. For the December trials, I built health checks, queue preservation and rollback around the two PR stacks. After checking consumer progress, I removed 3,063 processed folders from prior runs without deleting unconsumed folders.

The [system architecture](https://github.com/NTU-CSIE5376/WebCrawler/blob/1f40acf7a7d8fe7274cc6c3f6a73f481b4174593/docs/01-system-architecture.md), [file contracts](https://github.com/NTU-CSIE5376/WebCrawler/blob/1f40acf7a7d8fe7274cc6c3f6a73f481b4174593/docs/03-data-flow-and-ipc.md), [database schema](https://github.com/NTU-CSIE5376/WebCrawler/blob/1f40acf7a7d8fe7274cc6c3f6a73f481b4174593/docs/04-sql-schema-design.md) and [monitoring guide](https://github.com/NTU-CSIE5376/WebCrawler/blob/1f40acf7a7d8fe7274cc6c3f6a73f481b4174593/docs/07-grafana-loki-observability.md) document the baseline. The [split ingestion guide](https://github.com/namwoam/WebCrawler/blob/d9044c89ff38e34104c76d9c0724259adfacd24c/docs/18-split-ingestion.md) covers checkpoint ownership, migration and failure handling for the proposed backend.

### 3.3 Fleet trials and recovery

**Window selection.** The legacy crawlers returned at 04:48 on December 20. The last complete dashboard hour available at analysis time ended at 13:00. I used every complete hour between those boundaries and compared the same hours on December 19. The trial controller recorded all 16 workers in each of the 480 minute samples. Its independent count averaged 712.05 QPS, within 0.05 QPS of the dashboard calculation with a 30-second difference in window alignment.

**Hourly results.** The redesigned fleet completed more successful requests in every matched hour, both overall and in each priority group. Even its slowest hour averaged 681.1 QPS, above the highest legacy hour at 471.3 QPS. Hourly averages cannot establish a 30-second minimum.

| Taipei time | Fleet legacy | Fleet redesign | T20 legacy | T20 redesign | T100 legacy | T100 redesign |
|---|---:|---:|---:|---:|---:|---:|
| 05:00–06:00 | 439.0 | 733.7 | 4.04 | 27.73 | 18.93 | 128.54 |
| 06:00–07:00 | 461.0 | 730.1 | 4.94 | 26.28 | 22.03 | 121.34 |
| 07:00–08:00 | 466.8 | 719.5 | 4.97 | 26.02 | 22.26 | 124.27 |
| 08:00–09:00 | 464.7 | 719.3 | 5.00 | 26.47 | 22.56 | 125.47 |
| 09:00–10:00 | 470.6 | 720.3 | 5.16 | 27.22 | 22.81 | 129.64 |
| 10:00–11:00 | 466.9 | 704.5 | 5.15 | 26.84 | 22.73 | 135.78 |
| 11:00–12:00 | 469.1 | 687.5 | 5.22 | 28.31 | 22.86 | 142.75 |
| 12:00–13:00 | 471.3 | 681.1 | 4.93 | 29.54 | 22.69 | 146.92 |
| **Eight-hour mean** | **463.7** | **712.0** | **4.93** | **27.30** | **22.11** | **131.84** |

All rates are successful responses per second. The [hourly counts](https://raw.githubusercontent.com/wiki/namwoam/WebCrawler/final-report-assets/fleet-comparison.csv) also cover the rest of the December 19 trial. Across all 16 complete hours from 05:00 to 21:00, including the API disruption, the fleet averaged 617.5 QPS. The matched comparison ends at 13:00 because the corresponding later hours were unavailable on December 20.

**Rollout follow-up.** A separate December 20 validation stopped after 54 minutes when two database deadlocks caused workers to exit. The legacy frontend returned before the eight-hour baseline began. Some trial consumers remained active, so the comparison measures crawler throughput and cannot establish an isolated ingestion speedup. Two owners’ checkpoints still needed reconciliation at the last inspection.

[PR #200](https://github.com/NTU-CSIE5376/WebCrawler/pull/200) adds logging and skips confirmed transaction aborts after three attempts. It was outside both comparison windows. Skipped records can be lost once checkpoints advance, so future runs must report skipped rows alongside successful writes.

## 4. Potential projects

### 4.1 Make recovery safe before the next rollout

Give each pipeline run exclusive ownership of its input range across container restarts. Test a restart during a database write, during handoff and during rollback. Record skipped batches in a durable recovery queue with enough information to replay them safely. The acceptance test should account for every input as committed, intentionally filtered, or pending recovery.

### 4.2 Establish sustainable capacity and cost

Repeat the 12-hour trial after reconciling the checkpoints. Compare both pipelines on identical captured input and the same database placement. Report successful responses, persisted pages, distinct discoveries, skipped writes, CPU time and storage bytes per million records. Test the two-times ingestion target with an existing backlog and time the last owner to finish. This separates spare capacity from time spent waiting for the crawler.

### 4.3 Connect scheduling decisions to search value

Run the refill strategies against a frozen domain cohort, with the same site policies and utilization denominator. Track T20 and T100 utilization alongside fresh pages admitted to the index. A useful next experiment would measure how often the additional high-priority pages later appear in the evaluation set. That would connect the infrastructure work to the scorer and indexing teams' objectives.

## 5. Reflection

The eight-hour comparison changed how I judge a scheduler. The fleet completed 7.15 million more successful requests, but the most useful finding was where those requests went. The top 100 domains accounted for 3.16 million of the additional responses. Holding the domain list and peak rates fixed let me see that the fleet served priority sites more consistently across all eight hours, even as overall throughput eased toward midday.

I also changed how I approach optimization. I spent time building a more sophisticated scheduler before I could reliably distinguish a worker waiting for URLs from one waiting for permission to download them. The simpler refill decision became possible once I improved the feedback. The same lesson applied to ingestion. Separating discovery and content exposed which work was behind, and measuring through commit showed how much of a faster SQL statement actually reached the end of the transaction.

Finally, I learned to treat recovery as part of the experiment. An early version of my success criterion was that every checkpoint reached the cutoff. A worker can do that while skipping failed writes. I would now ask for a record of what the system persisted, what it skipped and what remains recoverable before calling a migration complete.

## 6. Feedback

**For the course.** A shared benchmark dataset and a deployment calendar would make cross-team experiments easier to interpret. A common set of counters for successful downloads, persisted pages, indexed documents and skipped records would let teams trace the effect of one change across the entire search engine.

**For the next team.** Start with one real page. Follow its request, the file it produces, the URLs it discovers and the database rows that change. Then restart a worker halfway through and follow the same page again. That exercise reveals where to put the first measurements and which state the system must preserve.
