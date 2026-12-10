# GeckoTV plugins

Fixed builds of [CloudStream](https://github.com/recloudstream/cloudstream) extensions whose sites changed
before the original was updated. Repository URL for CloudStream-compatible apps:

```
https://raw.githubusercontent.com/Eldar7/geckotv-plugins/main/repo.json
```

| Plugin | Original | What is fixed |
|---|---|---|
| CuevanaProvider | [redblacker8/storm-ext](https://github.com/redblacker8/storm-ext) | episode pages moved to `/episodio/<name>-temporada-<s>-episodio-<e>`; the old path gave 404, so series had no links |
| OndaSpanish | [kotlinsyd/plaviohd](https://github.com/kotlinsyd/plaviohd) | asks the PlavioHD addon with languages (multi, es, mx) via the configure page's link form; the `/c/<token>` link carries none, the addon keeps only multi/en by default, so this Spanish-only source gave no streams |

Versions are the original's version × 100 + our revision (15 → 1501), so an app keeps this build until a newer
one is published here. The plugin list (`files/plugins-<hash>.json`) is signed (`.sig` next to it, ECDSA P-256 over the file,
base64 DER) and lists every file's SHA-256. Published files never change content (their names carry the
hash); only `repo.json` moves to the new list, so a cached copy of any file still matches its signature.

All credit for the plugins goes to their authors; only the fix is ours.
