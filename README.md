# sweetpoints DSH plugins

A public plugin index for DeepSeek Harness, served as `market.json`.

One index lists every sweetpoints bundle. Plugin repositories do not carry their own `market.json`;
adding a plugin means appending one entry here, not creating another index.

Add it in DSH: **Plugins → Discover → add index**, then paste:

```
https://raw.githubusercontent.com/sweetpoints/dsh-plugins-market/main/market.json
```

## Listed bundles

| Bundle | Repository |
|---|---|
| `@sweetpoints/dsh-novel-workbench` — 长篇小说工作台 | <https://github.com/sweetpoints/dsh-novel-workbench> |

## Adding a release

Append a `versions` entry to `market.json` with the bundle `version`, a `publishTimestamp` (Unix seconds), and the `source.commit` of the tagged/pushed revision.
