# Wee Woo Run — published WebGL builds

GitHub Pages serves this branch. Game source remains on `main`.

- Current release: `releases/2026-12-07-3a7b560/`, built with Unity 6000.3.23f1 from source commit `3a7b5601e521bf28b8d46879ac2be915020baec5`.
- Preserved earlier build: `beta-progress/`.
- Original alpha: https://drewcarroll.github.io/wee-woo-run/alpha/ (hosted separately).

The root redirects to the current release. Preserve existing release folders when publishing future builds.

The current build starts at `WorldShift_Menu` and includes the shared `City_WorldShift` gameplay scene for Training and all five destinations. It uses Gzip compression with Unity decompression fallback for static hosting. Build files are ordinary Git blobs rather than Git LFS pointers; `.nojekyll` disables Jekyll processing.