---
name: snipper-find-source
description: Step 1 of a Snipper run. Turns a content request, app link, keywords, covers, or reference catalog URLs into a ranked shortlist of websites and APIs to build the catalog from.
---

# Snipper: find the source

> **The reference app defines the target, not the source to prove.** An App Store link, approved niche or supplied screenshot defines the niche, language and layout. Do not require evidence that a candidate is the app's own backend. Before broad web search, inspect supplied reference websites: request the homepage, one category/listing page, one title detail page and one episode/season page when publicly available. Record observed URL patterns, fields, language, layout and access result. This verifies catalog shape only; it does not verify ownership of films, series or streams.

Every report must end with at least one **collection option** when a candidate passes the source checks. If none passes, say so plainly and list the exact blocking check; never invent an approved source.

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

## 1b. Reference-first source discovery

Start with the user-provided reference URLs, if any. Do not substitute a generic metadata API merely because it is easier to call. Use the reference sites to define the desired source shape.

1. Fetch the homepage and one category page. Record whether the site has poster cards, category navigation, search, filters, pagination, newest sections and Arabic/English or RTL/LTR presentation.
2. Fetch one title page and one season/episode page when available. Record URL templates and observed fields for title, cover, synopsis, genres, year, cast, season, episode, thumbnail and watch-page links.
3. Add supplied sites as `reference_only` until step 2 verifies terms, robots, protection and rights. Never treat a working player or complete episode list as proof of authorization.
4. Search for additional sites with the same shape in the audience's language. Prefer rights-holder, licensed, public-domain, official broadcaster or company-owned catalogs.
5. Pass the observed field map and URL patterns to steps 2 and 3. A source can be used for metadata only when its terms allow reuse; a `reference_only` site is never a build input.

The run must report the reference inspection result and cannot claim a source is approved solely because it resembles the supplied sites.

## 2. Search in the audience's language

Search the web the way a viewer in that market would, **in their language**, aimed at free platforms that are legal. Run 5 to 10 queries per request, using the title list or the niche:

| Market | Example queries |
|---|---|
| Arabic | `مسلسلات تركية مترجمة القناة الرسمية يوتيوب`, `مشاهدة [اسم المسلسل] مجانا شاهد`, `أفلام مجانية قانونية` |
| Portuguese (BR) | `assistir [título] grátis oficial`, `animes dublados grátis Pluto TV`, `canal oficial anime YouTube` |
| Indonesian | `nonton [judul] gratis resmi`, `drama korea gratis Vidio`, `film gratis legal` |
| English | `watch [title] free official`, `[title] Tubi`, `[title] full episode official channel` |
| Turkish / Korean / Spanish… | The same pattern: "watch free" + "official", or the platform name |

Add regional catalog terms and rights-holder terms to the queries, such as `official`, `licensed`, `broadcaster`, `free with ads`, `watch page`, `category`, `episodes`, `مترجم`, and `مسلسلات`. Search for metadata and catalog structure, like `[niche] category episodes`, `[niche] list`, and official broadcaster catalogs. Do not use a site's search ranking, player, or downloadable file as evidence that it is licensed.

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
      "name": "Reference-style regional catalog",
      "base_url": "https://example.com",
      "role": "reference_only",
      "license": "unverified",
      "attribution": "",
      "why": "Has the requested category pages, poster cards, title pages and episode navigation",
      "usage": "structural_reference",
      "reference_match": {"language": 2, "discovery": 2, "visual_catalog": 2, "detail_model": 2, "episode_model": 2, "notes": "Use for information architecture only until rights, terms and automated access are verified."}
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
