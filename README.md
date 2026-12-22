# 1001AOTY
Plugin that connects the 1001 List to the AOTY with a 3 step install. This will let you see the average rating on AOTY for albums from either your personal history page or the full list of 1001 book albums on the website. Also works with the user list. 

1. Install [Tammonkey](https://www.tampermonkey.net/).
2. Open `https://raw.githubusercontent.com/DrKanyeWest/1001-albums-aoty/main/1001-albums-aoty.user.js` (or copy `1001-albums-aoty.user.js` from the repo) and click **Install**.
3. Make sure `@grant GM_xmlhttpRequest` and `@connect www.albumoftheyear.org` remain intact.

## Customizing Overrides & Blocks

- **`MANUAL_OVERRIDES`**: Pin exact AOTY URLs (or optional `{ url, score }`) keyed by normalized `artist|||album`.
- **`BLOCKED_URLS`**: Evict and skip known bad matches (wrong format, video, or spam).

## Notes & Limitations

- Requests are fetched client-side from `www.albumoftheyear.org`; heavy or rapid re-checks can trigger rate limits or temporary misses.
- Use responsibly and in accordance with both sites' terms of service.
