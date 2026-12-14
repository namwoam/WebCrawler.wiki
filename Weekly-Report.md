# An-Che Weekly Report

## 2026-09-21\~2026-10-04

**What did I accomplish last week?**

1. Read 5 report
   1. [https://github.com/guan404ming/WebCrawler/issues/38](<https://github.com/guan404ming/WebCrawler/issues/38>)
   2. [https://github.com/hedger9487/WebCrawler/issues/8#issue-4603964592](<https://github.com/hedger9487/WebCrawler/issues/8#issue-4603964592>)
   3. [https://github.com/YungEnHsieh/WebSearchEngine/issues/4#issue-4603671374](<https://github.com/YungEnHsieh/WebSearchEngine/issues/4#issue-4603671374>)
   4. [https://github.com/chenyan1114/WebSearchEngine/issues/8](<https://github.com/chenyan1114/WebSearchEngine/issues/8>)
   5. [https://github.com/guan404ming/WebCrawler/issues/39](<https://github.com/guan404ming/WebCrawler/issues/39>)
2. Investigate the bottleneck of current setup
3. Setup planning for [Database Parallelization](https://github.com/namwoam/WebCrawler/issues/1)

**What will I work on this week?**

1. https://github.com/namwoam/WebCrawler/issues/3

**Any blockers?**

None

## 2026-10-04\~2026-10-11

**What did I accomplish last week?**

1. https://github.com/namwoam/WebCrawler/issues/3
2. https://github.com/NTU-CSIE5376/WebCrawler/pull/83

**What will I work on this week?**

1. Run the migration, it should take around 2 days according to the estimation of YugabyteDB
2. **(To Be Discussed) Set up a multi-server container orchestration system, such as Kubernetes (K8s), to streamline future development.**

We currently have two machines: `ubuntu1`, which hosts `cralwerdb`, and `ubuntu2`, which hosts the crawler applications. As storage on `ubuntu1` is becoming a bottleneck, we plan to deploy a distributed database to use the storage capacity of both machines through a unified interface.

Our current Docker setup lacks built-in cross-host networking, so deploying distributed systems requires manually configuring host addresses and port mappings. This increases setup complexity and maintenance effort. Kubernetes provides cross-node networking and service discovery, making it easier to deploy new services and maintain existing ones.

We can start by deploying the distributed database on Kubernetes, then gradually migrate the remaining applications.


**Any blockers?**

## 2026-10-12\~2026-10-19

**What did I accomplish last week?**

1. https://github.com/NTU-CSIE5376/WebCrawler/pull/84

**What will I work on this week?**

To be discussed

**Any blockers?**

The 3 and 4 server seems to be lacking hard drive? would need then for the whole system to be operational.

None

## 2026-10-26\~2026-11-2 (+Midterm Report)

### Business Impact

- Delivered on-demand bulk crawling with progress tracking, result downloads, cancellation, and retention through merged [PR #84](https://github.com/NTU-CSIE5376/WebCrawler/pull/84).
- [PR #87](https://github.com/NTU-CSIE5376/WebCrawler/pull/87), pending merge, demonstrated **5.56× Wikipedia throughput** and **98.45% successful pages** in its 10k-URL benchmark.
- Validated distributed crawling with 400k real URLs: approximately **1000 http/https requests at peak**. Failure analysis identified access restrictions, DNS failures, robots rules, and broken links as major issues.

### Technical Detail

- Added atomic job submission, configurable manual/normal scheduling, URL validation, and TTL-based cleanup.
- Introduced declarative site policies, AutoThrottle settings, and site-specific middleware in PR #87.
- Built a three-node Kubernetes POC with **50 native Scrapy workers**, AutoThrottle enabled, **30 active domains per worker**, and Valkey enforcing a shared **32 QPS ceiling per domain**.
- Integrated Prometheus/Grafana monitoring and expanded HTML storage to a **200Gi PVC**; cleared previous results before rerunning the benchmark.

**What did I accomplish last week?**

1. Merged the crawler API into production.
2. Implemented a middleware interface for high value domaines (youtube & wikipedia) & declarative cite policy config file for better manage QPS settings for each domain. Pushing the QPS of wikipedia from 3 to 10.
3. Implemented a distributed crawler PoC that reaches ~1000 QPS (400k urls with diverse domain) on 3 node with 50 workers. Deployed to k3d cluster.

<img width="1139" height="770" alt="Screenshot 2026-11-02 at 4 18 59 AM" src="https://github.com/user-attachments/assets/797d480e-4987-494b-aa0a-753286b03737" />


Distributed Arch:
```
+------------------+
|      Client      |
+--------+---------+
         | Submit URLs / query status
         v
+------------------+      Save manifests/results      +--------------------+
|   FastAPI API    | --------------------------------> | Persistent storage |
+--------+---------+                                   +---------+----------+
         ^                                                       |
         | Upload HTML and metadata                              | Read manifests
         |                                                       v
         |                                             +--------------------+
         |                                             |   Outbox scanner   |
         |                                             +---------+----------+
         |                                                       | Publish tasks
         |                                                       v
         |                                             +--------------------+
         |          Acknowledge completion             |       Valkey       |
         +-------------------------------------------> |  Shared frontier   |
         |                                             +---------+----------+
         |                                                       | Claim tasks
         |                                                       | and permits
         |                                                       v
+--------+------------------+                          +--------------------+
|     Scrapy workers        | <------------------------+                    |
|  across Kubernetes nodes  |
+-------------+-------------+
              | HTTP requests
              v
+---------------------------+
|      Target websites      |
+---------------------------+
```

Lease Arch
```
                      +-------------------------+
                      | Task pending in Valkey  |
                      +------------+------------+
                                   |
                      CLAIM validates admission
                                   |
                                   v
                      +-------------------------+
                      | Leased to Worker A      |
                      | Unique token            |
                      | Network deadline: +60s  |
                      | Task deadline: +180s    |
                      +------------+------------+
                                   |
                 +-----------------+------------------+
                 |                                    |
                 v                                    v
       +---------------------+             +-------------------------+
       | Download finishes   |             | Worker crashes or fails |
       | Release net permit  |             | to complete the task    |
       +----------+----------+             +------------+------------+
                  |                                     |
                  v                         Task lease deadline passes
       +---------------------+                          |
       | Upload result       |                          v
       | API validates token |             +-------------------------+
       | Save files, then ACK|             | RECOVER returns task    |
       +----------+----------+             | to the pending queue    |
                  |                        +------------+------------+
                  v                                     |
       +---------------------+                          v
       | Done                |             +-------------------------+
       | Remove lease state  |             | Another worker claims   |
       | Update job counters |             | it with a new token     |
       +---------------------+             +-------------------------+
```

**What will I work on this week?**
1. Finalize the design of distributed crawler

**Any blockers?**
None

## 2026-11-09\~2026-11-16

**What did I accomplish last week?**

1. https://github.com/NTU-CSIE5376/WebCrawler/pull/142
2. https://github.com/NTU-CSIE5376/WebCrawler/pull/130
3. https://github.com/NTU-CSIE5376/WebCrawler/pull/147
4. https://github.com/NTU-CSIE5376/WebCrawler/pull/133

**What will I work on this week?**

1. Dedicated worker on top 10 domains, shared by normal and manual workflow. The domains could be either fixed or dynamica, TBD.
2. Work on offerer domain selection algorithm.
3. Wayback Machine ???
4. Anchor text

**Any blockers?**

None

## 2026-11-17~2026-11-23

**What did I accomplish last week?**

1. https://github.com/NTU-CSIE5376/WebCrawler/pull/153
2. https://github.com/NTU-CSIE5376/WebCrawler/pull/155
3. https://github.com/NTU-CSIE5376/WebCrawler/pull/154
4. https://github.com/NTU-CSIE5376/WebCrawler/pull/142

**What will I work on this week?**

https://github.com/namwoam/WebCrawler/wiki/Offerer-&-Crawler-renovate-proposal

TODO:
1. Add metric to upper limit utilization of top 20 domains, remove auto throttling.
2. Separate discover url with html content so different injestor won't block each other. 

**Any blockers?**

None

## 2026-11-24~2026-11-30

**What did I accomplish last week?**

1. https://github.com/NTU-CSIE5376/WebCrawler/issues/163
2. https://github.com/NTU-CSIE5376/WebCrawler/issues/171

**What will I work on this week?**

Continue tune ingestor so it can sustain the high throughput.

**Any blockers?**

None

## 2026-11-30~2026-12-7

**What did I accomplish last week?**

1. https://github.com/NTU-CSIE5376/WebCrawler/issues/163
2. https://github.com/NTU-CSIE5376/WebCrawler/issues/171

**What will I work on this week?**

Tune the offerer's algorithm, now it use a MPC control.
There is a oscillation pattern in the crawler which is yet to resolve

<img width="649" height="148" alt="Screenshot 2026-12-07 at 2 47 29 AM" src="https://github.com/user-attachments/assets/c1dc2716-177f-41bf-a9c5-70131a3ddca9" />


**Any blockers?**

None

## 2026-12-07~2026-12-14

**What did I accomplish last week?**

No progress due to NTU centennial night.

**What will I work on this week?**

Finish the crawler infra pipeline renovate


**Any blockers?**

None




