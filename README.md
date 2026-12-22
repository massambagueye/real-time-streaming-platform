# Real-Time Streaming Platform

**Status: in development · Target architecture and repository structure prepared.** No working deployment or benchmark results are claimed yet.

Develop a local streaming platform for synthetic commercial events. Demonstrate validated ingestion, event-time windows, recoverable processing and a near-real-time analytics dashboard.

## Target architecture

![Target architecture](docs/architecture.png)

[Architecture in French](docs/architecture-fr.png) · [Technical design and acceptance criteria](docs/architecture.md) · [Portfolio](https://massambagueye.github.io/projects/streaming-platform/)

## Repository structure

```text
docs/
src/producer/
src/streaming/
src/serving/
schemas/
infra/
dashboard/
monitoring/
tests/
config/
```

Folder READMEs describe planned responsibilities. Runtime code, dependencies, configuration and execution instructions will be added progressively.

## Implementation roadmap

- [x] Define target architecture and initial folder structure
- [ ] Define event contract and generate synthetic events
- [ ] Bring up Kafka KRaft and persistent topics in Docker Compose
- [ ] Implement Spark validation and Bronze/Silver Delta tables
- [ ] Add event-time windows, deduplication, checkpoint recovery and Gold aggregates
- [ ] Implement PostgreSQL serving upserts and Streamlit dashboard
- [ ] Add lag, throughput, latency and replay/restart tests

## Intended validation

Duplicate events do not inflate metrics within the defined watermark scope; malformed messages reach DLQ; restarts recover from checkpoints; repeated serving writes are idempotent.

## Running locally

This is an initial design scaffold, not yet a runnable application. Follow the roadmap before running services. Do not commit real credentials or private data.

Author: Massamba GUEYE
