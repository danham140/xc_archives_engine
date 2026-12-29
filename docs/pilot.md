# XC Archives development and learning plan

Build one end-to-end research workflow in an estimated eight weeks and 96 hours. A coach can inspect an incomplete team listing, review a disputed individual time and see the corrected ranking for one season, course version, distance and race category. Show the best verified performance per athlete and label coverage.

The [Elicit AI Engineer posting](https://elicit.com/careers/d27d51d7-b318-4cb0-9b88-c37de18905f3) emphasizes backend ownership, model calls, reliable state and production operation. Use 82 hours for backend work, evaluation and operations, 4 for the interface and 10 for explanation, feedback and portfolio work. These are estimates. All milestones are planned.

## Baseline before implementation

Spend 45 minutes in week 1 answering the four prompts below without references. Sketch the code or state diagram first. Record where you needed help. If already fluent, spend that topic's practice time on the failure test. Keep the demonstration.

## Weekly delivery plan

| Week | Backend | UI | Reflection | Total | Deliverable |
|---|---:|---:|---:|---:|---|
| 1 | 9 | 0 | 1 | 10 | Typed Python baseline and CI |
| 2 | 11 | 0 | 1 | 12 | Evaluated model adapter |
| 3 | 11 | 0 | 1 | 12 | Async Python and cancellation tests |
| 4 | 13 | 0 | 1 | 14 | Docker Compose and durable recovery |
| 5 | 7 | 4 | 1 | 12 | Node review endpoint and minimal client |
| 6 | 11 | 0 | 1 | 12 | Revision-aware record book and model context |
| 7 | 11 | 0 | 1 | 12 | Kubernetes recovery exercise and dashboard |
| 8 | 9 | 0 | 3 | 12 | Benchmark, runbook validation and case study |

### Week 1 — Preserve unknowns

Write a GitHub Actions workflow for the offline checks. Introduce a failing assertion on a practice branch, identify the failing step in the logs and verify the fix. Use a local run if a remote is unavailable.

Reserve two of the ten hours for writing Python from scratch before adding Pydantic. Use plain functions, lists, dictionaries, type hints and pytest to parse a team listing. Write the first version without generated code, then review it together. Test missing values, zero and malformed input separately. Use the same parser for C3 and defer the individual correction fixture to week 6 if needed.

Use the [C3 example](../fixtures/incomplete-team.json) first. Write a failing pytest test, then a Pydantic schema and deterministic parser for the supplied scoreboard text. Compare Java null handling with explicit Python optional fields. Separate missing values from zero. Add strict Pyright, Ruff and offline tests to one reviewable change. Stage individual claims from the [correction example](../fixtures/example.json) for week 6.

**Pass when** two reports yield one team listing with both citations, no invented score, race date or individual and the same outcome on replay. Record the CI result or identify any checks only run locally.

### Week 2 — Measure the model's contribution

Start with a single synchronous SDK call using synthetic C3 text. Write it independently using the SDK documentation. Inspect the raw response, extract the proposed fields and test rejection of an invented score. Explain the request and response before adding orchestration. Use a saved synthetic response for offline tests. If time is tight, defer the second prompt variant.

Give the parser and one model identical permitted text. Version the prompt and output schema. Reject unsupported fields and invalid citations. Test malformed responses and unavailable service with an offline double. Apply the [evaluation protocol](evaluation.md) to clean, incomplete and ambiguous inputs. Compare two prompt versions on development cases only. Keep real calls opt-in with a spending limit.

**Pass when** a repeatable report shows denominators, precision and recall, unsupported claims, abstentions, latency and cost per document. Inspect a failure and justify which path should handle each input. If live access is unavailable, mark model quality and cost unmeasured. Mock results establish contract behavior only.

### Week 3 — Learn concurrency in isolation



Begin with a sequential batch of simulated I/O requests. Predict and measure elapsed time, then repeat with two concurrent requests. Draw the event loop timeline and distinguish concurrency from parallelism, threads from processes and I/O waits from CPU work. Reproduce a shared-state race, fix it and explain how a lock can deadlock. Practice timeouts and cancellation before adding persistence. If needed, move the cross-runtime comparison to a later practice session.

Use asyncio.TaskGroup with a concurrency limit. Port one cancellation test to AnyIO on both asyncio and Trio.

**Pass when** the measured concurrency stays within the limit and cancelling a batch releases all resources. Explain how a failed task affects its siblings.

### Week 4 — Recover interrupted work

Write a minimal Dockerfile for the worker and a Compose configuration for the worker and PostgreSQL. Use familiar Compose commands to test service discovery, database readiness and persistence after recreating the worker. Reuse the image in week 7.

Start with familiar retry and dead-letter logic. Model exhausted retries as a terminal state in PostgreSQL. Classify permanent errors separately from transient ones. Add capped exponential backoff with jitter. Discuss when a circuit breaker would help.

Draw the failure window between committing a result and acknowledging delivery. In a simulated queue, crash in that window and redeliver the job. Use a stable operation key and unique constraint so the second attempt cannot duplicate an approved result. In the database worker, commit claims and job completion together. Force a failure midway and verify both changes roll back. Resume an expired lease and reject writes from the old worker.

Inject a timeout, rate limit, worker death before commit and replay after commit. Track attempts separately from committed results. Explain the difference between cancelling a task and rolling back a transaction.

**Pass when** observed peak concurrency respects its limit, retries stop at the configured cap, cancelled tasks release resources and replay produces one logical result. Explain why inference might still be billed twice. Save a trace and review application readiness.

### Week 5 — Review through Node

Use the first hour for an interview refresher. Without notes, predict the output order of a callback, a resolved promise and an awaited request. Run the snippet and explain any surprises. Translate a familiar Angular HTTP Observable into a Node async function, explaining how each handles errors and cancellation. Reuse the function in the review endpoint.

Implement one strict TypeScript endpoint between a minimal review screen and the Python service. Validate incoming JSON at runtime. Handle rejection and propagate a request deadline. Let a reviewer inspect both source lines and approve, reject or defer. Test a stale revision and a client disconnect. Ask a coach to review the workflow if possible, or document a self-review.

**Pass when** an invalid request and stale review leave stored records unchanged. Trace promise resolution and error handling aloud. Keep UI work to four hours.

### Week 6 — Correct a living record

Implement the [ranking correction](../fixtures/example.json). Persist decisions and derive rankings deterministically. Before and after the correction, build a bounded model context for the question “Who leads and why?” from approved facts, revision IDs and evidence. Keep conversation history separate from current truth. Reject or regenerate a response completed against an obsolete revision.

**Pass when** the leader changes from B to A, the old decision remains inspectable and a delayed answer cannot cite the old time as current. Show the source of each displayed time and handle an unresolved dispute explicitly.

### Week 7 — Operate the worker

Build a small local dashboard showing queue age and retry counts. Inject a timeout, identify the change on the dashboard and use the job ID to find the corresponding logs. Explain what the chart reveals and what still requires a log query.

Start with one container in a Pod. Inspect its status, events and logs. Then write a Deployment with one replica and predict what happens when its Pod is deleted. Compare the replacement Pod's identity and stored job state with the original before attempting the mid-job recovery exercise.

Deploy one worker to a local Kubernetes cluster with durable state outside the worker pod. Record job IDs, queue age, retries and durations. Replace a pod mid-job. Write a short recovery runbook. **Pass when** a replacement pod resumes the job without a duplicate result and the dashboard supports diagnosis. Report local process recovery separately if Kubernetes is unavailable.

### Week 8 — Evaluate and explain

Freeze the model configuration before a held-out run on independent meet groups. Use synthetic examples in the recording. Include one failure, one rejected alternative and one remaining limitation in the case study.

**Pass when** another developer can follow the runbook and verify the single committed result. If independent examples are unavailable, label scores development-only.

## Four independent explanations

1. How do asyncio and Trio differ as runtimes, and where does AnyIO fit? Predict what happens to sibling tasks on failure.
2. What runs while a Node handler awaits a promise? Show where a rejection is caught and how abort propagates.
3. What does a pod contain? Draw the fate of memory, job state and the lease when the pod is replaced.
4. Which parts of an LLM conversation survive a correction? Rebuild context without treating an earlier answer as evidence.

For each weekly review, record the scenario, commit or artifact, observed result, help needed, independent explanation and next test. Repeat the baseline in week 8. Prioritize writing the cancellation test, evaluation scorer and revision check yourself before requesting a solution.

## Scope control

If behind, keep C3, the correction, evaluation and recovery. Cut styling, extra formats and prompt variants first. Defer additional providers, broad OCR, RabbitMQ, vector search, autonomous discovery and multi-cloud deployment. Use the [acceptance cases](acceptance-cases.md) as a regression backlog. Keep Cleveland imports read-only.
