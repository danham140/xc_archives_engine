# Proposed architecture

Start with a Python package and CLI. Add a FastAPI endpoint and separate worker sharing PostgreSQL. Use a local authorized document store behind an interface. A typed adapter returns candidate claims. Only the review transaction can change approved performances.

Document version → job → extraction attempt → located claims → validation and identity proposals → review decision → current performance → course ranking

Use a unique job key over source digest, extraction configuration and schema version. Store attempts separately. Lease pending work in a short transaction. Perform inference outside the transaction with bounded concurrency and deadlines. Retry transient errors with capped backoff and jitter. Allow expired leases to be reclaimed and reject stale writes using a lease token. A repeated external request may still incur cost.

Persist claims and job completion atomically. On review check the expected revision, append the decision and update the current performance in one transaction. Query the ranking from current approvals first. Cache only if measurements justify invalidation complexity.

## Tests and operations

- Replay the same source and simulate a crash before and after commit. Assert one logical result and preserved attempt history.
- Inject a timeout, a rate limit and malformed output. Verify bounded retries, cancellation cleanup and inspectable terminal failures.
- Submit competing reviews. Reject stale revisions and reload current evidence.
- Log job IDs, stage durations, attempts and error categories without source text. Measure queue age and cost per document.

Record consequential decisions with date, alternatives, evidence, consequences and a trigger for revisiting. Reconsider RabbitMQ when queue contention or routing warrants it. Add retrieval only after identifying questions SQL cannot answer adequately.

## Cleveland integration

Use the [workbook mapping](workbook-map.md) for external identities, counts and synchronization. PostgreSQL holds pilot state. The existing master remains authoritative for Cleveland. Keep imports read-only and generate proposed changes for review. Model a search event independently of extracted results so that an empty search can still checkpoint progress.
