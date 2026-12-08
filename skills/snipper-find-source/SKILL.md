---
name: snipper-find-source
description: Step 1 of a Snipper run. Turns a content request, app link, keywords, covers, or reference catalog URLs into a ranked shortlist of websites and APIs to build the catalog from.
---

# Snipper: find the source

> **The goal is not to work out the reference app's own data source.** An App Store or approved-niche app (such as HiTV) only defines the target catalog: niche, language and layout. Never require evidence that a candidate is "the app's source". Every report must end with at least one **collection option** whenever a default source answers. For TV, drama and anime niches, that option is TVmaze (or Kitsu for anime), even if its coverage of the niche is uneven. Note how many titles it returned, and put sources that need a key (TMDB) or manual downloads (KOFA) under `manual_options`. Never let them replace the option.

> **Do this first, before any web search.** For any drama, series or TV niche, actually call TVmaze. These endpoints are public, unauthenticated HTTPS GETs:
> 1. `curl -s "https://api.tvmaze.com/schedule/web?date=$(date +%F)&country=KR"` and `curl -s "https://api.tvmaze.com/schedule?country=KR&date=$(date +%F)"`. Use the niche's country code. A regional niche like "Asian drama" means running every code in it (`KR`, `CN`, `JP`, `TW`, `TH`), and a niche picked from the approved list with no keywords works the same way. Try earlier dates until you have enough `type: "Scripted"` shows.
> 2. `curl -s "https://api.tvmaze.com/shows/<id>?embed[]=episodes&embed[]=cast"` for one of those shows.
> 3. Put the **observed** field names and one sample value for each (`name`, `image.original`, `summary`, `genres`, `premiered`, `_embedded.episodes[].season/number/name/url/image`) in the report. That observed response is the verification. TVmaze is CC BY-SA 4.0, and that covers covers and summaries with attribution, so offer it as a **collection option**.
> 4. Only if these calls fail, say which call failed and with which HTTP status, then go on to other sources.


Use this first, every time Snipper is asked to research a catalog. The output feeds
`snipper-check-source` (step 2) and then `snipper-build-catalog` (step 3).

When the request includes example websites or a screenshot, treat them as **structural references**. Match their catalog shape—language, category pages, poster/card grids, search, pagination, title pages, seasons and episodes—not their branding or copied content. A reference site is not automatically an approved metadata or video source.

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
| `reference_urls` | Example catalog websites supplied by the user; use them to infer layout and discovery patterns |

If the input is an App Store or Google Play link, read the store page only to infer the niche, language and type. Never use the app's own backend as a source.

If the user supplies URLs such as `astvdrama.net`, `babdrama.com`, `cimalight.co`, `cimanow.cc`, or `cineby.tech`, record them under `reference_examples` and inspect only their public catalog structure. Do not assume that they own the listed works, and do not place their stream, download, iframe, or file-host links in `servers` unless a rights check verifies authorization. If rights cannot be verified, label the site `reference_only` or `metadata_only`, state why, and continue looking for legal sources with a similar catalog shape.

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

## 3b. Match a reference catalog shape

When `reference_urls` or a screenshot is present, add a short structural comparison for each serious candidate. Check for:

| Shape feature | What to record |
|---|---|
| Language and direction | Arabic, English, bilingual, RTL/LTR |
| Discovery | Search, genre/category pages, filters, pagination, newest/recent sections |
| Visual catalog | Poster/card grid, cover ratio, badges for year/quality/language |
| Detail model | One title page with synopsis, genres, year, cast, trailer and related titles |
| Episode model | Seasons, episode numbering, thumbnails, episode pages and watch-provider links |
| Delivery | Official player/embed, external watch-provider link, trailer-only, or no player |

Score structural similarity separately from legality. A site can be a strong visual/catalog reference and still be rejected for video use. Put `reference_match` on each candidate with a 0–2 score for `language`, `discovery`, `visual_catalog`, `detail_model`, and `episode_model`, plus a one-sentence `notes` value. Never recommend copying a site's HTML, artwork, text, branding, or protected catalog data; reproduce the information architecture only.

## 4. Output

Write `source_shortlist.json` and stop:

```json
{
  "request": {"content_type": "show", "niche": "Korean dramas", "language": "en", "category_name": "Korean dramas", "count": 100, "needs_video": false},
  "reference_examples": [
    {"url": "https://example.com/category/shows", "role": "structural_reference", "notes": "Poster grid, category navigation, title pages and episode lists; not approved for servers without rights verification"}
  ],
  "candidates": [
    {
      "rank": 1,
      "name": "TVmaze",
      "base_url": "https://api.tvmaze.com",
      "role": "metadata",
      "license": "CC BY-SA 4.0",
      "attribution": "Data from TVmaze (https://www.tvmaze.com), CC BY-SA 4.0",
      "why": "Has full episode lists and covers for Korean dramas, with no key needed",
      "usage": "metadata",
      "reference_match": {"language": 1, "discovery": 1, "visual_catalog": 1, "detail_model": 2, "episode_model": 2, "notes": "Strong structured metadata; a separate frontend can reproduce the requested catalog shape."}
    },
    {
      "rank": 2,
      "name": "YouTube official channels",
      "role": "servers",
      "license": "Embed per YouTube terms",
      "why": "Official trailers for each title",
      "usage": "official_trailer",
      "reference_match": {"language": 1, "discovery": 0, "visual_catalog": 0, "detail_model": 0, "episode_model": 0, "notes": "Useful for lawful playback links, but not a replacement for a catalog frontend."}
    }
  ],
  "rejected": [
    {"name": "example-free-site.tv", "reason": "Hosts unlicensed copies"}
  ]
}
```

Include for each candidate the queries that found it, and its score sheet (`scores`). Next: run `snipper-check-source` on every candidate.
