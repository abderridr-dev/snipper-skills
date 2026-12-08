---
name: snipper-find-source
description: Step 1 of a Snipper run. Turns a content request (niche, app link, keywords, covers) into a ranked shortlist of websites and APIs to build the catalog from.
---

# Snipper: find the source

> **Do this first, before any web search.** For any drama, series or TV niche, actually call TVmaze. These endpoints are public, unauthenticated HTTPS GETs:
> 1. `curl -s "https://api.tvmaze.com/schedule/web?date=$(date +%F)&country=KR"` and `curl -s "https://api.tvmaze.com/schedule?country=KR&date=$(date +%F)"`. Use the niche's country code. A regional niche like "Asian drama" means running every code in it (`KR`, `CN`, `JP`, `TW`, `TH`), and a niche picked from the approved list with no keywords works the same way. Try earlier dates until you have enough `type: "Scripted"` shows.
> 2. `curl -s "https://api.tvmaze.com/shows/<id>?embed[]=episodes&embed[]=cast"` for one of those shows.
> 3. Put the **observed** field names and one sample value for each (`name`, `image.original`, `summary`, `genres`, `premiered`, `_embedded.episodes[].season/number/name/url/image`) in the report. That observed response is the verification. TVmaze is CC BY-SA 4.0, and that covers covers and summaries with attribution, so offer it as a **collection option**.
> 4. Only if these calls fail, say which call failed and with which HTTP status, then go on to other sources.


Use this first, every time Snipper is asked to research a catalog. The output feeds
`snipper-check-source` (step 2) and then `snipper-build-catalog` (step 3).

## 1. Read the request

Pull these out of the request, the app link, or the pasted covers. Ask only for what is missing and blocking:

| Field | Example |
|---|---|
| `content_type` | `movie` or `show` (anime and dramas count as `show`) |
| `niche` | Korean dramas, Turkish series, anime, classic films, documentaries |
| `language` / `region` | ar, en, pt-BR / MA, US, BR |
| `category_name` | The name the app shows, e.g. "Asian series" |
| `count` | How many titles (default 100) |
| `needs_video` | Do the units need playable `servers`, or is metadata plus trailer enough? |

If the input is an App Store or Google Play link, read the store page only to infer the niche, language and type. Never use the app's own backend as a source.

## 1b. Default sources: start here, don't stop early

For metadata, always try these first, before searching the web. Each one has a public API with published terms, so it **counts as approved for metadata** once step 2 confirms it responds. Don't ask for per-field or per-record license proof beyond its published terms.

| Niche | Default metadata source | How to filter |
|---|---|---|
| Korean, Japanese, Chinese, Thai or Turkish dramas, any TV show | TVmaze (CC BY-SA 4.0, no key) | `GET https://api.tvmaze.com/search/shows?q=<term>` or page `/shows?page=N`, then keep shows where `network.country.code` or `webChannel.country.code` is `KR`, `JP`, `CN`, `TH` or `TR` |
| Anime | Kitsu API (no key), Jikan | Kitsu `/api/edge/anime?filter[text]=` or sort by `-userCount` |
| Movies | Wikidata SPARQL (CC0), TMDB if a key is set | Wikidata: films by country, genre and year |
| Arabic titles and descriptions | Wikidata labels in `ar`, TVmaze plus Wikipedia (ar) | Join on the title or the Wikidata ID |

A source that covers more than the niche, like a general TV index, is **not** a reason to reject it. Filter it down to the niche.

### Ready recipe: Korean (or any country's) dramas from TVmaze

This mapping is already worked out, so mark it as the validated collection option and pass it to step 3:

1. **Collect show IDs for the country.** For each of the last 60 days, call:
   - `GET https://api.tvmaze.com/schedule?country=KR&date=YYYY-MM-DD` (TV networks), and
   - `GET https://api.tvmaze.com/schedule/web?date=YYYY-MM-DD&country=KR` (streaming).

   Keep `show` (or `_embedded.show`) where `type == "Scripted"`, and remove duplicates by `id`. Change the country code to `JP`, `CN`, `TH`, `TR` or another for other niches. To add older titles, use `GET /search/shows?q=<title>` with a seed list and keep results whose `network.country.code` or `webChannel.country.code` matches.
