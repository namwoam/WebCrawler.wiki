## Old offerer

```mermaid
flowchart TB
    START[Start refill cycle] --> SCAN[Scan this crawler's ready domain files]
    SCAN --> COUNT[Count ready files and collect their domain IDs]
    COUNT --> WATERMARK{Count below low watermark?}

    WATERMARK -->|No| WAIT[Sleep until next refill cycle]
    WATERMARK -->|Yes| SLOTS[Free slots = maximum domain files minus ready-file count]
    SLOTS --> LIMIT["Candidate limit = min<br/>free slots × peek multiplier,<br/>peek hard cap"]

    subgraph DOMAIN_SELECTION["1. Select candidate domains"]
        SHARD[Visit each assigned database shard]
        FILTER["Filter domains:<br/>belongs to this shard<br/>not paused<br/>no ready file already exists<br/>has at least one URL with should_crawl = true"]
        ORDER_DOMAIN["Order by:<br/>1. domain_score descending, nulls last<br/>2. domain_id ascending"]
        TAKE_SHARD[Take up to candidate limit from this shard]
        MORE_SHARDS{More assigned shards?}
        MERGE[Merge candidates from all shards]
        GLOBAL_SORT[Apply the same domain ordering globally]
        TAKE_GLOBAL[Keep up to candidate limit]

        SHARD --> FILTER --> ORDER_DOMAIN --> TAKE_SHARD --> MORE_SHARDS
        MORE_SHARDS -->|Yes| SHARD
        MORE_SHARDS -->|No| MERGE --> GLOBAL_SORT --> TAKE_GLOBAL
    end

    LIMIT --> SHARD
    TAKE_GLOBAL --> NEXT{More candidates and free publication slots?}
    NEXT -->|No| WAIT
    NEXT -->|Yes| DOMAIN[Take next candidate domain]

    subgraph URL_SELECTION["2. Select and claim URLs within that domain"]
        ELIGIBLE["Filter URLs:<br/>matching domain_id<br/>should_crawl = true<br/>domain still not paused"]
        ORDER_URL["Order by:<br/>1. Scored URLs before unscored URLs<br/>2. url_score descending, nulls last<br/>3. domain_score descending, nulls last<br/>4. last_scheduled ascending, nulls first<br/>5. first_seen ascending"]
        LOCK["Select up to per-domain URL cap<br/>FOR UPDATE SKIP LOCKED"]
        UPDATE["Update selected URLs:<br/>should_crawl = false<br/>last_scheduled = now<br/>increment scheduling counter"]
        EVENTS[Insert or update daily scheduling-event counters]
        COMMIT[Commit transaction]

        ELIGIBLE --> ORDER_URL --> LOCK --> UPDATE --> EVENTS --> COMMIT
    end

    DOMAIN --> ELIGIBLE
    COMMIT --> SUCCESS{Claim succeeded?}
    SUCCESS -->|No| ERROR[Log error and continue to next domain]
    ERROR --> NEXT
    SUCCESS -->|Yes| NONEMPTY{Any URLs returned?}
    NONEMPTY -->|No: exhausted, paused or locked| NEXT
    NONEMPTY -->|Yes| PUBLISH["Atomically publish domain_ID.json<br/>timestamp + domain ID + URL list"]
    PUBLISH --> FILLED[Increment published-domain count]
    FILLED --> NEXT
    WAIT --> START
```