# Attractive

Attractive is a short-video recommendation engine designed to adapt a feed as someone watches, likes, or skips videos. The first prototype will use a Go HTTP service and a small, playable catalog so that each ranking decision is easy to inspect.

## How it works

1. Start with popular videos and add candidates that match the viewer's interests.
2. Remove duplicates and videos already shown. Rank the rest by popularity and tag preference.
3. Record an impression when playback starts on screen. Use watch time and likes to update the next feed.

For example, finishing a football clip can move another football clip above a more popular travel video. Fetching a clip in advance leaves the viewer's history untouched.

**Status** — v0.1 is specified and awaiting implementation. The [prototype specification](docs/specification-v0.1.md) defines the API and acceptance tests. The [system design](docs/design.md) covers the path to offline training and online inference.
