# Attractive system design

The first milestone is a feed whose response to a single viewing can be reproduced. Later milestones introduce learned ranking and persistent feedback behind the same HTTP endpoints. The [v0.1 specification](specification-v0.1.md) governs prototype behavior.

## Request and feedback flow

```mermaid
flowchart TD
    Player[Browser player] -->|GET feed| API[Go HTTP handlers]
    API --> Retrieve[Popularity and tag retrieval]
    Catalog[Video catalog] --> Retrieve
    Retrieve --> Filter[Deduplicate and exclude impressions]
    Filter --> Rank[Score and select top K]
    Rank -->|Ranked clips| Player
    Player -->|POST event| Validate[Validate and deduplicate]
    Validate --> State[History and tag affinities]
    State -->|Snapshot| Retrieve
    State --> Filter
    State --> Rank
```

Keep the catalog immutable. Use a single lock for mutable state in v0.1. Copy the relevant user's history and affinities under a read lock, then release it before sorting or sending data. Serve media from a local static directory. Avoid holding a state lock during playback or network I/O.

A feed response can contain clips the player never displays. Recording exposure at visible playback keeps prefetching from consuming unseen inventory. A single impression per user and video simplifies the demo. Supporting repeat views later requires an impression ID linking each action to its viewing.

## Retrieval and ranking

The prototype scans every video. Tag lookup identifies matches but adds no unique inventory while the popularity list includes everything. Full sorting costs O(N log N) for N videos with bounded tag counts. This gives us a reference implementation for testing faster retrieval later.

As the catalog grows, bound each source separately, add item-based collaborative filtering and measure candidate recall before truncating further. Keep source attribution during deduplication. Evaluate vector retrieval and creator diversity only after establishing a baseline.

## Offline learning and online inference

Use Python to process timestamped exposure logs. Keep public experiments separate from the playable demo catalog. Record dataset version, permitted use, time cutoffs, sampling rules and label definitions. Train first on a binary completion target where duration and watch time are available. Exclude missing outcomes and build features from earlier events only.

Compare popularity, ItemCF and logistic regression on the same chronological split. Measure Recall@100 for retrieval and NDCG@10 for ranked lists with held-out positive interactions. Report eligible user counts, candidate construction and exposure bias. Offline results alone cannot establish live engagement gains.

Export feature order, normalization parameters, weights, intercept and schema version together. Go validates the bundle and compares predictions against shared Python fixtures before activation. Keep the last valid model on load failure and use the rule scorer if none exists. Deploy a model to the demo only when its input features can be reproduced there.

## Persistent serving and failure handling

MySQL will own accepted events and versioned user profiles. Commit event uniqueness, profile changes and version increments in one transaction. Cache feeds in Redis by user, profile version, catalog version, scorer version and limit. Resolve the current version from authoritative state before lookup. Expire old keys and bypass Redis on timeout. Reject failed writes without acknowledging them so clients can retry safely.

Add an outbox and Redis Streams when asynchronous consumers are needed for analytics or feature updates. Deduplicate deliveries by event ID and keep the immediate feedback path synchronous.

## Milestones and evidence

| Milestone | Verification | Demonstration |
|---|---|---|
| v0.1 Feed | Contract cases and race detection | Show two profiles and a rank change after feedback |
| v0.2 Learning | Time split, baseline metrics and Python/Go prediction parity | Replay one held-out ranking with both scorers |
| v0.3 Storage | Restart, concurrent retries, Redis outage and load tests | Show retained history and compare cold and warm p50, p99, QPS and errors |
| v0.4 Retrieval | Remove each candidate source in turn and measure quality and latency | Inspect source contributions to a single feed |
