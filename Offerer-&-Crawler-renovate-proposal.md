
The offerer and the crawler operated under the assumption that domain size are fixed, so

(a) Offerer will first get domains, then retrieve a fixed amount of urls.
(b) Crawler will get more urls if the number of domains is lower than a certain threshold.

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

## Old Crawler

```
DOMAIN_LOW_WATERMARK = 10  # Number of owned domains, not URLs
GLOBAL_CONCURRENCY = 256

while running:
    # 1. Load normal work
    if startup_or_forced or owned_domain_count < DOMAIN_LOW_WATERMARK:
        files = select_ready_domain_files(
            exclude=owned_domains,
            limit=DOMAIN_LOW_WATERMARK - owned_domain_count,
        )

        for file in files:
            domain, urls = read(file)
            delete(file)  # ← File disappears before its URLs finish

            pending_urls[domain] += len(urls)

            for url in urls:
                normal_request_queue.push(url)

    # 2. Admit requests
    if downloader_at_global_limit(GLOBAL_CONCURRENCY):
        wait_for_progress()
        continue

    if scraper_response_buffer_full():
        wait_for_processing()  # ← Pauses new downloads for every domain
        continue

    request = normal_request_queue.pop_from_least_active_slot() <- select domain with fewer active request

    if request is None:
        wait_for_work()
        continue

    # 3. Download under existing policies
    response = download(
        request,
        obey_robots=True,
        obey_site_delay=True,
        obey_site_concurrency=True,
        obey_shared_concurrency_budget=True,
    )

    if retry_or_redirect_required(response):
        normal_request_queue.push(next_request(response))
        continue

    # 4. Process the final result
    if successful_html(response):
        item = parse_html_and_extract_links(response)
    else:
        item = build_failure_record(response)

    pending_urls[request.domain] -= 1

    if pending_urls[request.domain] == 0:
        release_owned_domain(request.domain)

    # ← Ownership is released before output persistence finishes
    write_jsonl_through_existing_pipeline(item)
```

### New offerer design

Will formulate a MIP to optimize best value urls submission.

```
while running:
    retry_saved_submissions()

    jobs = api.list_active_jobs(my_offerer_reference)
    outstanding = count_unfinished_urls(jobs)
    budget = MAX_OUTSTANDING_URLS - outstanding

    if budget > 0:
        ## parameters

        # (a) recorded domain QPS
        # (b) domain score
        # (c) url scores
        # (d) domain outstanding urls


        # Always establish a cheap, feasible baseline.
        greedy_plan = greedy_allocate(candidates, constraints)

        # Improve the allocation within a bounded computation budget.
        mip_plan = solve_mip(
            candidates,
            constraints,
            time_limit=1_second,
        )

        heuristic_plan = simulated_annealing(
            initial_plan=greedy_plan,
            candidates=candidates,
            constraints=constraints,
            time_limit=20_milliseconds,
        )

        plan = best_feasible_plan(
            greedy_plan,
            mip_plan,       # May be absent or only a feasible incumbent
            heuristic_plan,
        )

        # plan[domain] is optimized, rather than always being 512.
        for domain, allocated_count in plan.items():
            urls = atomically_claim(
                candidates.frontier(domain),
                count=allocated_count,
                recheck_eligibility=True,
                skip_locked=True,
            )

            if urls:
                save_submission_to_outbox(domain, urls)
                api.submit_ingest_job(domain, urls)
                remove_submission_from_outbox(domain)

    sleep(REFILL_INTERVAL)
```

### New crawler

Will deprecate the old normal operation path, use the API path and attach the ingester to it, also the crawler should expose QPS metrics or offerer would retrieve it from current telemetry system.
