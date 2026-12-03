# nflpool — not a game

This folder is not part of Game Night. It is not in the hub, not in `sw.js`, and
nothing here ships to the PWA.

It holds one file the NFL pool (the Retool app at thue--nflpool-2026.retool.app)
needs at a public URL:

- `espn-scoreboard.openapi.json` — a minimal OpenAPI spec for ESPN's public
  NFL scoreboard (`GET /scoreboard?seasontype=&week=`). Retool only lets Claude's
  scheduled tasks call a REST resource that has an OpenAPI spec attached **by
  URL**, so the Retool resource "ESPN NFL scoreboard (scheduled tasks)" points
  here. The nightly week-wrap task uses it to mark finished games final and
  publish the weekly recap.

Served from https://joshthue.github.io/games/nflpool/espn-scoreboard.openapi.json

Whoever controls this file controls the `servers` URL, which is where the pool's
final scores come from — keep it in a repo Josh owns, and never point the Retool
resource at a third-party copy. Never add a `dates` parameter: with it ESPN
returns a stale schedule snapshot instead of live scores.
