# Target architecture — Real-Time Streaming Platform

Design status: in development. All runtime components described here are targets, not verified implementations.

![Architecture](architecture.png)

## Intended data flow

1. A Python simulator emits versioned JSON events with event_id, event_time, event_type, customer_id and amount. Partition by customer_id.
2. Kafka in KRaft mode buffers events. Invalid payloads are routed to an explicit DLQ topic.
3. Spark Structured Streaming persists validated records, deduplicates event IDs with a bounded watermark and computes event-time windows. Keep checkpoints on persistent storage.
4. Delta Lake stores Bronze raw events, Silver validated events and Gold aggregates on persistent local volumes.
5. A separate serving job writes Gold windows to PostgreSQL using idempotent upserts keyed by window and metric; Streamlit reads serving tables.
6. Track consumer lag, processing throughput, freshness and failure counts; target Prometheus/Grafana. Do not claim exactly-once across external sinks without testing.

## Acceptance criteria

Duplicate events do not inflate metrics within the defined watermark scope; malformed messages reach DLQ; restarts recover from checkpoints; repeated serving writes are idempotent.

## Development milestones

- [ ] Define event contract and generate synthetic events
- [ ] Bring up Kafka KRaft and persistent topics in Docker Compose
- [ ] Implement Spark validation and Bronze/Silver Delta tables
- [ ] Add event-time windows, deduplication, checkpoint recovery and Gold aggregates
- [ ] Implement PostgreSQL serving upserts and Streamlit dashboard
- [ ] Add lag, throughput, latency and replay/restart tests
