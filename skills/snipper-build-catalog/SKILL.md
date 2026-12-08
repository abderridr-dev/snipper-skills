---
name: snipper-build-catalog
description: Step 3 of a Snipper run. Writes a run_*.py script that fetches from the sources that passed step 2 and outputs an index JSON plus a details folder in the exact GIBY format.
---

# Snipper: build the catalog script

Input: the `pass` sources from `source_report.json` (never `reference_only` or `blocked`). Output: one Python script,
`run_<category_slug>.py`, which the GIBY Runner can start from `~/Desktop/servers/<folder>/`.
Only use sources marked `pass`.

## 1. Output layout (exact)

```
<out>/
├── <category_slug>_index.json          # e.g. korean_dramas_index.json
├── <category_slug>_details/
│   ├── <id>.json                       # one file per title, named by its id
│   └── ...
├── ATTRIBUTION.txt                     # source names, licenses, links
└── main_json_category.json             # entry to paste into the app's main.json
```

## 2. Index file

The key is `movies` for movies and `shows` for shows. Each entry is one line of the catalog:

```json
{
  "total_items": 2,
  "version": "1.0",
  "shows": [
    {
      "id": "approved-source-82",
      "title": "Example title",
      "url": "https://licensed.example.com/title/example-title",
      "cover_url": "https://licensed.example.com/images/example-title.jpg",
      "type": "SHOW",
      "category": "Drama"
    }
  ]
}
```

- `type` in the index: `"movie"` for movies, `"SHOW"` for shows, as in the templates.
- `total_items` is the length of the list.
- The index's `id` must equal the details file name, without `.json`.

## 3. Details file `<id>.json`

```json
{
  "id": "approved-source-82",
  "series": {
    "title": "Example title",
    "url": "https://licensed.example.com/title/example-title",
    "cover_url": "https://licensed.example.com/images/example-title.jpg",
    "description": "Plain text, HTML stripped",
    "genres": ["Drama", "Adventure", "Fantasy"],
    "status": "Ended",
    "type": "SHOW",
    "year": "2011",
    "total_units": "73",
    "cast": ["Peter Dinklage", "Kit Harington"],
    "units": [
      {
        "title": "Winter is Coming",
        "season": "Season 1",
        "slug": "s1e1",
        "web_url": "https://licensed.example.com/title/example-title/season/1/episode/1",
        "video_url": "",
        "servers": [],
        "thumbnail_url": "https://…/episode.jpg"
      }
    ]
  }
}
```

