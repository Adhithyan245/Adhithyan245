# Hi, I'm Adhithyan

I build backend systems and tools for evaluating AI, and I care about measuring things honestly.

## Featured project

### [Warehouse Robot Task Dispatcher](https://github.com/Adhithyan245/warehouse-robot-dispatcher)

[![Live warehouse floor view of the dispatcher](assets/warehouse-floor.png)](https://github.com/Adhithyan245/warehouse-robot-dispatcher)

A dispatcher that turns orders into pick tasks and hands them to a fleet of robot workers that fail on purpose.

- **Stack:** Python, FastAPI, Docker, Amazon SQS, DynamoDB, CloudWatch, LocalStack, GitHub Actions
- **Delivery and retries:** SQS visibility timeouts, exponential backoff, and a dead-letter queue after 3 failed attempts.
- **Idempotency:** DynamoDB conditional writes act as a ledger, so a task is never completed twice, even though SQS can deliver a message more than once.
- **Observability:** JSON logs carrying request IDs, health and readiness checks, and a CloudWatch dashboard that stays within the free tier.
- **Load test:** 10,000 tasks at a 10% worker failure rate. 9,990 completed, 10 went to the dead-letter queue, 0 were lost, 0 were completed twice, and all 500 deliberately duplicated orders were rejected, at about 300 tasks/s.
- **Live UI:** a canvas view of the warehouse floor where robots carry out real tasks as they move through the queue.

## Other projects

| Project | What it is |
| --- | --- |
| [OpsPilot](https://github.com/Adhithyan245/OpsPilot) | A deterministic, agent-agnostic verifier for LLM root-cause diagnoses of microservice incidents |
| [Ballast](https://github.com/Adhithyan245/ballast) | Measures whether AI answers hold steady under repetition and pushback: a preregistered study of LLM consistency, grounding and sycophancy on PubMedQA |
| [Bioprocess Monitor](https://github.com/Adhithyan245/bioprocess-monitor) | A batch-monitoring dashboard for fermentation sensor data, using golden-batch control limits with Shewhart and EWMA alarms |
| [TrialPulse](https://github.com/Adhithyan245/trialpulse) | Clinical trials powered by wearables, where PulseEval checks every AI safety report before a human signs it (Hackachusetts 2026) |
| [TC-PPO](https://github.com/Adhithyan245/TC-PPO) | A reproducible evaluation of PPO in a partially observable procedural maze |
| [Navis](https://github.com/Adhithyan245/navis) | A local companion for anywhere you go: web app, API and mobile shells |