2. **Get the details.** `GET https://api.tvmaze.com/shows/{id}?embed[]=episodes&embed[]=cast`
3. **Map the fields:**
   - `id` = `"tvmaze-{id}"`, `title` = `name`, `url` = `url`
   - `cover_url` = `image.original`, `description` = `summary` with the HTML stripped
   - `genres` = `genres`, `status` = `status`, `year` = `premiered[:4]`, `cast` = `_embedded.cast[].person.name`
   - each episode becomes a unit: `title` = `name`, `season` = `"Season {season}"`, `slug` = `"s{season}e{number}"`, `web_url` = `url`, `thumbnail_url` = `image.medium`, or the cover if there is none
4. **Reuse.** Covers and descriptions come with the API data. Credit them in `ATTRIBUTION.txt` as "Data and images from TVmaze (https://www.tvmaze.com), CC BY-SA 4.0", and link each title's `url` back to TVmaze. Propose them for reuse.
5. **Rate limit.** TVmaze allows at least 20 calls every 10 seconds. Use `--delay 0.6`.

A run **must not end with "no source found"** while a default source covers the niche. If a default source fails step 2, say exactly which check failed.

## 2. Search in the audience's language

Search the web the way a viewer in that market would, **in their language**, aimed at free platforms that are legal. Run 5 to 10 queries per request, using the title list or the niche:

| Market | Example queries |
|---|---|
| Arabic | `مسلسلات تركية مترجمة القناة الرسمية يوتيوب`, `مشاهدة [اسم المسلسل] مجانا شاهد`, `أفلام مجانية قانونية` |
| Portuguese (BR) | `assistir [título] grátis oficial`, `animes dublados grátis Pluto TV`, `canal oficial anime YouTube` |
| Indonesian | `nonton [judul] gratis resmi`, `drama korea gratis Vidio`, `film gratis legal` |
| English | `watch [title] free official`, `[title] Tubi`, `[title] full episode official channel` |
| Turkish / Korean / Spanish… | The same pattern: "watch free" + "official", or the platform name |

Add the names of free, ad-supported platforms for that region to the queries. Examples include YouTube official channels, Tubi, Pluto TV, Plex, Rakuten Viki, Shahid (free tier), Vidio (free tier), Kanopy and broadcaster catch-up sites (TRT, MBC, KBS World, Globoplay). Also do metadata searches, like `[niche] list wiki`, `MyDramaList [niche]`, `elCinema` and `AsianWiki`.

## 3. Open each site and score it

Visit the top results and fill in this sheet for each site:

| Check | What to look for |
|---|---|
| Right content | Covers the requested niche and has enough titles (aim for at least the requested `count`) |
| Same language | Titles, descriptions, and the subtitles or dubbing match `language` |
| Complete data | Covers, descriptions, genres, year, and a full episode list for shows |
| Player works | Open 2 titles and play the first and last episode. Note the player type (YouTube embed, HLS, platform player) |
| Rights holder | The site is the rights holder, a licensed platform, or an official channel. Check the About or legal page and the channel's verified badge |
| Structure | Clean URLs, a listing that pages, IDs in the URL, a JSON API if there is one |

Score each check from 0 to 2, then rank the sites by total score. A site that fails **Rights holder** is listed under `rejected` with the reason, whatever its other scores. That covers free-movie and anime sites that host copies they don't own, and file hosts like streamtape, doodstream, updown or filemoon. Their links never go in `servers`. A site like that may still be used for metadata only, if it allows access.

If no legal site has a player for the niche, say so in the report. Then propose metadata plus official trailers or watch-provider links instead.

## 4. Output

Write `source_shortlist.json` and stop:

```json
{
  "request": {"content_type": "show", "niche": "Korean dramas", "language": "en", "category_name": "Korean dramas", "count": 100, "needs_video": false},
  "candidates": [
    {
      "rank": 1,
      "name": "TVmaze",
      "base_url": "https://api.tvmaze.com",
      "role": "metadata",
      "license": "CC BY-SA 4.0",
      "attribution": "Data from TVmaze (https://www.tvmaze.com), CC BY-SA 4.0",
      "why": "Has full episode lists and covers for Korean dramas, with no key needed"
    },
    {
      "rank": 2,
      "name": "YouTube official channels",
      "role": "servers",
      "license": "Embed per YouTube terms",
      "why": "Official trailers for each title"
    }
  ],
  "rejected": [
    {"name": "example-free-site.tv", "reason": "Hosts unlicensed copies"}
  ]
}
```

Include for each candidate the queries that found it, and its score sheet (`scores`). Next: run `snipper-check-source` on every candidate.
