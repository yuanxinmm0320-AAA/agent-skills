---
name: openverse
description: >
  Search Openverse (openverse.org) for openly-licensed images and audio
  to use in the user's videos and posts. Use when the user needs free
  music, sound effects, or reference images with a clear license, or when
  looking for new CC-BY music tracks for an episode. The API needs no key
  for anonymous use.
license: MIT
metadata:
  author: WordPress
  version: "1.0.0"
---

# Openverse Search Skill

Openverse is a search engine for openly-licensed media (images + audio),
run by WordPress, formerly Creative Commons' CC Search. Public site:
https://openverse.org. API docs: https://api.openverse.org/v1/.

## API (no key needed)

Base: `https://api.openverse.org/v1/`

- Audio search: `GET /v1/audio/?q=<query>&license=<code>&license_type=commercial&page_size=<n>`
- Image search: `GET /v1/images/?q=<query>&license=<code>&license_type=commercial&page_size=<n>`
- Detail: `GET /v1/audio/<id>/` or `/v1/images/<id>/`

Anonymous rate limits: 20 requests/min, 300/day. Enough for occasional
searches; if it ever hits the limit, register for a free key instead of
retrying in a loop.

## License codes

`by` (CC-BY), `by-sa`, `by-nc`, `by-nd`, `by-nc-sa`, `by-nc-nd`,
`cc0` (public domain), `pdm` (public domain mark).

For the user's videos, prefer `license=by` or `cc0` — CC-BY needs an
attribution line, CC0 needs none. `license_type=commercial` filters to
works cleared for commercial use. Avoid `by-nc` / `by-nd` for video
soundtracks (NC = non-commercial, ND = no derivatives) unless the user
explicitly accepts the restriction.

## What a result gives you

- `url` — direct file link (download it with curl; mp3 for audio,
  jpg for images)
- `title`, `creator`, `license`, `license_version`, `license_url`
- `attribution` — ready-made attribution text, use it verbatim
- `duration` (audio, in ms), `foreign_landing_url` (source page)
- `provider` / `source` — e.g. jamendo, flickr, freemusicarchive

## Workflow for the user

1. Search with an English mood/genre query (e.g. `q=playful`, `q=winter`,
   `q=upbeat instrumental`) and `license=by` (or `cc0`).
2. Download candidates with curl to `~/workspace/jingshui/` and send the
   mp3 files to the user for listening — never send links, he said links
   don't open.
3. When he picks one, record the track title, creator, license and the
   attribution line in the episode script, and put the attribution in the
   copy. Add the track to the "used music" list in MEMORY.md so it is not
   reused for a later episode.
4. Always verify the license on the result itself before using it; the
   search filter is not a guarantee.

## Notes

- Audio quality varies by provider (Jamendo, Free Music Archive, etc.);
  check duration and bit rate before promising a track fits a 30s/70s cut.
- This skill does NOT deploy the Openverse codebase — the public API and
  site are enough. Do not clone the monorepo unless the user asks.