Rules:
- Every key in this example is always present, in this order, and none is ever `null`. Use `""` for missing text and `[]` for missing lists.
- Strings only: `id`, `year` and `total_units` are strings, like `"2011"` and `"73"`.
- **Movie**: `series.type` is `"MOVIE"`, `total_units` is `"1"`, and `units` has exactly one item, with `season: ""` and `slug: "movie"`.
- **Show**: `series.type` is `"SHOW"`, and there's one unit per episode in season then episode order, with `season: "Season N"` and `slug: "s{N}e{M}"`. `total_units` equals `len(units)`.
- `id`: `<source>-<source id>`, lowercase, only `[a-z0-9-]`, and stable between runs.
- `thumbnail_url`: the episode image, or the title's cover if there is none.
- `servers`: a list of `{"name", "url", "quality"}`, using only licensed links from step 2 (public-domain files, official trailers or episodes, official watch pages, the company's CDN). `quality` is `"1080p"`, `"720p"`, `"480p"`, `"trailer"` or `"watch page"`. Leave it `[]` if there's no licensed link. Never fill it with an unlicensed host.
- `video_url`: the first `servers` URL that is a direct video or HLS file, otherwise `""`.

## 4. The script

Write a single self-contained file, using Python 3.10+ with `requests` only:

```
python run_<slug>.py --type show --category "Korean dramas" --limit 100 \
       --out ./output --delay 1.0 [--resume] [--lang en]
```

The options are `--type {movie,show}`, `--category`, `--limit`, `--out`, `--delay` (seconds between calls, at least the source's rate limit), `--resume` (skip ids that already have a valid details file), and `--lang`.

The script must:
1. Read keys from environment variables only, and stop with a clear message if one is missing.
2. Send an honest User-Agent (`GIBY-Snipper/1.0`), respect `--delay` and `Retry-After`, and retry 5xx and 429 up to 3 times with backoff. Stop on 401, 403 or a challenge page, without trying to get around it.
3. Page through the list exactly as `source_report.json` says, and stop at `--limit`.
4. Map fields with a single `to_index_entry()` and `to_details()` function each, following sections 2 and 3.
5. Write files atomically (write `.tmp`, then rename) with `ensure_ascii=False, indent=2`, so Arabic and Korean text stay readable.
6. Write `ATTRIBUTION.txt` and `main_json_category.json`:
   `{"id": "<slug>", "name": "<category>", "index_file": "<slug>_index.json", "details_folder": "<slug>_details"}`
7. Run the validator below at the end, and exit non-zero if it fails.
8. Print progress lines like `[12/100] approved-source-82 Example title (73 units)` for the Runner's live log.

## 5. Validator (include it in every script)

```python
import json, os, re, sys

UNIT_KEYS = ["title", "season", "slug", "web_url", "video_url", "servers", "thumbnail_url"]
SERIES_KEYS = ["title", "url", "cover_url", "description", "genres", "status",
               "type", "year", "total_units", "cast", "units"]
INDEX_KEYS = ["id", "title", "url", "cover_url", "type", "category"]

def validate(out_dir, slug, kind):
    errors = []
    list_key = "movies" if kind == "movie" else "shows"
    idx = json.load(open(os.path.join(out_dir, f"{slug}_index.json"), encoding="utf-8"))
    items = idx.get(list_key)
    if not isinstance(items, list):
        return [f"index has no '{list_key}' list"]
    if idx.get("total_items") != len(items):
        errors.append("total_items does not match the list length")
    ddir = os.path.join(out_dir, f"{slug}_details")
    seen = set()
    for it in items:
        if list(it.keys()) != INDEX_KEYS:
            errors.append(f"index keys wrong for {it.get('id')}")
        i = it.get("id", "")
        if not re.fullmatch(r"[a-z0-9-]+", i) or i in seen:
            errors.append(f"bad or duplicate id {i!r}")
        seen.add(i)
        p = os.path.join(ddir, f"{i}.json")
        if not os.path.exists(p):
            errors.append(f"missing details file {i}.json"); continue
        d = json.load(open(p, encoding="utf-8"))
        s = d.get("series", {})
        if d.get("id") != i or list(s.keys()) != SERIES_KEYS:
            errors.append(f"{i}: id or series keys wrong"); continue
        for k in ("year", "total_units"):
            if not isinstance(s[k], str):
                errors.append(f"{i}: {k} must be a string")
        units = s["units"]
        if kind == "movie" and len(units) != 1:
            errors.append(f"{i}: a movie must have exactly 1 unit")
        if s["total_units"] != str(len(units)):
            errors.append(f"{i}: total_units does not match the number of units")
        for u in units:
            if list(u.keys()) != UNIT_KEYS:
                errors.append(f"{i}: unit keys wrong ({u.get('slug')})")
            for sv in u.get("servers", []):
                if set(sv) != {"name", "url", "quality"}:
                    errors.append(f"{i}: server needs name, url and quality")
        for k, v in s.items():
            if v is None:
                errors.append(f"{i}: {k} is null")
    return errors

if __name__ == "__main__":
    errs = validate(sys.argv[1], sys.argv[2], sys.argv[3])
    print("\n".join(errs) or "valid")
    sys.exit(1 if errs else 0)
```

## 6. Before handing it over

Run the script with `--limit 3` first, check that the validator prints `valid`, and open one details file to read it. Then run the full count. Report the number of titles, how many have `servers`, the source and license, and the output path.
