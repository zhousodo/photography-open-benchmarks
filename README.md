# Photography Open Benchmarks & CC-BY-4.0 Datasets (2026)

Open, reproducible binary image metadata benchmarks, C2PA v2.1 / IPTC / GB 45438-2025 container studies, 166-camera wireless tethering protocol matrices, and 9-workflow EXIF survival tables maintained by [Camera Workflow](https://cameraworkflow.com/), [LUTsHub](https://lutshub.com/) ([ToneDeck 2.0](https://tonedeck.lenscript.cn/)), and [Lenscript (光子方程)](https://lenscript.cn/).

- **Live GitHub Pages Microsite**: [https://zhousodo.github.io/photography-open-benchmarks/](https://zhousodo.github.io/photography-open-benchmarks/)
- **Companion Film LUT Hub**: [LUTsHub](https://lutshub.com/) · [10 Free .cube Film LUTs (No Login)](https://lutshub.com/free-luts) · [Live Browser LUT Preview](https://lutshub.com/lut-preview) · [ToneDeck 2.0](https://tonedeck.lenscript.cn/)
- **License**: [Creative Commons Attribution 4.0 International (CC-BY-4.0)](https://creativecommons.org/licenses/by/4.0/)
- **Machine-Readable Upstream Indices**: [cameraworkflow.com/llms.txt](https://cameraworkflow.com/llms.txt) · [lutshub.com/llms.txt](https://lutshub.com/llms.txt) · [lenscript.cn/llms.txt](https://lenscript.cn/llms.txt)

## Included Benchmark Studies

| Study | Scope | Raw CC-BY-4.0 JSON | Interactive Zero-Upload Tool |
| --- | --- | --- | --- |
| [**2026 C2PA & AI Metadata Matrix**](c2pa-ai-metadata-benchmark-2026.html) | 5 official platform specs (Meta, TikTok, LinkedIn, Google, GB 45438-2025) + 8 binary containers verified with compressed-stream & Pillow decoded-pixel SHA-256 | [c2pa-ai-label-matrix-2026.json](https://cameraworkflow.com/data/c2pa-ai-label-matrix-2026.json) | [AI Metadata & C2PA Lossless Remover](https://cameraworkflow.com/lab/ai-metadata-remover/) |
| [**166-Camera Wireless & USB Protocols**](camera-wireless-protocols-166.html) | Sony (40), Canon (46), Nikon (39), FUJIFILM (34), Ricoh GR (7) across 22 protocol stacks & 52 pitfall codes (honest 1/166 physical E0 disclosure) | [camera-protocols-2026.json](https://cameraworkflow.com/data/camera-protocols-2026.json) | [166-Camera Protocol Directory](https://cameraworkflow.com/products/zlens/cameras/) |
| [**9-Workflow EXIF & GPS Survival Matrix**](exif-survival-matrix.html) | ExifTool 12.76 & Pillow 10.2.0 tag survival across chat send-original, Q75 strip, Pillow, ImageMagick, XMP-only, GPS strip + 24MP render timings | [exif-survival-matrix.json](https://cameraworkflow.com/data/exif-survival-matrix.json) | [FocaFrame WASM EXIF Borders](https://mark.lenscript.cn/en/) |
| [**133 Global Photo-Spot Solar Ephemeris**](index.html#solpin-ephemeris-sample) | 4-season 2026 sunrise/sunset azimuths & solar elevation across 9 macro-regions via NOAA Solar Ephemeris | [solpin-spots.json](https://cameraworkflow.com/data/solpin-spots.json) | [SolPin Sun & Milky Way Planner](https://cameraworkflow.com/products/solpin/sun/) |
| [**Film LUT & 45-Camera Color Calibration Notes**](https://lutshub.com/benchmarks) | Camera Log & in-camera film recipe notes (Sony S-Log3, DJI D-Log M, Nikon .NP3 / N-Log, Fujifilm F-Log2, Apple Log) + 2026 one-time vs subscription cost comparisons | [lutshub.com/benchmarks](https://lutshub.com/benchmarks) | [10 Free .cube Film LUTs](https://lutshub.com/free-luts) · [Live LUT Preview](https://lutshub.com/lut-preview) · [ToneDeck 2.0](https://tonedeck.lenscript.cn/) |

## Evidence & Attribution Policy

1. **Strict Separation of Evidence**: Every dataset separates deterministic local binary measurements (`local_binary_measurement` via ExifTool 12.76 & Python Pillow 10.2.0) from published platform specifications (`official_public_specification`), with zero fabricated social-account upload claims.
2. **Honest Physical Boundaries**: L1 container metadata scrubbing does **not** remove L2 pixel-frequency imperceptible watermarks (e.g., Google SynthID); camera protocol counts explicitly disclose `1/166` physical E0 hardware log vs `165` documented protocol profiles.
3. **Citation (CC-BY-4.0)**: Attribute **Camera Workflow by Lenscript** with a link to `https://cameraworkflow.com/` (or `https://lenscript.cn/` for Simplified Chinese publications).
