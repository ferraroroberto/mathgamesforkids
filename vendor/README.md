# vendor

Third-party scripts served from this repo instead of a CDN, so the page runs exactly the bytes reviewed here.

| File | Source | Version | Licence |
|---|---|---|---|
| `tailwindcss-3.4.17.js` | `https://cdn.tailwindcss.com/3.4.17` (the Tailwind Play script) | 3.4.17 | MIT |

The Tailwind CDN sends no CORS header, so a browser cannot check a subresource-integrity hash on it. Serving the pinned file locally is the only way to pin its bytes. To upgrade, download the new pinned version, replace the file, update the `<script>` tags in `games/tetris.html` and `games/birds_vs_robots.html`, and update this table.
