# KDP Pre-Flight Inspector (v1.5.0)

A 100% browser-local, zero-dependency, open-source pre-flight QA & royalty simulator for Amazon KDP publishers, book production studios, and indie authors (with Dark & Editorial Light modes).

![KDP Pre-Flight Inspector](assets/preview-01-cover-inspector-1200x900.png)

## Features

1. **Cover, Spine & Safe-Zone Inspector (Paperback & Case Laminate Hardcover)**
   - Calculates exact full wrap dimensions (inches, mm, and pixels at 300 DPI) using KDP paper caliper factors (`0.002252"` White, `0.0025"` Cream, `0.002347"` Premium Color), `0.125"` Paperback bleed, and Hardcover `0.591"` turn-in / `0.197"` hinge / `0.236"` board overhang / `0.189"` board spine allowance.
   - Enforces KDP's `< 79` page no-spine-text rule and `< 75` page Hardcover minimum.
   - Renders interactive overlays (`Bleed / Turn-In`, `Trim Lines`, `Spine & Hinges`, `Safe Margin`, and `2.0" × 1.2"` lower-right ISBN Barcode Clear Zone) directly over your cover image in browser memory—zero files ever leave your device.
   - Includes a 1-click **Demo Cover** generator and **Export Proof PNG** download.

2. **Interior PDF Pre-Flight & Spine Auto-Sync (v1.2)**
   - Drop your interior manuscript `.pdf` directly into the sidebar—parsed 100% in browser memory (including PDF 1.5+ `/FlateDecode` object streams via native `DecompressionStream`).
   - Byte-level parser resolves indirect references (`/TrimBox 12 0 R`, `/Count 12 0 R`), honours `/Rotate`, detects `/Encrypt`, validates real FontFile stream lengths, decodes `#xx` font names, and flags Type3/CID fonts, mixed page sizes, and unsupported object streams.
   - Automatically reads exact interior page count and syncs spine width and wrap dimensions to eliminate manual page-drift after last-minute text edits.
   - Reads PDF `/TrimBox` first (for PDF/X-1a and PDF/X-4 full-bleed interiors with bleed or crop marks) and falls back to `/MediaBox` to compare against your selected cover trim (`±0.03"` tolerance, supporting no-bleed, KDP full-bleed, and symmetric-bleed detection).
   - Audits all `/FontDescriptor` and `/Font` entries and flags any **unembedded fonts** that trigger KDP rejections.
   - Runs the **W3C TDMRep (EU AI Opt-Out) 7-check audit** on document-level XMP only (`/Catalog -> /Metadata`, never image/embedded XMP): missing/invalid `tdm:reservation`, `reservation=0` warning, missing/relative `tdm:policy` warnings, encrypted-metadata, and PDF/A-1..3 without a TDMRep extension schema — with a high-contrast "EU AI Opt-Out" panel in both Dark and Light modes.

3. **7-Keyword Byte Linter & Description HTML Audit**
   - Counts exact **UTF-8 bytes** (`<= 50 bytes` per box) via `TextEncoder`, catching multi-byte accented characters (`ó`, `é`, `ñ`) that break standard character counters.
   - Flags words duplicated from Title/Subtitle or across keyword boxes, plus KDP banned promotional claims (`best`, `#1`, `bestseller`, `free`, etc.).
   - Audits Description HTML (`<= 4,000` chars) against KDP-sanctioned tags and previews the first ~220 characters visible above Amazon's mobile *"Read more"* fold.

4. **EPUB 3 / EU Accessibility Act (EAA) & `$0.15/MB` Delivery-Cost Auditor (v1.3.1)**
   - Drop any `.epub` file to inspect its binary ZIP Central Directory, `mimetype`, OPF `<package version>`, and XHTML spine 100% locally in browser memory via `DecompressionStream` (`?demo=epub` loads a realistic legacy EPUB 2 demo), with streaming zip-bomb size protection and proper `encryption.xml` font-obfuscation detection.
   - Flags **Directive EU 2019/882 (EAA)** blockers effective June 28, 2025: legacy EPUB 2.0 packaging, missing `<nav epub:type="toc">` navigation document, missing mandatory `schema:accessMode` / `accessModeSufficient` / `accessibilityFeature` / `accessibilityHazard` tags (plus recommended `accessibilitySummary` / `dcterms:conformsTo`), missing image `alt` attributes or unlabelled inline `<svg>`, language attributes, and skipped heading hierarchy (`h1` → `h3`).
   - Calculates KDP's **`$0.15/MB` eBook delivery fee** (`70%` tier for US `$2.99–$12.99` vs `35%` tier net royalty comparison) and ranks the 8 heaviest archive assets causing margin drag.
   - Runs the **W3C TDMRep (EU AI Opt-Out) checks 1–5** against `<meta property="tdm:reservation">` / `<meta property="tdm:policy">` in the OPF `<metadata>`, plus a subtle note when the `<package>` `prefix` attribute is missing the `tdm:` namespace binding.

