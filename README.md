# HitReg Demo Scene Assets

Third-party CC0 art (models, textures, audio) used by the HitReg Engine
playground demo scenes. Kept out of the [engine repo](https://github.com/Dirly/HitregEngine)
so it stays free of binary bloat.

## Install

From the engine repo root:

```
git clone https://github.com/Dirly/HitregDemoScene.git /tmp/hitreg-demo-assets
cp -r /tmp/hitreg-demo-assets/assets/* apps/playground/assets/
```

(or just download/copy `assets/` on top of `apps/playground/assets/`). The
paths mirror `apps/playground/assets/{models,textures,audio}` exactly, so a
copy-over is all that's needed — those folders are gitignored in the engine
repo.

## Credits

See `assets/models/CREDITS.md` for per-pack attribution (Quaternius, KayKit,
three.js examples — all CC0 / free-to-use).
