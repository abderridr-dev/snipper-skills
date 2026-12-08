---
name: snipper-check-source
description: Step 2 of a Snipper run. Checks each shortlisted source's access rules, protection, rate limits and pagination before any script is written, and passes or blocks it.
---

# Snipper: check the source

Run this on every candidate in `source_shortlist.json`. It decides whether the
script in step 3 can use a source, and how to page through it. Use light requests
only: at most 10 requests per source, about 1 per second.

## 1. Permission checks

1. **Terms and license.** Find the API terms or license page. Note the license, the attribution text, commercial use and rate limits.
2. **robots.txt.** `GET /robots.txt` and record whether the paths you need are disallowed. A disallowed path is a **block**.
3. **Official API first.** If the site has a documented API, use it and skip HTML pages.
4. **Auth.** Note whether a key is needed (`TMDB_API_KEY`, `WATCHMODE_API_KEY`…). Keys go in environment variables, never in the script or the output files.

## 1b. When metadata passes

A metadata source **passes** when all of these are true:
- it has public docs or terms,
- the license or terms allow reuse (with attribution if required),
- robots.txt or the API terms allow the endpoints you need,
- it answers without a challenge.

Record the attribution in `ATTRIBUTION.txt`. Don't block a source because its terms don't list every field (covers, descriptions) one by one. Terms that cover the API's data cover the fields it returns. For TMDB, mark `pass` with the note "key required; commercial use needs TMDB's commercial terms" when no key is set, and continue with the next source.

## 2. Protection checks: detect, never bypass

Make one plain request with an honest User-Agent, like `GIBY-Snipper/1.0 (+contact URL)`. Then read the result:

| Signal | Meaning | Verdict |
|---|---|---|
| `cf-mitigated: challenge` header, a "Just a moment…" page, or `/cdn-cgi/challenge-platform` | Cloudflare bot challenge | **block** |
| CAPTCHA, hCaptcha, Turnstile, reCAPTCHA | Human check | **block** |
| 401 or 403 without a documented key | Not allowed | **block** |
| Login or paywall | Needs an account | **block**, unless the company owns that account and the terms allow automated access |
| Encrypted or obfuscated responses, signed tokens from an app | Private API | **block** |
| `429`, `Retry-After`, `X-RateLimit-*` | Rate limit | **pass**. Record the limits and respect them |
| Plain Cloudflare CDN headers (`server: cloudflare`, `cf-ray`) and a normal 200 | Just a CDN | **pass** |

A protection is the site saying no to automated access. Don't use headless-browser
stealth, cookie or token replay, rotating proxies or IPs, or spoofed browser
fingerprints to get through. When a source is blocked, go back to step 1 for another
candidate, or ask the site owner for API access.

## 3. Pagination and data shape

Fetch the first two pages and record how paging works:

| Pattern | How to recognise it | Script setting |
|---|---|---|
| Page number | `?page=0`, `?page=1` (TVmaze `/shows?page=N` gives 404 at the end) | `page_param`, `start`, `stop_on: 404 or empty` |
| Offset/limit | `?offset=20&limit=20` (Kitsu `page[offset]`, `page[limit]`) | `offset_param`, `limit_param`, `max_limit` |
| Cursor | `next` / `cursor` field in the JSON | `cursor_field` |
| Link header | `Link: <…>; rel="next"` | `follow_link_header: true` |
| Search only | No full listing, only `?q=` | `mode: search`, seeded with a title list |

Also record: the response type (JSON or HTML), the IDs to use, where the cover, description,
genres, year, cast and episodes are, and the total count if given.

## 4. Video link check (when the source supplies `servers`)

For 3 sample URLs, run `HEAD` or a ranged `GET`:
- A video file must answer `200` or `206` with `content-type: video/*`.
- HLS must answer with `application/vnd.apple.mpegurl` and start with `#EXTM3U`.
- A player or watch page must answer `200` and not say the video is gone.

These are the same rules GIBY's Video check uses, so a source that fails here will fail there.

## 5. Output

Write `source_report.json`, one entry per candidate:

```json
{
  "name": "TVmaze",
  "verdict": "pass",
  "license": "CC BY-SA 4.0",
  "attribution": "Data from TVmaze (https://www.tvmaze.com), CC BY-SA 4.0",
  "robots_ok": true,
  "auth": "none",
  "protection": "none",
  "rate_limit": "20 calls / 10 s",
  "pagination": {"type": "page", "param": "page", "start": 0, "stop_on": "404"},
  "endpoints": {
    "list": "https://api.tvmaze.com/shows?page={page}",
    "search": "https://api.tvmaze.com/search/shows?q={q}",
    "detail": "https://api.tvmaze.com/shows/{id}?embed[]=episodes&embed[]=cast"
  },
  "fields": {"id": "id", "title": "name", "cover_url": "image.original", "description": "summary (strip HTML)", "genres": "genres", "year": "premiered[:4]", "status": "status"},
  "video_check": "not applicable",
  "notes": ""
}
```

Pass only the `pass` sources to `snipper-build-catalog`. If every candidate is blocked, stop and report that. Don't build a script.