5. **EPUB/A (ISO/IEC 22424:2026) Archiving Readiness Checker (v1.5.0)**
   - An 8-check **browser-local EPUB/A (ISO/IEC 22424:2026) pre-flight** — the code of practice for EPUB 3 archiving for long-term preservation (published Dec 3, 2026 under the CLOCKSS-led working group) — rendered in its own isolated card so archival warnings never flip an otherwise KDP- or EAA-ready verdict.
   - Checks: `epuba-version` (EPUB >= 3.0), `epuba-ocf-zip` (stored-first `mimetype` + Stored/Deflate-only + no ZIP encryption), `epuba-drm-encryption` (DRM vs tolerated font obfuscation), `epuba-remote-resources` (link-rot scan across OPF manifest, XHTML/HTML `img`/`script`/`link`/`audio`/`video`/`iframe`/etc., and CSS `@import`/`url()` — normal `<a href>` hyperlinks are correctly ignored), `epuba-executable-scripts` (with `<noscript>` fallback detection), `epuba-fonts-integrity` (missing/external/legacy font formats), `epuba-manifest-and-media` (missing manifest assets + remote media), and `epuba-layout-and-metadata` (fixed-layout, image-only pages, and core `dc:*` archival metadata).
   - Presents a `READY` / `READY WITH NOTES` / `NOT READY` badge with an itemized `X/8 checks passed` summary and a cross-reference chip alongside EU EAA & W3C TDMRep.

6. **One-Click Structured Audit Report Export (v1.5.0)**
   - In Tab 1 (PDF/Cover) and Tab 3 (EPUB): **Copy Markdown Report** (clipboard with `textarea` `file://` fallback) and **Download JSON Report** (local `Blob` download with object-URL cleanup) containing tool version, timestamp, filename, size, and itemized KDP Print / TrimBox / Fonts / TDMRep / EU EAA / Delivery Cost / EPUB/A results.

7. **Royalty, `50%` vs `60%` Print Cliff & ACoS Calculator (v1.4.0 — `?demo=profit`)**
   - Models Amazon KDP's post-June 10, 2025 **`50%` vs `60%` print royalty cliff** (`$9.98` vs `$9.99` US, `£7.99` UK, `€9.99` EU, `CA$13.99` CA) across Paperback & Hardcover, Regular vs Large Trim, and B&W vs Color schedules with an interactive SVG cliff curve and 1-click **Snap to 60% Tier**.
   - Calculates live **Break-Even Amazon Ads ACoS**, **Max Profitable CPC**, stacked per-copy price split, `60/40` blended daily unit velocity toward monthly income goals, and eBook `$0.15/MB` delivery drag alerts.
   - Includes a precision **Dark / Warm-Paper Light Mode** switcher (Dark by default, saved in `localStorage`).

## Run Locally or Host for Free

- **Local:** Double-click `index.html` in any modern browser—no Node, Python, or build step required.
- **GitHub Pages ($0):** Push this folder to a public GitHub repository and enable **Settings → Pages → Deploy from a branch (`main` / `root`)**.

## Built By

**Velvet Studio** — KDP 6×9" Print Pre-Flight, Validated EPUB 3, Amazon A+ & 9:16 Book Video Production.
- **For Publishers & Agencies:** White-label deployment of this browser-local checker on your own domain with custom trim presets (`$600` flat setup), or 48h `$150` print pre-flight & 300 DPI cover wrap fix.
- Book 48h KDP Print Fix ($150) & Services on Contra: https://contra.com/abduraman_umerov/services?r=abduraman_umerov
- Studio Showcase & Flat-Rate Pilots: https://destinations.velvetjourneys.online/work-with-me/
- 3-Page Studio Dossier (PDF): https://destinations.velvetjourneys.online/assets/docs/Velvet-Studio-Dossier-2026.pdf
- Live Print & eBook Portfolio: https://destinations.velvetjourneys.online/#books

## License

MIT License — see [LICENSE](LICENSE).

## W3C TDMRep Credit

The EU AI Opt-Out (W3C TDMRep) 7-check spec, PDF/A extension-schema rules, and the 14-file verification matrix are adapted from **Sebastian Nafroth (3f8h.net)** — grab the free callas pdfToolbox profile & test files at <https://3f8h.net/en/tdmrep>.

## EPUB/A (ISO/IEC 22424:2026) Reference

The EPUB/A archiving checks follow **ISO/IEC 22424:2026 — *Code of practice for EPUB 3 archiving for long-term preservation*** (published December 3, 2026, led by CLOCKSS). This tool is a browser-local **readiness pre-flight**, not a formal ISO certification — pair it with EPUBCheck and an OAIS repository ingest validator for archival deposits. Standard reference: <https://www.iso.org/standard/87780.html>.
