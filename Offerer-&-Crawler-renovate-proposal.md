## Old offerer

```
MAX_READY_DOMAINS = 200
REFILL_WATERMARK = 120
URLS_PER_DOMAIN = 100       # ← Main per-domain supply limit
SCAN_INTERVAL_SECONDS = 60  # ← Sleep after the entire refill pass

while True:
    ready_domains = scan_domain_files()

    if len(ready_domains) < REFILL_WATERMARK:
        free_slots = MAX_READY_DOMAINS - len(ready_domains)

        candidates = find_eligible_domains(
            exclude=ready_domains,
            order_by="domain_score DESC",
        )

        published = 0

        for domain in candidates:
            if published >= free_slots:
                break

            urls = claim_urls(
                domain=domain,
                order_by="scored first, score DESC, oldest scheduling",
                limit=URLS_PER_DOMAIN,  # ← Only 100, even for valuable domains
                skip_locked=True,
            )

            if urls:
                publish_domain_file(domain, urls)
                published += 1

    sleep(SCAN_INTERVAL_SECONDS)
```