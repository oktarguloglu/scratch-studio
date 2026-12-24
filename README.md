# Scratch Studio

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23751319.svg)](https://doi.org/10.5281/zenodo.23751319)

### Quantify cell migration. Beautifully.

Scratch Studio is a macOS application for analysing **scratch / wound-healing
(cell-migration) assays**, from raw microscopy images all the way to
publication-ready figures, statistics, and a draft Methods section.

> Free for non-commercial and academic use; see [License](#license).

---

## Download

**[⬇ Download the latest release →](https://github.com/oktarguloglu/scratch-studio/releases/latest)**

1. Download the **`.dmg`** from the
   [latest release](https://github.com/oktarguloglu/scratch-studio/releases/latest) page.
2. Open the DMG and drag **Scratch Studio** into your **Applications** folder.
3. Launch it from Applications.

The app is Developer-ID signed and **notarized by Apple**, so it opens without
security warnings.

**Requirements:** Apple Silicon Mac (M1 or newer) · macOS 11 (Big Sur) or later.

---

## What it does

- **Import** time-lapse images, multi-well plates and videos (PNG, TIFF, JPEG,
  BMP · MP4/MOV/AVI/MKV; export CZI/ND2/LIF vendor files to TIFF first).
  Organise by condition, timepoint and biological replicate.
- **Measure the wound** with a built-in classical detector, or with optional
  **on-device segmentation** (Cellpose / SAM 2) downloaded on first use; all
  processing is local, your images never leave your Mac.
- **Calibrate** automatically from an embedded scale bar (OCR), or set the
  pixel size by hand.
- **Statistics, chosen for you.** A recommendation engine selects robust,
  defensible tests (Welch t-tests and ANOVA, Dunnett vs-control comparisons,
  repeated-measures models, and 4-parameter-logistic dose–response) and
  reports effect sizes alongside assumption checks.
- **Figures that are submission-grade out of the box**: grouped and clustered
  bars, time courses, dose–response curves, significance annotations, gradient
  palettes, and a multi-panel figure composer.
- **Export everything**: CSV, Excel, PDF reports, a wound-closing time-lapse
  animation, and an auto-generated **Methods** and **Results** paragraph that
  matches exactly what your figures show.

---

## How to cite

If Scratch Studio contributes to your research, please cite it:

> Guloglu, M. O. (2026). *Scratch Studio* (Version 1.0.3) [Computer software].
> Zenodo. https://doi.org/10.5281/zenodo.23825342

That DOI identifies version 1.0.3. To cite Scratch Studio without pinning a
version, use https://doi.org/10.5281/zenodo.23751319, which always resolves to
the latest release.

Scratch Studio is registered as **RRID:SCR_029227**. For journals that ask for
Research Resource Identifiers, name it in your Methods as
"Scratch Studio (RRID:SCR_029227)".

---

## Support

Scratch Studio is free. If it saves you time at the bench, you can
**[buy me a coffee ☕](https://github.com/sponsors/oktarguloglu?frequency=one-time&sponsor=oktarguloglu)**.

---

## License

Distributed under the **[PolyForm Noncommercial License 1.0.0](LICENSE)**:
free to use and share for any **non-commercial** purpose, including academic
research and teaching. Scratch Studio is **not** open source; the source code
is not distributed with the application. For commercial licensing, please
contact the author.

---

© M. Oktar Guloglu, Ph.D.
