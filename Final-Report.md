# Final Report — Crawler Infrastructure: From URL Selection to Durable Ingestion

**梁安哲 (An-Che Liang) · R14725077 · NTU CSIE 5376 · Fall 2026**

## 1. Business impact

**The fleet could deliver 68.52 million successful HTTP responses per day.** In the final eight-hour production run, all 16 crawlers reported every minute and completed **22,841,501 successful requests** at **793.1 QPS**, or **99.1%** of the 800 QPS fleet target. Sustaining that rate for 24 hours would yield 22,841,501 × 3 = **68,524,503 responses**. This projection assumes similar traffic and uninterrupted operation. It includes repeat visits and excludes manual fetches. The number of unique pages added to the index requires a separate measurement.

In an earlier comparison over eight matched hours, the 16-crawler fleet achieved **1.54× the legacy throughput** with the redesign. The largest gains were on the sites we prioritized. Successful response rates rose to **5.54×** the baseline for the top 20 domains and **5.96×** for the top 100.

I led two connected projects. [#163](https://github.com/NTU-CSIE5376/WebCrawler/issues/163) changed how the fleet selects, schedules and processes requests. [#171](https://github.com/NTU-CSIE5376/WebCrawler/issues/171) redesigned how the resulting pages and links reach the database. Both projects have run on production traffic and are awaiting merge.

### 1.1 Fleet throughput and top-domain utilization

The matched morning comparison below measures the performance gain over legacy. The [final evening run](#33-fleet-trials-and-recovery) supplies the daily volume estimate. The two experiments covered different hours and used different revisions.

![Comparison of fleet throughput and top-domain utilization across two eight-hour windows](https://raw.githubusercontent.com/wiki/namwoam/WebCrawler/final-report-assets/fleet.png)

*Figure 1. The same 16-worker fleet ran the redesign on December 19 and the legacy pipeline on December 20, from 05:00 to 13:00 Taipei time (UTC+8) on each day. The comparison uses successful HTTP responses from scheduled crawling. Manual fetches are excluded.*

| Scope | Legacy QPS | Redesign QPS | Throughput gain | Legacy utilization | Redesign utilization | Utilization gain |
|---|---:|---:|---:|---:|---:|---:|
| All domains | 463.7 | 712.0 | **1.54×** | — | — | — |
| Top 20 (T20) | 4.93 | 27.30 | **5.54×** | 4.76% | 26.39% | **5.54×** |
| Top 100 (T100) | 22.11 | 131.84 | **5.96×** | 3.41% | 20.33% | **5.96×** |

The fleet completed **20.51 million** successful requests during the trial versus **13.35 million** on legacy. Of the 7.15 million additional responses, **3.16 million came from T100**. Those sites accounted for 44% of the difference. T100 includes T20, so their gains overlap.

For both windows I used the same 100 domains ranked by stored URL count and the same 48-hour peak rates. Utilization measures how much of that observed capacity the fleet used on average. Each multiplier compares the redesign with legacy using the unrounded counts. With the same peak rates in both windows, utilization and throughput increase by the same factor. [Section 2.7](#27-measuring-how-well-we-use-the-fleet) explains the calculation.

**Scope of the comparison.** These were the first eight complete morning hours shared by both deployments after the December 20 rollback. Matching clock hours reduces time-of-day differences. Site response times, available URLs and database load could still vary between days. The comparison measures the deployed systems together and cannot isolate the effect of one PR. Successful responses can include repeat visits and do not directly measure new indexed pages.

### 1.2 Can ingestion keep up?

One fetched page can produce hundreds of outgoing links. A faster crawler only helps the rest of the search engine if ingestion can keep URL state current and release processed files.

In an earlier [six-hour integration test](https://github.com/NTU-CSIE5376/WebCrawler/issues/171), the backend checkpointed **632.17 million discoveries and 4.83 million content records**. All 256 discovery shards and 16 content workers reached the final checkpoint 5 minutes 29 seconds after cutoff. In a separate [fixed-backlog test](https://github.com/NTU-CSIE5376/WebCrawler/pull/176), they processed **97,900 discovery inputs/s** with real database writes. That test started with routed data and excluded routing time.

**Final run and rollout.** Ingestion typically trailed by two eligible 10-minute buckets. All 16 owners finished draining and the controller restored the legacy pipeline about 33 minutes after cutoff. No ingestion batch errors appeared in the trial logs. I recommend keeping the rollback path available until we can account for every input even when a database transaction fails.

### 1.3 Other work delivered this semester

Alongside the two redesigns, I shipped [ten merged changes](#32-ten-merged-contributions) across the crawler and search engine. I also [moved the main database workload off the crawler host](#28-database-placement) to reduce competition for disk access.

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

#### How the predictive planner worked

I first tried to answer two questions in one optimization problem. How many URLs should the offerer send now, and which domains would turn those URLs into the most valuable successful responses? In [PR #161](https://github.com/NTU-CSIE5376/WebCrawler/pull/161), I used a mixed-integer program (MIP) to choose whole numbers of URLs for each domain over three one-minute steps. The offerer sent only the first step, then recalculated the plan from fresh crawler feedback. This rolling approach is called model predictive control (MPC).

The distinction between **unfinished** and **runnable** work mattered. Consider a site with 1,800 unfinished URLs and an estimated rate of six successful responses per second. At that rate, the site could contribute at most 360 responses in the next minute. A crawler targeting 50 QPS needs 3,000 responses in that minute. Even with a long queue on this site, the other domains would have to supply at least 2,640 responses.

##### MIP formulation for one crawler

The [queue-aware planner in #161](https://github.com/namwoam/WebCrawler/blob/5745ac4576891a8a5192fc33a42c721418a05a13/containers/scheduler_control/offerer/latency_allocation.py) used three 60-second steps, indexed by $t=0,1,2$. Each domain $i$ had its own forecast. At 50 QPS, the soft target was $T=3{,}000$ successful responses per step. The solver could exceed it.

| Symbol | Meaning in one planning cycle |
|---|---|
| $x_{it}$ | Nonnegative integer number of new URLs to offer |
| $p_{it}, r_{it}$ | Unfinished and runnable inventory carried into the step |
| $q_{it}, a_{it}$ | Total and runnable inventory after adding offers and releasing site-delayed work |
| $s_{it}, c_i$ | Forecast completions and the site's estimated service capacity per step |
| $F_i, v_i$ | Eligible URLs and the normalized value assigned to each offer for this domain |
| $X_t, C$ | Total new offers and the crawler's estimated capacity per step |

**Queue dynamics.** I initialized the queues from unfinished API jobs and crawler feedback, then advanced them through the estimated publication delay with no new offers. For each subsequent minute, the site could release up to $c_i$ more URLs into the runnable queue. I allowed fractional forecasts because they represent expected counts.

```math
\begin{aligned}
q_{it} &= p_{it}+x_{it} \\
a_{it} &= \min(q_{it},\,r_{it}+c_i) \\
0 \le s_{it} &\le \min(a_{it},\,c_i), \qquad \sum_i s_{it} \le C \\
p_{i,t+1} &= q_{it}-s_{it} \\
r_{i,t+1} &= a_{it}-s_{it}
\end{aligned}
```

The model estimated $c_i$ from successful responses, using inventory drain or parallelism divided by latency when outcome feedback was absent. The crawler-wide bound $C$ was the larger of the target and the sum of observed successful rates converted to one minute. A binary variable selected the smaller branch in the equation for $a_{it}$. This kept the solver from hiding runnable work to avoid a queue penalty.

**Hard limits.** Let $O$ be outstanding URLs outside the candidate set, $A$ the number of domains already active, and $N$ the set of inactive candidates. A binary variable $z_i$ reserves one domain slot if the plan activates an inactive site.

```math
\begin{aligned}
X_t &= \sum_i x_{it} \le 50{,}000, \qquad O+\sum_i q_{it} \le 100{,}000 \\
\sum_t x_{it} &\le F_i && (i\notin N) \\
\sum_t x_{it} &\le F_i z_i && (i\in N) \\
\sum_{i\in N} z_i &\le \max(0,200-A), \qquad z_i\in\{0,1\}
\end{aligned}
```

The first refill also had to fit the outstanding headroom measured before publication. This prevented the offerer from spending capacity that the model expected to become free later.

**Objective.** The planner rewarded valuable offers and extra completions, then charged for excess inventory and sudden changes in refill size. The historical planner used a candidate's URL score when available and its domain score otherwise. It scaled that value relative to the best candidate, giving $v_i=0.2+0.8\,(\text{score}_i/\text{score}_{\max})$. A fresh zero-success observation set both value and buffer to zero.

```math
\max \sum_{t=0}^{2} 0.85^t
\left[
\sum_i v_i x_{it} + G_t
- 1.25\sum_i E_{it} - 2R_t
- 0.2\lvert X_t-X_{t-1}\rvert
\right]
```

For a baseline with no new offers, let $S_t^0$ denote completions and $L_t$ the runnable queue allowance. Let $B_{it}$ be the site's queue allowance and $[u]_+=\max(0,u)$.

```math
\begin{aligned}
G_t &= \min(T,\sum_i s_{it})-\min(T,S_t^0) \\
E_{it} &= [q_{it}-B_{it}]_+ \\
R_t &= \left[\sum_i r_{i,t+1}-L_t\right]_+
\end{aligned}
```

- $G_t$ is the gain in forecast completions relative to a plan with no new offers. Both counts are capped at $T$ before subtraction. Extra completions beyond 3,000 earn no further completion reward.
- $E_{it}$ counts queued URLs above the larger of the site's buffer and its projected pre-existing backlog. The buffer covered two steps, or one for a site whose waiting work was entirely site-limited, with an eight-URL minimum for probes except at a measured zero rate.
- $R_t$ counts runnable URLs left after service above the larger of the no-offer runnable backlog and one target minute of work adjusted for outside queues.
- $X_{-1}$ is the previous refill size. The discount gives earlier steps more weight. The solver used linear bounds for capped rewards, positive excesses and absolute differences.

##### How MPC applied the plan

The MIP chose a schedule. MPC determined when to replace it. For example, a plan of 2,500, 1,800 and 2,100 URLs authorized only the first 2,500. The offerer discarded the other two decisions when fresh feedback arrived.

```text
Every planning cycle for one crawler:
    Read unfinished jobs, runnable queues and eligible URLs
    Forecast service and advance queues through publication delay
    plan = greedy_schedule(three steps)
    candidate = solve_MIP(three steps, time_limit=15 seconds, gap=1%)
    If candidate exists and passes a replay of the queue constraints:
        If score(candidate) >= score(plan):
            plan = candidate
    Claim and publish only plan[0]
    Start the next cycle on the 60-second cadence, after this cycle finishes
```

A time-limited solution could qualify. Both the greedy schedule and the MIP relied on the same forecast, so switching to greedy could handle a solver timeout but could not correct a biased service estimate.

#### Why I replaced the MIP

In an [early production trial](https://github.com/NTU-CSIE5376/WebCrawler/pull/161), tens of thousands of URLs remained pending while the fleet alternated between large refills and very little new work.

| Consecutive five-minute window | URLs offered per second | HTTP completions per second |
|---|---:|---:|
| First | 1,112 | 344 |
| Second | 74 | 338 |
| Third | 472 | 511 |

The offer rate fell by 93% between the first two windows, while completions barely changed. The fleet was still processing earlier offers. These measurements exposed two weaknesses in the control loop.

- **The planner influenced its own forecast.** When I sent a domain too little work, its observed QPS could fall even if the site had spare capacity. Using that low rate to limit predicted completions made additional URLs look less valuable in the next plan. A solver could optimize that forecast correctly and still leave the site undersupplied.
- **Feedback arrived after the workload had changed.** Selecting, claiming and publishing URLs took time. A large refill could leave a long queue of site-delayed requests. The next plan could cut offers while the crawler was running out of immediately useful work elsewhere.

I later separated runnable work from site-delayed work and accounted for publication delay. In a local replay with a simulated crawler, the revised planner reduced the number of 30-second windows below 30 QPS from **30 of 90 to zero**. That replay did not establish the same result on production traffic. The trial also did not isolate solver timeouts as the cause of the swings.

#### The refill decision used in the final run

I replaced the predictive planner with a [binary refill decision](https://github.com/NTU-CSIE5376/WebCrawler/pull/196). The offerer first decides whether the worker needs more usable work. If it does, the offerer uses domain forecasts and ranking to divide one refill. A forecast error can still affect which sites receive URLs, but the worker no longer needs a three-minute plan before it can refill.

##### Binary refill pseudocode

The [gate and allocator](https://github.com/namwoam/WebCrawler/blob/50b1fe6ff7c0d0316a2faea456a82c752eceb013/containers/scheduler_control/offerer/refill_control.py) answer two separate questions. **Should we send work?** Then, if the gate opens, **how much should each site receive?** The [offerer service](https://github.com/namwoam/WebCrawler/blob/50b1fe6ff7c0d0316a2faea456a82c752eceb013/containers/scheduler_control/offerer/service.py) uses three time scales.

| Setting | Final run | Purpose |
|---|---:|---|
| Pause after each decision | 5 seconds | Check again after a short wait |
| Refill interval used for sizing | 60 seconds | Offer up to 50 × 60 = 3,000 URLs per decision |
| Inventory coverage | 200 seconds | Estimate how much site-delayed work can run within 10,000 ÷ 50 seconds |

**Step 1. Count usable work.** URLs waiting for shared downloader or processing capacity count toward inventory. A site-delayed URL counts only to the extent that the site is expected to serve it within the coverage window.

```text
function should_refill(queue, feedback, now):
    if queue is missing and this offerer has already published: return NO
    if target_qps == 0 or queue.processing_saturated: return NO

    horizon = 10,000 / target_qps
    usable = queue.ready + queue.downloader_blocked
             + queue.processing_blocked + queue.active_downloads

    for each site in feedback:
        waiting = site.site_blocked
        if waiting == 0 or site.success_qps == 0: continue
        rate = max(site.success_qps or 0, site.active_success_qps or 0)
        cooling = min(waiting, site.unavailable_urls)
        delay = max(0, site.unavailable_until - now)
        usable += min(waiting - cooling, rate × horizon)
        usable += min(cooling, rate × max(0, horizon - delay))

    return YES if usable < 10,000 else NO
```

For example, assume 8,500 usable URLs and 1,800 more waiting on one site at 6 QPS with no cooldown. The gate counts only 1,200 of the delayed URLs over 200 seconds. That gives **9,700 usable URLs**, so the gate opens even though the raw count is 10,300. The 10,000 threshold decides when to act. It does not cap the refill at the 300-URL gap.

**Step 2. Size and distribute one refill.** Once the gate opens, the offerer reads current inventory and estimates how much work will remain when new jobs arrive. It uses two kinds of probes. A **cold-start probe** gives a site without a usable rate estimate up to eight URLs. **Capacity exploration** lets a ranked site with observed successes receive more than its forecast deficit. A measured zero-success rate suppresses both.

```text
function refill_once(crawler):
    feedback, queue = read_crawler_feedback(crawler)
    if should_refill(queue, feedback, now) == NO: return

    pending, outstanding = read_unfinished_jobs(crawler)
    budget = min(50,000, 100,000 - outstanding, ceil(target_qps × 60))
    if budget <= 0: return
    initial_budget = budget
    slots = max(0, 200 - count_domains_with_pending_work(pending))
    ranks = read_domain_ranking()
    candidates, available = read_eligible_domains_and_url_counts(crawler)
    horizon = 10,000 / target_qps
    delay = estimated_publication_seconds
    coverage = 60 + min(60, delay)
    demand = empty ordered map
    exploratory = empty set
    claims = map with default value 0

    # Estimate demand and identify sites that can test a higher rate.
    for each distinct positive-score domain d in candidates by descending score:
        f = forecast(d, feedback, pending, now + delay + horizon)
        if f.unavailable or f.success_qps == 0: continue
        remaining = ceil(max(0, pending[d] - delay × f.rate))
        wanted = ceil(f.rate × coverage) if f.rate > 0 else 8
        if remaining >= wanted or available[d] <= 0: continue
        demand[d] = wanted - remaining

        q = feedback[d].queue       # Missing queue counts default to zero.
        site_limited = q.site_blocked > 0 and
                       q.ready + q.downloader_blocked + q.processing_blocked == 0
        if f.success_qps is known and f.success_qps > 0 and not site_limited:
            exploratory.add(d)

    # Both rounds draw from the same budget and inventory.
    function give(d, requested):
        amount = min(requested, budget, available[d] - claims[d])
        if amount <= 0: return 0
        if pending[d] == 0 and claims[d] == 0:
            if slots == 0: return 0
            slots -= 1
        claims[d] += amount
        budget -= amount
        return amount

    # Reserved rounds can exceed demand[d] to test spare capacity.
    for first, last, fraction in [(1, 20, 0.20), (21, 100, 0.30)]:
        quota = floor(initial_budget × fraction)
        eligible = domains in exploratory ranked first through last, in rank order
        while quota > 0 and eligible is not empty:
            share = ceil(quota / count(eligible))
            again = empty list
            for d in eligible:
                added = give(d, min(share, quota))
                quota -= added
                if added > 0 and claims[d] < available[d]:
                    again.append(d)
            eligible = again

    # Unspent reservations remain in budget. Only fill unmet demand here.
    for d in demand, highest domain score first:
        if budget == 0: break
        give(d, max(0, demand[d] - claims[d]))

    Claim claims[d] URLs per domain in descending URL score order
    Publish the claimed URLs through the persistent outbox

Repeat refill_once for this crawler, waiting 5 seconds after each call
```

I queried eligible inventory with [four independent database sessions](https://github.com/NTU-CSIE5376/WebCrawler/pull/177). The outbox supports submission retries. A crash between the database claim and the outbox write remains a recovery gap.

**Giving important domains room to grow.** Every six hours, the ranking publisher selects policy-allowed, eligible domains with score 0.95. It orders them by total stored URL count across all statuses, with domain ID breaking ties. The API exposes the same ranking at `/v1/domain-ranking`. The offerer and the dashboard can therefore refer to the same sites without repeatedly counting the frontier.

| Allocation in a full refill | Share | URLs |
|---|---:|---:|
| Ranks 1–20 | 20% reserved | 600 |
| Ranks 21–100 | 30% reserved | 900 |
| All eligible domains, including the top 100 | 50% shared | 1,500 |

##### Worked example — one crawler, six domains, 3,000 URLs

This example uses illustrative inputs that I checked against the [refill allocator used in the final trial](https://github.com/namwoam/WebCrawler/blob/50b1fe6ff7c0d0316a2faea456a82c752eceb013/containers/scheduler_control/offerer/refill_control.py). Sites A and B are in T20. C and D are in T100 but outside T20. E and F are outside T100. All six already have active jobs, so none needs a new domain slot.

**1. Decide whether to refill.** The crawler reports 300 ready URLs, no other outstanding work and no processing saturation. With no site delays or cooldowns, all 300 count as usable. The gate opens because 300 is below 10,000. At 50 QPS, the offerer budgets one minute of work. The smallest of 3,000 URLs, the 50,000 refill limit and the 99,700 remaining outstanding slots is **3,000 URLs**.

**2. Calculate the forecast deficit.** Assume zero publication delay. For each domain, multiply its forecast QPS by 60 and subtract its pending URLs. The last column counts URLs the database can supply now. A highly ranked domain can have many stored URLs but few eligible for this refill.

| Site | Rank | Score | Forecast QPS | Wanted for 60 s | Pending | Deficit | Eligible URLs |
|---|---:|---:|---:|---:|---:|---:|---:|
| A | 4 | 0.95 | 1 | 60 | 50 | 10 | 100 |
| B | 12 | 0.95 | 12 | 720 | 20 | 700 | 1,000 |
| C | 35 | 0.95 | 5 | 300 | 60 | 240 | 350 |
| D | 72 | 0.95 | 9 | 540 | 40 | 500 | 400 |
| E | Outside T100 | 0.90 | 15 | 900 | 100 | 800 | 1,000 |
| F | Outside T100 | 0.80 | 12 | 720 | 30 | 690 | 1,000 |

All six sites have a positive deficit and a history of successful responses. None is waiting entirely on site limits. Only A–D qualify for reserved shares because of their ranks.

**3. Split the T20 reservation.** A and B each get a first share of 600 ÷ 2 = 300. A has only 100 eligible URLs, so B receives the unused 200 as well. A gets **100** and B gets **500**.

A illustrates why the offerer reserves capacity. Its forecast calls for only 10 more URLs, but the reservation lets it receive 100. With 150 URLs now pending, the crawler can test whether A can sustain more than 1 QPS. If A had started with 60 pending URLs, its deficit would have been zero and it would have skipped exploration.

**4. Split the reservation for ranks 21–100.** C and D each get a first share of 900 ÷ 2 = 450. C can supply only **350** eligible URLs and D only **400**. Neither can use the remaining 150, so the shared budget grows from 1,500 to **1,650**.

**5. Fill unmet demand in domain-score order.** The reserved rounds explore how much extra work priority sites can handle. The shared round then fills forecast demand. For each site, the offerer calculates `unmet = max(0, forecast deficit − reserved allocation)`. A surplus at one site cannot satisfy another site's deficit.

| Site | Forecast deficit | Exploration (reserved) | Unmet after exploration | Exploitation (shared) | New URLs offered | Pending after refill |
|---|---:|---:|---:|---:|---:|---:|
| A | 10 | 100 | 0 | 0 | **100** | 150 |
| B | 700 | 500 | 200 | 200 | **700** | 720 |
| C | 240 | 350 | 0 | 0 | **350** | 410 |
| D | 500 | 400 | 100 | 0 | **400** | 440 |
| E | 800 | 0 | 800 | 800 | **800** | 900 |
| F | 690 | 0 | 690 | 650 | **650** | 680 |
| **Total** | **2,940** | **1,350** | **1,790** | **1,650** | **3,000** | **3,300** |

Of the 1,350 reserved URLs, **200 go beyond forecast demand**. A receives 90 extra and C receives 110 extra. That leaves 1,790 URLs of unmet demand across the other four sites, with 1,650 URLs left to allocate.

The offerer visits sites in descending domain-score order, breaking ties by ascending domain ID. Assume the IDs follow alphabetical order here.

- B receives another 200, leaving 1,450 shared URLs.
- D still needs 100 URLs but has exhausted its eligible inventory. Even a larger budget would not help D in this refill.
- E outranks F and receives all 800 URLs it needs, leaving 650.
- F needs 690 and receives the last 650. It has eligible URLs available, but the budget runs out 40 URLs short.

**Why the order matters.** The 3,000-URL budget exceeds the total forecast deficit by 60. By spending 200 URLs on exploration above forecast demand first, the offerer leaves **140 URLs of demand unmet**. If it filled known demand first, it could cover F’s remaining 40 URLs and still have 160 URLs for exploration. D’s inventory shortage would remain.

**6. Claim, publish and check again.** The offerer selects the highest-scoring eligible URLs within each domain and submits them as ingest jobs. The table assumes all claims succeed and no downloads finish during publication. After five seconds, the offerer checks fresh feedback. A and C received room to explore higher rates, B used both rounds, and E and F competed for shared work. The crawler still enforces site limits, so the final response mix can differ from the allocation.

### 2.3 Project #163 — Free the crawler to download

#### Why the crawler uses an event loop

Most of a download is spent waiting for a remote server. Each of our 16 Python crawler processes runs its own **event loop**, managed by Twisted’s *reactor* for Scrapy. The loop waits for events such as a socket becoming readable or a timer expiring. It then runs a short function, called a **callback**, to handle each event. While one site is sending a page, the same thread can start a request to another site or handle a response that has already arrived. This lets each worker manage up to 120 concurrent requests in the final trial without dedicating a thread to every request.

**Expected behavior.** When a response arrives, the worker should quickly pass the page to a parser and return to the loop. As soon as capacity and site policy allow, it can start another download. A slow response from one site should leave the worker free to make progress on other sites.

**What can go wrong.** The loop runs one callback at a time on its main thread. If that thread is busy for 100 ms, the operating system can still receive data, but the crawler has to wait to act on it. The example below shows two sites responding at exactly the same times in both cases.

![Two responses arrive at 20 and 40 ms. With the event loop busy, their callbacks begin at 100 and 105 ms.](https://raw.githubusercontent.com/wiki/namwoam/WebCrawler/final-report-assets/event-loop.png)

*Figure 3. Illustrative timing with five milliseconds per callback. Site A waits 80 ms. Site B waits 60 ms for the loop to resume and another 5 ms for A’s callback to finish. The production probe below measures timer delays, not network arrival times.*

Repeated pauses can produce a dip followed by a burst. While the loop is busy, it records fewer completions and starts fewer replacement requests. When it resumes, it can process several waiting responses in quick succession. The burst can make the average look healthy while individual 30-second windows still fall below our target.

#### Keeping the main thread available

I moved CPU-intensive HTML extraction into four parser processes per worker and bounded outstanding parse submissions to eight. Doubling the parser pool from two to four shortened the stored-page replay by 47 seconds with identical output hashes. The trade-off was real. Aggregate sampled memory rose from 601 to 955 MiB and total CPU time increased by 9%.

I then moved JSON serialization and appends into a [writer process](https://github.com/NTU-CSIE5376/WebCrawler/pull/159). It groups up to eight records or 4 MiB, flushes after 50 ms, and allows two batches in flight. When a parser or writer finishes, it schedules a short callback on the event loop. The worker can continue downloading while those processes work. The queue limits also keep a slow parser or writer from consuming unbounded memory.

#### Testing CPU contention

**Did ingestion compete with the crawler for CPU?** I raised the crawler container's CPU scheduling priority on the shared production host. This gave it a larger share of CPU time when several services were ready to run. I compared the 16 legacy crawlers for 30 minutes before and after the change on December 8.

| CPU priority | Successful responses/s across the fleet | 30-second worker windows below 30 QPS |
|---|---:|---:|
| Before the change | 472.1 | 476 of 960 |
| Higher priority | 460.6 | 535 of 960 |

Higher priority did not improve throughput in this test. After the change, the median time a crawler main thread spent waiting for CPU was **1 ms per 15-second sample**. The container recorded no CPU throttling in those samples. The two windows used live traffic, so the difference cannot establish that raising priority caused the decline. The low wait time did give me a reason to look at what occupied the event loop while it had the CPU.

**Would moving ingestion to another host help?** I kept the crawlers on Host 2 and moved routing and ingestion to Host 3 for a two-hour production test on December 14. A sender on Host 2 transferred crawl results to an ingestion API on Host 3 before routing. This separated the two workloads so that bursts of ingestion work would no longer compete directly with the crawlers for CPU on Host 2.

The split did not resolve the throughput swings. Fleet throughput averaged **417.8 QPS**, with ten-minute averages ranging from **386.7 to 462.7 QPS**. Crawler 8 was nearly idle during the test, which limits how much of the result we can attribute to placement. With no demonstrated throughput benefit to justify another service and a network transfer, I rolled back the split and removed the transfer API from the design.

#### Reducing long pauses in the crawler event loop

**What I observed.** Moving ingestion off the crawler host did little to stabilize downloads. Even with parsing and JSON output running in separate processes, a worker could still fall below 30 successful responses per second for a full 30-second window. I wanted to know whether Scrapy was getting enough opportunities to start downloads and handle completed requests.

**How I measured a pause.** Each time a timer callback ran, it asked Twisted to call it again 20 ms later. I measured the gap between consecutive calls with a monotonic clock and subtracted 20 ms. A 120 ms gap produced one observation of 100 ms of delay. This measures how late the loop ran Python code. It cannot tell when a network packet arrived.

In the first December 18 run, **10,803 of 950,359 timer observations were over 100 ms late**. Across those long intervals, the median fraction of elapsed time that the main thread spent executing on a CPU was 97.4%. That led me to investigate what the thread was doing while callbacks waited.

#### When does Python run garbage collection?

The crawlers ran CPython 3.12. It uses two mechanisms to reclaim objects.

1. **Reference counting handles most objects immediately.** Suppose a callback builds a temporary list of jobs. Once the last strong reference to the list disappears, CPython normally releases it and drops its references to the jobs. Jobs still referenced by the worker remain alive. [CPython reference counting](https://docs.python.org/3.12/c-api/refcounting.html#c.Py_DECREF)
2. **Cyclic garbage collection handles objects that keep each other alive.** Imagine a job that points to a callback which, in turn, holds a reference to the job. Removing the job from the active queue can leave both reference counts above zero. The collector can reclaim the pair if nothing outside the cycle can reach it. This is an example of a cycle. The trace did not identify a specific leaking job.

**What triggers a scan?** CPython counts allocations of objects that support cyclic collection, such as lists and dictionaries, and subtracts deallocations. With automatic collection enabled, exceeding the generation-zero threshold normally [schedules a collection](https://github.com/python/cpython/blob/3.12/Modules/gcmodule.c#L2133-L2161). The interpreter [checks for pending work](https://github.com/python/cpython/blob/3.12/Python/ceval_gil.c#L960-L968) as it executes Python code. A collection can therefore interrupt a callback before it returns to Scrapy.

For example, suppose the net count reaches 700 for the first time after 1,000 allocations and 300 deallocations. The next allocation takes it to 701 and crosses the original threshold. With the revised threshold, the count would have to reach 7,001. A crawler can process many URLs without crossing the threshold, or cross it while preparing one large job.

#### Why changing 700 to 7,000 could affect a full collection

**The first threshold affects how quickly the collector reaches older objects.** Each crawler could hold up to 12,000 active jobs. When it checked those jobs, it built a temporary list with `list(self.jobs.items())`. The list could disappear as soon as the check finished. The worker still needed the jobs, their pending URL sets and the domain queues for future downloads. This combination of short-lived allocations and long-lived state made the frequency of scans important.

CPython 3.12 groups tracked objects by the collections they have survived. Consider one job that stays active through several scans.

- **Generation 0 contains new objects.** The job and the temporary list both start here. If the check finishes before the next scan, reference counting can release the list immediately. A young collection examines the remaining tracked objects in generation 0 and promotes survivors such as the active job to generation 1.
- **Generation 1 contains survivors of young collections.** Subsequent generation-0 scans can skip the job. A generation-1 collection examines both generations 0 and 1. If the job is still active, it moves to generation 2.
- **Generation 2 contains long-lived survivors.** A full collection examines all three generations. The job stays in generation 2 as long as it remains tracked and reachable. Python spends time examining it even when there is nothing to reclaim.

![The three CPython generations and the measured median pause for each type of collection.](https://raw.githubusercontent.com/wiki/namwoam/WebCrawler/final-report-assets/gc-generations.png)

*Figure 4. Each bar spans the generations included in a scan. A full collection took about 27 times as long as a young collection at the median in the revised production run.*

**How the three thresholds interact.** In the original settings, `(700, 10, 10)`, the first number counts net allocations. The other two count collections. Each generation-0 collection advances the counter for generation 1. Once that counter exceeds 10, the next automatic scan can include generation 1. Each generation-1 collection in turn advances the counter for generation 2. Before a full scan, CPython also checks how much the long-lived population has grown. [Python 3.12 GC thresholds](https://docs.python.org/3.12/library/gc.html#gc.set_threshold) · [Collection counters](https://github.com/python/cpython/blob/3.12/Modules/gcmodule.c#L1140-L1149) · [Generation selection](https://github.com/python/cpython/blob/3.12/Modules/gcmodule.c#L1336-L1385)

**Why I tested 7,000.** Imagine a burst that raises the net count from zero to 1,000 before the callback releases its temporary objects. With the original threshold, allocation 701 can schedule a scan while the temporary list is still in use. With `(7000, 10, 10)`, that same burst stays below the threshold. The callback has time to finish and release the list, which brings the count back down.

That was the reason for [changing only the first threshold](https://github.com/namwoam/WebCrawler/commit/f674801). Fewer young collections can slow the advance of both older counters, sparing the event loop some expensive scans of active jobs. The trade-off is that unreachable cycles may occupy memory longer. A tenfold increase in the threshold does not guarantee ten times fewer collections. The actual frequency depends on how long objects remain alive.

**Why a pause matters at 50 QPS.** At the target rate, a worker completes one response every 20 ms on average. The median full scan lasted 274.1 ms, roughly 14 such intervals. Network data can arrive during that time, but the loop cannot process it or start replacement requests until it resumes. Some completions can catch up afterward, so those 14 intervals describe the scale of the interruption rather than a count of lost requests.

#### Where the crawler spent time during delays

I timed operations on the event-loop thread in both 30-minute runs. The table compares the 99th percentile of recorded call durations with the time each operation overlapped a late timer. For timers over 100 ms late, I counted only the interval from the scheduled deadline to the actual callback. The overlap columns sum these intervals across 16 workers.

| Main-thread operation | Earlier P99 | Revised P99 | Earlier overlap | Revised overlap |
|---|---:|---:|---:|---:|
| Build per-domain feedback | 67.0 ms | 37.4 ms | 133.3 s | 6.0 s |
| Serialize and write feedback | 11.4 ms | 12.4 ms | 12.3 s | 0.9 s |
| Load jobs into local queues | 20.0 ms | 22.3 ms | 11.0 s | 4.2 s |
| Refill the downloader | 11.2 ms | 8.8 ms | 36.8 s | 40.7 s |
| Save job progress | 11.6 ms | 13.1 ms | 87.4 s | 193.3 s |

Building feedback meant walking the active queues and counting ready, delayed and in-flight requests. In the first run, building the snapshot overlapped about **11 times** as much delay as writing it. Moving feedback from once a second to once every five seconds cut the number of snapshots from 28,800 to 5,760. Saving job progress still overlapped substantial delays in the faster run.

These durations include work that happens inside a call. For example, a refill can load jobs, and a collection can interrupt a save. The rows overlap and cannot be added. The probe recorded job loads, refills and snapshot builds lasting at least 0.2 ms. It did not capture the entire polling routine as a separate interval.

**Direct evidence of a GC pause.** I used [Python’s GC callbacks](https://docs.python.org/3.12/library/gc.html#gc.callbacks) in a local replay and in the revised production run to record when each collection started and stopped on the main thread. This let me place a real collection on the same timeline as the crawler timer.

![A full collection on crawler 0 overlapped 251.76 ms of a 274.96 ms callback delay.](https://raw.githubusercontent.com/wiki/namwoam/WebCrawler/final-report-assets/gc-timing.png)

*Figure 5. Measured on crawler 0 after tuning. Collection began before the timer was due. Only the part after 20 ms contributed to the measured delay.*

| Revised run, all 16 workers | Main-thread collections | Median duration | P99 duration |
|---|---:|---:|---:|
| Generation 0 | 47,023 | 10.1 ms | 30.8 ms |
| Generation 1 | 4,248 | 42.0 ms | 89.5 ms |
| Generation 2 (full) | 388 | 274.1 ms | 478.1 ms |

All 388 full collections overlapped a timer delay above 100 ms. Together they overlapped **105.3 of the 706.5 worker-seconds** spent late in those intervals. This confirms that full collections could delay download callbacks even after tuning. The earlier run recorded timer delays without GC start and stop events, so I could not measure how much collection time the threshold change saved.

#### Reducing interruptions and measuring the result

**How I reduced interruptions.** Alongside the higher collection threshold, I made two changes to reduce work on the loop and help it recover after a pause.

- New jobs wake the crawler when they arrive. The worker checks for missed notifications and publishes feedback every five seconds, so it can respond promptly without repeatedly scanning for new work.
- I raised the soft pace from 55 to 65 request starts per second. After a pause, requests already waiting can recover up to three missed start opportunities. Idle time earns no credit for future bursts, and site limits still apply.

**What changed in production.** I compared two 30-minute runs on December 18. Each used 16 crawlers, four parser processes per crawler and a limit of 12,000 active jobs per crawler. Both runs counted successful scheduled HTTP responses.

| Metric | Earlier settings | [Revised settings](https://github.com/NTU-CSIE5376/WebCrawler/pull/195) |
|---|---:|---:|
| Fleet throughput | 572.83 QPS | **794.15 QPS** |
| Average throughput per crawler | 35.80 QPS | **49.63 QPS** |
| 30-second worker windows below 30 QPS | 122 of 960 | **23 of 960** |
| 99th-percentile callback delay | 111.4 ms | **85.7 ms** |
| Mean callback delay | 10.3 ms | 14.1 ms |
| Timer observations over 100 ms late | 10,803 of 950,359 | 4,880 of 844,819 |
| Cumulative delay in those observations, all 16 workers | 2,069.6 s | 706.5 s |

**Fleet throughput rose 38.6%, and the number of low-throughput windows fell 81.1%.** Cumulative delay in observations more than 100 ms late fell **65.9%**, even as the average callback ran later. The changes reduced the frequency of throughput dips, but 23 windows still fell below 30 QPS. I kept the revised settings for the [final eight-hour run](#33-fleet-trials-and-recovery), which sustained 793.1 QPS. Because the settings changed together on live traffic, the comparison cannot tell us how much of the gain came from garbage collection alone.

#### Reducing API memory use

I also fixed an API memory problem uncovered by the longer trial. A request for one crawler's job inventory enumerated a parent directory with over 802,000 entries. Opening the requested partition directly brought anonymous memory to about 621 MiB ten minutes after deployment. I added a regression test that rejects a parent scan and set the [API memory limit](https://github.com/NTU-CSIE5376/WebCrawler/pull/194) to 12 GiB. During a separate December 20 validation run, anonymous memory peaked at 2.34 GiB and the API recorded zero OOM kills.

### 2.4 Project #171 — Make the database work smaller

Before the November memory fix, the ingestor read a whole folder into `all_recs` before splitting it into transactions. During the memory incident, one worker's input folder could contain 10–15 GiB of JSON. Multiplying that by concurrent workers made host memory depend on the size of the backlog.

I first shipped a [two-pass streaming reader](https://github.com/NTU-CSIE5376/WebCrawler/pull/153). This was the baseline for the December comparison. It handled discoveries before page results, flushed partial batches at folder boundaries and evicted the largest shard buffer under memory pressure. I later increased the [bounded discovery batch](https://github.com/NTU-CSIE5376/WebCrawler/pull/154) to 128,000 input records with a 2 GiB shared input budget per worker. Larger batches combined duplicate links before writing. The input budget excludes working memory such as Python objects and SQL parameters.

![Peak ingestor memory for whole-folder loading and bounded streaming at three input sizes](https://raw.githubusercontent.com/wiki/namwoam/WebCrawler/final-report-assets/limits.png)

*Figure 6. In the [streaming benchmark](https://github.com/NTU-CSIE5376/WebCrawler/pull/153), doubling the input from 200,000 to 400,000 records raised peak memory from 489 to 901 MiB with whole-folder loading. Bounded streaming held at 137 MiB in both tests.*

For #171, I separated the work by what a record means. A **discovery** says that a link points to a URL. Repeated links can be aggregated while preserving counts, the first nonempty anchor and the highest-scoring parent. A **content result** describes a fetch. It carries status, history and counters whose order matters. Each path now has a dedicated worker and SQL implementation, with shared connection and transaction handling.

### 2.5 Project #171 — Keep independent shards moving

Discovery URLs were already sharded by destination. Splitting the workers alone could not remove database contention. I profiled the lookup, scoring, write, history and commit stages separately, then changed where the database spent time.

- **Fewer locked rows.** The scorer could lock per-domain candidates that the final limit discarded. On shard 218 I found transactions more than four hours old holding 969 and 997 row locks. I changed [candidate claiming](https://github.com/NTU-CSIE5376/WebCrawler/pull/155) to select the final candidates first and lock a bounded batch with `SKIP LOCKED`.
- **Narrower writes.** The discovery path already looked up which URLs existed. I used that result to split inserts from updates and avoided rewriting score columns on ordinary discoveries. In [paired production replays](https://github.com/NTU-CSIE5376/WebCrawler/pull/170), median transaction execution on shard 8 fell from 2.028 to 1.753 seconds for 8,192 URLs. The replay rolled transactions back. For the session-level join setting of 8,192, five matched pairs showed a 32.4% reduction in normalized UPDATE time and a smaller 4.9% reduction through commit.
- **Independent progress.** I first let ready batches bypass busy shards. I then gave each of 256 discovery shards its own ordered pipeline under 16 owners. A shard flushes at 64,000 distinct URLs, under memory pressure or when its ten-minute idle or age timer expires. This differs from the earlier 128,000 raw-record limit. Each owner tracks its slowest shard, and cleanup also waits for content and extraction.

My first two-hour test of the columnar workers and SQL changes showed why concurrency mattered. Discoveries became ready at about **46,223/s** while checkpoints advanced at **39,030/s**. Content kept up at 517/s against 518/s arriving. That gap directed the next round of work toward discovery scheduling and aggregation. The subsequent 97,900/s backlog test measured the redesigned workers with a full input queue. The remaining capacity test is whether they can process 30 minutes of representative live output in 15 minutes, including the slowest owner.

### 2.6 Project #171 — Process crawler output in columns with Arrow and Parquet

The streaming reader bounded memory, but each ingestor still decoded the same mixed JSONL files twice. A worker updating fetch status had to parse records containing full page text and outgoing links. A worker counting links had to reconstruct Python objects for each occurrence of a repeated URL. Both spent time on data they would discard before the first database write.

I kept the crawler’s JSONL output unchanged and moved the conversion into the router. **Apache Arrow** gives us typed columns in memory, so one operation can filter or group a batch of URLs. **Apache Parquet** stores those columns in compressed files, so each downstream worker can read only the fields it needs.

#### From a page to two typed streams

The [router](https://github.com/NTU-CSIE5376/WebCrawler/pull/197) groups whole pages toward a target of **32,768 outgoing links** per batch. It extracts destination hostnames in a column and assigns each distinct hostname an integer index. For example, if 1,000 links point to 12 hosts, Python only needs to apply the domain and shard rules to 12 hostnames. Arrow uses the indices to attach the results to all 1,000 links.

I defined [two schemas](https://github.com/namwoam/WebCrawler/blob/d9044c89ff38e34104c76d9c0724259adfacd24c/libs/ipc/routed_schema.py) so the router and readers agree on field types before processing a batch. The [writer](https://github.com/namwoam/WebCrawler/blob/d9044c89ff38e34104c76d9c0724259adfacd24c/libs/ipc/parquet.py) bounds the memory held across destinations and publishes each file only after closing it.

#### Router output schemas

For a page with three outgoing links, the router writes one content row for the page and up to three discovery rows for the destinations. A same-domain link cap can reduce the discovery count. The content row retains the complete, ordered link list. The tables follow the field order in the trial’s PyArrow schemas. All fields allow nulls at the schema level. Consumers apply additional checks before writing to the database.

**`DISCOVERY_SCHEMA` · One row per retained outgoing link**

| Field | Arrow type | Meaning |
|---|---|---|
| `url` | `string` | Destination URL. |
| `status` | `string` | The router sets this to `new`. |
| `shard_id` | `int64` | Shard that owns the destination URL. |
| `domain_id` | `int64` | Destination domain identifier. |
| `domain_score` | `float64` | Score of the destination domain. |
| `discovered_from` | `string` | URL of the page that contained the link. |
| `discovery_source_type` | `int64` | Code identifying how the URL was discovered. |
| `parent_page_score` | `float64` | Score of the referring page, when available. |
| `inlink_count_approx` | `int64` | Incoming link count, initially 1 per link. |
| `inlink_count_external` | `int64` | 1 for a cross-domain link, otherwise 0. |
| `anchor_text` | `string` | Text of the link on the referring page. |
| `url_priority` | `float64` | Explicit priority supplied with the link, if present. |
| `source` | `int64` | Source code distinguishing natural discovery from YouTube channel priority. |

**`CONTENT_SCHEMA` · One row per fetch result**

| Field | Arrow type | Meaning |
|---|---|---|
| `url` | `string` | URL of the fetched page. |
| `status` | `string` | Fetch outcome, such as `ok`. |
| `fetched_at` | `string` | Fetch timestamp as supplied by the crawler. |
| `fail_reason` | `string` | Reason for a failed fetch, if available. |
| `content` | `large_string` | Page body. |
| `outlinks` | `list<struct<url: string, domain_id: int64, anchor: string>>` | Ordered links with destination URL, domain identifier and anchor text. |
| `shard_id` | `int64` | Shard that owns the fetched page. |
| `domain_id` | `int64` | Domain identifier of the fetched page. |
| `domain_score` | `float64` | Score of the fetched page’s domain. |
| `content_hash` | `string` | SHA-1 digest of the content for a successful fetch. |
| `title` | `string` | Page title. |
| `hreflang_count` | `int64` | Number of hreflang annotations. |
| `has_json_ld` | `bool` | Whether the page contains JSON-LD. |
| `last_modified` | `string` | HTTP Last-Modified header value. |
| `etag` | `string` | HTTP ETag header value. |
| `cache_control` | `string` | HTTP Cache-Control header value. |
| `is_redirect` | `bool` | Whether the result is a redirect. |
| `redirect_hop_count` | `int64` | Number of redirect hops. |

#### How each worker uses the columns

The content ingestor selects 16 of the 18 fields. It skips `content` and `outlinks` when reading Parquet, so updating fetch history does not require loading the page body or its link list. The feature extractor reads both fields to calculate text length and link count.

| Consumer | What it reads | Work performed on columns |
|---|---|---|
| Discovery ingestor | Destination URL, shard, link counts, anchor text and parent scores | Normalize URLs, apply trap rules and group repeated links within each destination shard. |
| Content ingestor | Fetch metadata, including URL, status, timestamp and content hash | Skip the page body and outgoing links, validate the batch and partition rows by shard while preserving fetch order. |
| Feature extractor | Successful page content and outgoing links | Filter for successful fetches and compute text length and link count in batches. |

The SQL driver still needs Python rows. I delayed that conversion until each worker had selected the fields and records it needed. Specialized parsing, such as extracting embedded data from a YouTube page, still uses individual records.

#### Combining repeated links without losing information

Suppose three pages link to the same destination. The first has no anchor text, the second uses “Course notes” and the third uses “Lecture slides.” The third page has the highest parent score. The discovery ingestor produces **one database record** with three incoming links, “Course notes” as the first nonempty anchor, and the third page as the selected parent. If two parents tie, the earlier one wins.

I applied the same rules across batches using [staged Arrow aggregation](https://github.com/NTU-CSIE5376/WebCrawler/pull/175). Each incoming chunk is grouped once. The worker merges pairs of chunks at the same stage in chronological order. With four chunks, it combines the first two, combines the next two, then merges those results. This avoids regrouping the entire accumulated shard every time a new chunk arrives.

#### What the columnar changes saved

I [replayed identical input](https://github.com/NTU-CSIE5376/WebCrawler/pull/164) through the JSONL and Parquet paths. The discovery records, content records and filtering audit fingerprints matched. The table shows the median of two runs per sample with database writes stubbed out.

| Replay sample | JSONL writer and consumers | Parquet writer and consumers | Speedup | Routed size, JSONL → Parquet |
|---|---:|---:|---:|---:|
| Owner 0 | 8.00 s | 1.84 s | **4.35×** | 128.08 → 31.97 MiB |
| Owner 12 | 16.03 s | 7.13 s | **2.25×** | 128.01 → 20.23 MiB |

A separate replay of 3.96 million discoveries isolated the staged merge change. Aggregation took **63–66% less time** and produced matching database batches for every shard. That replay simulated database timing, so neither test establishes an end-to-end database speedup.

On production worker 11, three buckets contained 3.76 million discoveries and 35,991 content records. Routed storage fell from **7.97 GiB to 1.85 GiB**, a 77% reduction. The worker cleared 30 minutes of output in 18.5 minutes, including waits for conversion. It reduced lag by 11.5 minutes but missed the 15-minute target. The clearest production gain from this trial was the reduction in storage.

### 2.7 Measuring how well we use the fleet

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

### 2.8 Database placement

At the start of the semester, our [storage investigation](https://github.com/namwoam/WebCrawler/issues/1) found one host near 90% disk write utilization while the other was below 10%. I [evaluated Cassandra, CockroachDB and YugabyteDB](https://github.com/namwoam/WebCrawler/issues/3). PostgreSQL compatibility made the latter two attractive because we could retain more of the application's SQL and database tooling. My teammates carried out the initial PostgreSQL-to-YugabyteDB migration.

Later, the database used four hosts, but host 2 also handled the crawler's local files. The same disk had to absorb crawler output, routing reads and database traffic. I changed the placement of the main crawler tables from **four hosts to three** so that ordinary URL reads and writes could use hosts 1, 3 and 4. I kept host 2 in the cluster for supporting data. Grouping tables by function also made the placement rule easier to maintain as traffic changed.

| Function | Hosts | What runs there |
|---|---|---|
| Main pipeline · default placement | 1, 3, 4 | URL state, discovery writes, scoring, fetch history and other default-placement tables |
| Support · `crawler_support` | 2 | Seven tables covering sitemap state, daily domain statistics, dropped URLs, golden-parent patrol and daily summaries |
| Master quorum | 2, 3, 4 | Cluster metadata and coordination |

I verified the placement against the running cluster on December 20. All four tablet servers remained members. Both data placements used one replica, so the three masters could maintain a metadata quorum while the loss of a tablet server could still make its data unavailable. This was a change in where disk traffic landed. Its independent effect on throughput needs a comparison with the same workload and database settings.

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

The December 19 trial predates the rebased PR stack. The final eight-hour run combined [frontend revision 50b1fe6](https://github.com/namwoam/WebCrawler/commit/50b1fe6ff7c0d0316a2faea456a82c752eceb013) with [backend revision d9044c8](https://github.com/namwoam/WebCrawler/commit/d9044c89ff38e34104c76d9c0724259adfacd24c), including #200. The legacy input retirement and early admission release experiments were outside the benchmark configuration.

### 3.2 Ten merged contributions

I authored [ten merged PRs](https://github.com/search?q=is%3Apr+is%3Amerged+org%3ANTU-CSIE5376+author%3Anamwoam&type=pullrequests) across the course repositories, nine in WebCrawler and one in WebSearchEngine. These changes gave the team a usable API, improvements to the existing production pipeline and measurements that informed #163 and #171.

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

#### Final eight-hour production run

The measurement ran from **December 20 at 16:36:30 to December 21 at 00:36:30** Taipei time, after warmup. The controller counted scheduled HTTP 2xx responses across all 16 crawlers for 480 consecutive minutes.

| Hour starting (Taipei) | Successful responses | Fleet QPS |
|---|---:|---:|
| Dec 20, 16:36:30 | 2,907,091 | 807.5 |
| Dec 20, 17:36:30 | 2,827,731 | 785.5 |
| Dec 20, 18:36:30 | 2,826,575 | 785.2 |
| Dec 20, 19:36:30 | 2,841,548 | 789.3 |
| Dec 20, 20:36:30 | 2,853,833 | 792.7 |
| Dec 20, 21:36:30 | 2,849,230 | 791.5 |
| Dec 20, 22:36:30 | 2,861,735 | 794.9 |
| Dec 20, 23:36:30 | 2,873,758 | 798.3 |
| **Eight hours** | **22,841,501** | **793.1** |

Throughput fell after the first hour, then recovered to 798.3 QPS in the last hour. The fleet average was close to target, but only **7 of 16 crawlers** averaged at least 50 QPS. Across the fleet, 359 of 15,360 non-overlapping 30-second windows (2.34%) fell below 30 QPS.

During the last complete dashboard hour (23:00–00:00), T20 delivered **29.45 QPS at 29.42% utilization** and T100 delivered **120.20 QPS at 18.75% utilization**. These figures use the dashboard’s 48-hour peak reference at midnight and cover one hour only.

The controller returned **3,173 unfinished URLs** to the legacy queues. By 01:09 on December 21, all 16 ingestion owners had drained and the legacy pipeline was back online.

#### Matched morning comparison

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

**Rollout follow-up.** A separate December 20 validation stopped after 54 minutes when two database deadlocks caused workers to exit. The legacy frontend returned before the eight-hour baseline began. Some trial consumers remained active, so the comparison measures crawler throughput and cannot establish an isolated ingestion speedup. I stopped the remaining trial consumers and preserved the two owners’ unfinished files for reconciliation without rewinding production checkpoints.

[PR #200](https://github.com/NTU-CSIE5376/WebCrawler/pull/200) adds logging and skips confirmed transaction aborts after three attempts. The final eight-hour run included this change. Neither matched morning window used it. No batch errors were logged during the final measurement, so the run did not exercise the exhausted-retry path. Skipped records can be lost once checkpoints advance.

## 4. Potential projects

### 4.1 Dedicate crawler capacity to high-value domains

The offerer reserves URLs for high-value domains, but those URLs still compete with other sites for download slots and processing time. In the final run’s last complete dashboard hour, the top 20 domains reached **29.42% utilization** against their observed peaks. Could dedicated crawler capacity bring them closer to our 60% target?

I would start by assigning one of the 16 crawlers exclusively to the top 20 domains. The offerer would route scheduled jobs for those domains to that worker and keep the other 15 workers available for the remaining sites. All workers would continue to enforce the same shared site limits. The main risk is idle capacity when the priority sites are slow or have too few eligible URLs.

I would compare the shared and dedicated configurations using the same domain list, peak rates and total worker count. I would measure T20 and T100 utilization, fleet-wide successful QPS and the time the dedicated worker spends idle. If that worker is frequently idle while eligible URLs are queued, I would check how often site limits prevent downloads before dedicating more workers.

### 4.2 Test a Rust downloader for more predictable request timing

In the revised December 18 test, a full Python garbage collection paused the crawler’s main thread for **274 ms at the median**. At 50 successful responses per second, that spans roughly 14 average response intervals. Can the crawler keep starting eligible requests on time while Python is busy updating jobs or collecting garbage?

**Proposed design.** I would move HTTP downloads into a separate Rust process for each crawler. Rust’s [native threads](https://doc.rust-lang.org/stable/std/thread/index.html) and the [blocking HTTP client ureq](https://docs.rs/ureq/latest/ureq/) let each thread handle one request at a time without routing every completion through a shared event loop. Rust uses [ownership](https://doc.rust-lang.org/book/ch04-01-what-is-ownership.html) to manage memory, so the downloader would run independently of Python’s cyclic garbage collector.

```mermaid
flowchart TB
    A["Existing crawler API and Python job coordinator"] --> B["Bounded queue of scheduled requests"]
    subgraph R["Rust downloader"]
        B --> C["Apply shared site limits and request pacing"]
        C --> D["Fixed pool of blocking HTTP threads"]
    end
    D --> E["Bounded response queue"]
    E --> F["Existing parser pool, JSON writer and router"]
    D --> G["Completion status and timing"]
    G --> A
```

A slow site would occupy one thread per active request. Other threads could continue downloading from eligible sites. The Python coordinator would retain job ownership, publish feedback and record progress. The downloader could continue serving queued work during a Python pause, but it would have to slow down if the request queue emptied or the response queue filled. Bounding both queues would keep memory use under control.

**How many threads?** At 50 requests per second and an average download time of 1.5 seconds, about 75 requests would be in flight on average. At 2.4 seconds, that rises to 120, the concurrency limit in the final trial. These estimates assume every request succeeds. Retries and slow responses consume additional capacity. I would test several pool sizes up to 120 threads per crawler. At that limit, 16 crawlers would run **1,920 downloader threads**, so memory use and context switching could offset the benefit.

**How I would test it.** I would replay identical responses and site delays through Scrapy and the Rust prototype, then inject bursts of job updates. I would measure the 99th-percentile delay from request eligibility to download start, queue occupancy, CPU time, memory and context switches. Before testing on live traffic, I would verify that both implementations enforce the same site policies and handle redirects, timeouts and retries consistently.

| Fleet metric | Eight-hour Scrapy baseline | Proposed target |
|---|---:|---:|
| Successful responses per second | 793.1 | At least 800 |
| Crawlers averaging at least 50 QPS | 7 of 16 | 16 of 16 |
| 30-second worker windows below 30 QPS | 2.34% | Below 0.1% |

I would repeat the eight-hour trial with the same worker count and hardware budget, and check T20 and T100 utilization against a fixed domain list and peak reference. The case for adopting Rust depends on whether it reduces throughput dips without sacrificing priority-domain coverage or shifting the bottleneck to the Python coordinator.

## 5. Reflection

This semester, I learned how difficult it is to get software to use the full potential of the hardware it runs on. I would open `htop` and check our monitoring dashboards, expecting to find an obvious bottleneck. The CPU had cycles to spare, memory was available, and both network traffic and disk I/O were well below capacity. Yet the crawler was still slower than I expected.

The most revealing measurement came from timing a single callback. On one crawler, a callback scheduled to run after 20 milliseconds took nearly 295 milliseconds to start. Python’s garbage collector occupied the main thread for most of that delay. Other CPU cores were available, but they could not run a callback that had to wait for that particular thread. That was when I understood why the machine could look underused while the crawler struggled to keep up.

The experience changed how I approach software architecture. I now start by tracing a request through each subsystem, measuring the cost of individual operations and asking where the request spends time waiting. Making sense of those measurements takes more than knowing how to use a profiler. It also takes an understanding of how the operating system schedules threads, how the network delivers data, and how the language runtime manages memory. Those details shape my decisions about which operations can safely share a thread, which should run independently, and where additional hardware would actually help.

Looking back, the time I spent on each optimization was a poor predictor of how much it would help the fleet. Three experiments taught me that lesson.

- I spent much of my time refining a mixed-integer programming (MIP) model to plan several refills ahead. In our production trials, a simpler binary decision about whether to send more work performed better.
- I raised the crawler’s CPU priority and later moved ingestion to a separate host. Neither experiment produced a clear improvement in throughput.
- I raised Python’s garbage collection threshold, reduced how often the crawler polled for jobs and published feedback, and adjusted how it paced requests. Together, those changes raised fleet throughput from 572.83 to 794.15 successful responses per second, a **38.6% increase**.

I still value every second of computation we can save. I now weigh that saving against the engineering time it takes and the difference it makes to the people using the system.

> **In HPC, every second counts. In engineering, knowing which second is worth saving matters even more.**

## 6. Feedback

**1. Spend the first two weeks understanding the system.** I recommend setting aside the first two weeks entirely for reading the code and learning how the components work together. During that time, I would hold off on proposing or implementing changes. A good starting point is to trace one URL from selection through crawling and ingestion to indexing. By the end of the second week, each team member should be able to explain what each component does, why it works that way, and how a change in one place could affect the rest of the system.

**2. Keep business impact in view throughout the project.** Before investing time in an optimization, ask who will benefit, what outcome should improve, and how the team will measure it. For example, if the goal is fresher search results, a higher crawl rate only helps if updated pages reach the index sooner. Check that outcome throughout the project. If the numbers show that the bottleneck lies elsewhere, redirect the effort, even if the original problem is technically interesting.
