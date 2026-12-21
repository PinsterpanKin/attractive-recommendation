# Short-video feed specification v0.1

Status — proposed implementation contract.

## Scope

Run one Go process with an in-memory catalog, per-user state and a minimal browser player. Support a demo user switcher, playback, like, swipe and a visible list of ranked IDs and scores. Use local clips with documented redistribution rights. Reset all user state on restart.

Defer authentication, durable storage, pagination, event queues, model training and video processing. User IDs are demo identifiers.

## Public interface

All responses use JSON. Errors return `{"error":"code"}`. IDs are positive decimal integers up to 2147483647. Reject missing or invalid fields, duplicate query parameters, malformed JSON, unknown fields and unsupported event types with 400 `invalid_request`. Reject unsupported methods with 405 `method_not_allowed`. Failed requests leave state unchanged.

### GET /api/v1/feed?user_id=42&limit=2

Require user_id. Limit defaults to 10 and accepts integers from 1 through 50. Return 200 with up to limit items. Example using the acceptance fixture after video 1 has been liked and completed:

```json
{
  "user_id": 42,
  "items": [
    {"video_id": 3, "url": "/clips/3.mp4", "duration_ms": 10000, "score": 7},
    {"video_id": 2, "url": "/clips/2.mp4", "duration_ms": 10000, "score": 6}
  ]
}
```

### POST /api/v1/events

Send one JSON object per request. These three example requests describe a single viewing. The client generates a unique event_id for each action and reuses it on retry. Use 1–64 ASCII letters, digits, underscores or hyphens.

```jsonl
{"event_id":"e1","user_id":42,"video_id":1,"type":"impression"}
{"event_id":"e2","user_id":42,"video_id":1,"type":"like"}
{"event_id":"e3","user_id":42,"video_id":1,"type":"watch_end","watch_ms":9500}
```

Only watch_end accepts and requires watch_ms, an integer from zero through the catalog duration inclusive. Return 200 with `{"applied":true}` on first acceptance or `{"applied":false}` for an identical retry.

## Behavior

1. A feed read has no side effects. Start unknown users with zero affinity for every tag. Union the popularity list and matching tag lists by video ID. Scan the full small catalog for popularity. Exclude all impressed videos and sort by descending score, then ascending video ID. Return an empty items array when exhausted.
2. The player sends impression when the active video first plays in view. Wait for acknowledgement before sending dependent actions. Send like on the first tap and watch_end once on swipe or natural end, whichever occurs first. Count active playback time only, excluding pauses and buffering. Cap at duration. Refresh the feed after the final acknowledgement.
3. After validating request shape, check event_id globally. An identical parsed payload is a retry. A changed payload under an accepted ID returns 409 `event_conflict`. Unknown videos return 404 `video_not_found`. Out-of-range watch_ms returns 400 `invalid_request`.
4. Require an impression before like or watch_end, otherwise return 409 `missing_impression`. Allow each type once per user/video pair. A second event of the same type with a fresh ID returns 409 `already_recorded`. Like and watch_end may arrive in either order. Only accepted events reserve IDs.
5. Apply each delta to every tag of the video. Like adds 2. For watch_end, add 1 if at least 90% was watched, subtract 1 if less than 20% was watched, otherwise add zero. Compare integer products to avoid rounding. Impression contributes zero. These weights are initial heuristics.

For a video, **score = popularity + sum of the user's affinities for its tags**. Scores may be negative. Popularity stays fixed during a run.

## Data structures and invariants

- Catalog keyed by video ID, sorted popularity list and tag-to-video index. Reject startup on duplicate IDs, missing local clips, nonpositive duration, popularity outside integer 0–10, or empty or duplicate tags within a video. Require at least one tag per video.
- Per user, store tag affinities and an action set per video. Store accepted payloads by event ID. Use signed 64-bit scoring and duration arithmetic with duration capped at 24 hours.
- Apply deduplication, action checks, history and affinity updates atomically. Each feed reads a consistent snapshot. A read following acknowledgement observes the update. Users share only the catalog and global event ID namespace.

## Acceptance tests

Use four 10-second clips with one tag each. Reset before each case. Example URLs follow the pattern `/clips/{id}.mp4`.

| ID | Tag | Popularity |
|---|---|---:|
| 1 | football | 8 |
| 2 | travel | 6 |
| 3 | football | 4 |
| 4 | music | 4 |

| Case | Action | Expected |
|---|---|---|
| A01 | Read twice as a new user | Both return [1, 2, 3, 4]. Limit 2 returns [1, 2] |
| A02 | Impress 1, then read | [2, 3, 4]. Prefetched 2 remains eligible |
| A03 | Submit the three example events | [3, 2, 4] with scores [7, 6, 4]. Another user still gets A01 |
| A04 | Impress 1 and end at 1999, 2000, 8999 or 9000 ms in separate runs | Video 3 scores 3, 4, 4 or 5 respectively |
| A05 | Retry e2 after A03, then reuse e2 for video 2 | false, then 409 event_conflict. Score stays 7 |
| A06 | Like before impression, then impress and retry the like | 409 missing_impression, then both writes succeed |
| A07 | Concurrent identical impressions, then another impression with a fresh ID | Exactly one true, remaining retries false, fresh ID returns 409 already_recorded |
| A08 | Limit 0 or 51, negative watch time, 10001 ms, invalid ID or malformed JSON | 400, no state change |
| A09 | Impress unknown video 99, then impress all four valid videos | 404, then an empty feed after four successful writes |
| A10 | Match 3 via both popularity and football | One entry for 3. Equal scores use ascending ID |
| A11 | Load duplicate video IDs or a missing clip | Startup fails before serving |
| A12 | End playback before like after impression | Same final result as A03 with identical watch time |

Run unit and HTTP integration tests under Go's race detector. Demonstrate A01–A03 in the browser, including the ranking before and after feedback. Verify that pausing or preloading alone creates no extra events.
