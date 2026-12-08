# Wee Woo Run — published WebGL builds

GitHub Pages serves this branch. Game source remains on `main`.

- Current release: `releases/2026-12-07-e85c95f/`, built with Unity 6000.3.23f1 from source commit `e85c95f39fb5da395cea84dc794a7889889af04b`.
- Preserved earlier build: `beta-progress/`.
- Original alpha: https://drewcarroll.github.io/wee-woo-run/alpha/ (hosted separately).

The root redirects to the current release. Preserve existing release folders when publishing future builds.

The current build starts at `WorldShift_Menu` and includes the shared `City_WorldShift` gameplay scene for Training and all five destinations. It uses Gzip compression with Unity decompression fallback for static hosting. Build files are ordinary Git blobs rather than Git LFS pointers; `.nojekyll` disables Jekyll processing.