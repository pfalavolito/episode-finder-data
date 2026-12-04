# episode-finder-data

Episode data for the **7 Minute Leadership Podcast Episode Finder** on
[paulfalavolito.com](https://paulfalavolito.com).

The Episode Finder embed on the website fetches `episodes-index.json`,
which lists the data part files (`episodes-part-1.json`,
`episodes-part-2.json`, and so on). Each part is a plain JSON array with
one entry per episode (fields: `n` episode number, `t` title, `d` date,
`x` full script text, `u` Spreaker listen URL). The finder downloads
every part and searches the combined list in the visitor's browser.

The data is regenerated and pushed automatically every night after the
new episode publishes, so the finder stays current on its own. The
embed snippet installed on the website never changes; only these data
files are refreshed.

Served over HTTPS from this repository (GitHub Pages is not enabled;
the finder reads the files at these URLs):
https://raw.githubusercontent.com/pfalavolito/episode-finder-data/main/episodes-index.json
