kynix twitter archive

## Static archive and downloads

- Browse publication months under /archive/ or search at /search/. Search URLs can be shared with the q, year, month, and type query parameters.
- Individual tweet permalinks live under /tweet/<id>/. Capture links identify the exact source record when a tweet ID appears more than once.
- /data/manifest.json lists monthly JSON and plain-text exports. /data/all-tweets.jsonl contains all captures. /llms.txt and /sitemap.xml help automated readers discover the archive.

Run the following from this repository with Python 3.9 or newer after adding or changing source tweet records. Include the regenerated files when publishing the archive.

    python3 tools/build_public_archive.py
    python3 -m http.server 8000

Open http://localhost:8000 to preview. The generator reads per-tweet JSON under tweet_archive, including saved conversation context outside the homepage feed. It writes static views and exports in place and preserves the source JSON, feed, and media. Publication months use UTC. Exports retain the original recorded timestamp, with capture time recorded separately.
