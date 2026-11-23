## Old offerer

```mermaid
flowchart TB
    A[Start refill cycle] --> B{Enough domain files already queued?}
    B -->|Yes| Z[Wait for next cycle]
    B -->|No| C[Find eligible domains in assigned shards]

    C --> D["Exclude paused domains,<br/>domains already queued,<br/>and domains without crawlable URLs"]
    D --> E[Rank domains by domain score]
    E --> F[Choose next domain]

    F --> G[Find its crawlable URLs]
    G --> H["Rank URLs:<br/>scored first → higher score → older scheduling"]
    H --> I[Claim up to the per-domain batch limit]
    I --> J["Skip locked URLs;<br/>mark claimed URLs as scheduled"]

    J --> K{Any URLs claimed?}
    K -->|Yes| L[Publish one domain file]
    K -->|No| M{More candidates and queue space?}
    L --> M

    M -->|Yes| F
    M -->|No| Z
    Z --> A

```