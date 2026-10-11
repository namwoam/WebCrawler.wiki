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

1. Setup (a)Cassandra (b)YugabyteDB (c) CockroachDB cluster on the server with 2-node 1-replica configuration
2. Setup dashboard for the 3 db system
3. Setup identical schema as postgres on YugabyteDB and CockroachDB since these are postgres-compatible

**What will I work on this week?**

1. Run the migration, it should take around 2 days according to the estimation of YugabyteDB
2. (To Be Discussed) Separate the current WebCrawler components into different repos so in the future it could be managed by k8s

**Any blockers?**

None