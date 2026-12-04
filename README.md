# episode-finder-data

Episode data for the **7 Minute Leadership Podcast Episode Finder** on
[paulfalavolito.com](https://paulfalavolito.com).

`episodes.json` is a plain JSON array with one entry per episode
(fields: `n` episode number, `t` title, `d` date, `x` full script text,
`u` Spreaker listen URL). The Episode Finder embed on the website
fetches this file over HTTPS and searches it in the visitor's browser.

The file is regenerated and pushed automatically every night after the
new episode publishes, so the finder stays current on its own. The
embed snippet installed on the website never changes; only this data
file is refreshed.

Served via GitHub Pages:
https://pfalavolito.github.io/episode-finder-data/episodes.json
