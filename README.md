# GeckoTV plugins

Fixed builds of [CloudStream](https://github.com/recloudstream/cloudstream) extensions whose sites changed
before the original was updated. Repository URL for CloudStream-compatible apps:

```
https://raw.githubusercontent.com/Eldar7/geckotv-plugins/main/repo.json
```

| Plugin | Original | What is fixed |
|---|---|---|
| CuevanaProvider | [redblacker8/storm-ext](https://github.com/redblacker8/storm-ext) | episode pages moved to `/episodio/<name>-temporada-<s>-episodio-<e>`; the old path gave 404, so series had no links |
| PelisplusHDProvider | [redblacker8/storm-ext](https://github.com/redblacker8/storm-ext) | embed69 asks an Altcha proof of work before Voe; the plugin solves it in one thread (about a minute on a slow TV box). In an app that offers a faster solver on every core (GeckoTV), the plugin uses it; in any other app the original loop runs unchanged |
| OndaSpanish | [kotlinsyd/plaviohd](https://github.com/kotlinsyd/plaviohd) | asks the PlavioHD addon with languages (multi, es, mx) via the configure page's link form; the `/c/<token>` link carries none, the addon keeps only multi/en by default, so this Spanish-only source gave no streams |

Versions are the original's version × 100 + our revision (15 → 1501), so an app keeps this build until a newer
one is published here. The plugin list (`files/plugins-<hash>.json`) is signed (`.sig` next to it, ECDSA P-256 over the file,
base64 DER) and lists every file's SHA-256. Published files never change content (their names carry the
hash); only `repo.json` moves to the new list, so a cached copy of any file still matches its signature.

All credit for the plugins goes to their authors; only the fix is ours.

## Marks: intros and end credits

`marks/<IMDb id>.json` says where the intro and the end credits of an episode are. GeckoTV
reads these files first, then public databases. The fields of a segment are those of
[SkipDB](https://skipdb.tv): `imdb_id`, `media_type`, `season`, `episode`, `segment_type` (`intro`, `outro`),
`start_ms`, `end_ms`, `duration_ms` (length of the file the mark was made on).

Season and episode numbers are those of rezka, where the marks were made; other catalogs may number a series
differently (each file says so in `numbering`). The marks are found by comparing the sound of neighbouring
episodes and checked against frames.

The intro and credits files in `marks/` are available under the [Open Database License 1.0](https://opendatacommons.org/licenses/odbl/1-0/).

`marks/<IMDb id>.animals.json` lists the animals of each episode, `dict/animals.json` their names (ru, en, es),
keyed by Wikidata id. The lists come from
[Wikipedia](https://en.wikipedia.org/wiki/List_of_Wild_Kratts_episodes) and are under
[CC BY-SA 4.0](https://creativecommons.org/licenses/by-sa/4.0/); names are checked by hand. Episodes of one season can be
numbered differently from one voice-over to another, so each episode says its number per voice (`voices`).
