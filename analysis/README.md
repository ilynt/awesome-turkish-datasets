<!-- Generated from datasets.json by scripts/build.mjs. Do not edit by hand; run: node scripts/build.mjs -->
# Catalog Analysis

Deterministic profile of **467 verified datasets** in [`datasets.json`](../datasets.json) (SHA-256: `5bf45818b53b`, machine-readable snapshot: [`summary.json`](summary.json)).

## Key Findings

- **Open access vs. permissive licensing:** 404 of 467 entries (86.5%) are openly downloadable, but only **150 (32.1%)** carry an open permissive license (`CC0 1.0`, `CC BY`, `Apache-2.0`, `MIT`, `BSD-3-Clause`, `CDLA-Permissive-2.0`, `ODC Attribution`). Another **165 open entries (40.8% of open)** have their license intentionally left blank because the source does not specify a data license or upstream terms conflict.
- **Task-level bottlenecks:** **1 of 35 primary tasks** currently have zero open-permissive datasets, and **4 tasks** have 3 or fewer entries in total.
- **Recent release acceleration:** 280 of 467 entries (60%) were released in 2024–2026.
- **Platform concentration:** Canonical sources hosted on Hugging Face rose from **12.4%** (2022 and earlier) to **89.6%** (2024–2026), while persistent DOI repositories (Zenodo / OSF) account for **17 entries (3.6%)** across the entire catalog.
- **Origins, lineage, and papers:** **331 of 467 entries (70.9%)** have a verified creation origin (**129** Original, **84** Translated, **61** Derived, **40** Synthetic, **17** Template; **136** unstated or mixed). **73 entries** record direct in-catalog lineage (104 edges across 61 upstream parents; 50 root parents), and **158 entries (33.8%)** link to a distinct canonical paper.

## Catalog Growth

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/catalog-growth-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/catalog-growth.svg">
  <img alt="Catalog growth by release year and modality" src="../assets/catalog-growth.svg">
</picture>

## Access and License Readiness

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/access-license-readiness-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/access-license-readiness.svg">
  <img alt="Access and license readiness across modalities" src="../assets/access-license-readiness.svg">
</picture>

| Scope | Entries | Open · Permissive | Open · ShareAlike | Open · NC / Custom | Open · Unstated | Gated / Reg. | Paid |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **All catalog** | 467 | 150 (32.1%) | 54 | 35 | 165 (35.3%) | 32 | 31 |
| Text, NLP & LLM | 327 | 107 (32.7%) | 47 | 20 | 112 (34.3%) | 24 | 17 |
| Speech & Audio | 65 | 18 (27.7%) | 5 | 4 | 21 (32.3%) | 5 | 12 |
| Vision, OCR & Multimodal | 75 | 25 (33.3%) | 2 | 11 | 32 (42.7%) | 3 | 2 |

## Primary Tasks and License Gaps

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/task-license-gaps-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/task-license-gaps.svg">
  <img alt="Primary tasks by license readiness" src="../assets/task-license-gaps.svg">
</picture>

### Primary Tasks Without Open-Permissive Datasets (1)

| Primary task | Entries | Open · ShareAlike | Open · NC / Custom | Open · Unstated | Gated / Reg. / Paid |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Audio Captioning | 3 | 0 | 0 | 3 | 0 |

## Hosting Concentration and Archival Risk

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/hosting-concentration-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/hosting-concentration.svg">
  <img alt="Hosting platform concentration by release era" src="../assets/hosting-concentration.svg">
</picture>

| Era | Entries | Hugging Face | GitHub | ELRA / LDC | Zenodo / OSF (DOI) | Academic & Other |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **All catalog** | 467 | 296 (63.4%) | 58 (12.4%) | 29 | 17 (3.6%) | 67 |
| 2022 and earlier | 137 | 17 (12.4%) | 45 (32.8%) | 18 | 6 (4.4%) | 51 |
| 2023 | 40 | 28 (70%) | 4 (10%) | 7 | 0 (0%) | 1 |
| 2024–2026 | 280 | 251 (89.6%) | 9 (3.2%) | 4 | 11 (3.9%) | 5 |

## Dataset Origins and Lineage

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/dataset-origins-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/dataset-origins.svg">
  <img alt="Dataset origins by modality and release era" src="../assets/dataset-origins.svg">
</picture>

| Scope | Entries | Original | Translated | Synthetic | Template | Derived | Unstated / Mixed |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **All catalog** | 467 | 129 (27.6%) | 84 (18%) | 40 | 17 | 61 | 136 (29.1%) |
| Text, NLP & LLM | 327 | 87 (26.6%) | 63 (19.3%) | 26 | 11 | 34 | 106 (32.4%) |
| Speech & Audio | 65 | 18 (27.7%) | 2 (3.1%) | 13 | 0 | 21 | 11 (16.9%) |
| Vision, OCR & Multimodal | 75 | 24 (32%) | 19 (25.3%) | 1 | 6 | 6 | 19 (25.3%) |
| 2022 and earlier | 137 | 52 (38%) | 16 (11.7%) | 0 | 1 | 20 | 48 (35%) |
| 2023 | 40 | 14 (35%) | 8 (20%) | 0 | 0 | 3 | 15 (37.5%) |
| 2024–2026 | 280 | 56 (20%) | 60 (21.4%) | 40 | 16 | 38 | 70 (25%) |

### Most-Referenced Upstream Datasets (73 derived entries · 104 lineage edges)

73 catalog entries reference 61 listed upstream datasets (50 root parents; 15 multi-parent entries). External upstreams not listed in `datasets.json` remain documented in entry descriptions rather than `derivativeOf`.

| Upstream dataset | Direct derivatives |
| :--- | ---: |
| Common Voice Scripted Speech 26.0 - Turkish | 10 |
| FLEURS | 6 |
| FineWeb 2 | 5 |
| FLORES-200 | 5 |
| Wikipedia (Turkish) | 5 |
| METU Turkish Corpus (MTC) | 3 |
| Belebele (Turkish) | 2 |
| BeyazPerde Top 300 Movie Reviews | 2 |
| BuyukSinema | 2 |
| C4 | 2 |

## Metadata Completeness

Note: `derivativeOf` and `paperUrl` are conditional provenance fields rather than missing metadata — an entry only populates them when it derives directly from another listed catalog dataset or has a canonical paper distinct from `sourceUrl`.

| Field | Populated | Coverage | Blank | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `released` | 457 / 467 | 97.9% | 10 | Undated entries are excluded from time-series axes |
| `description` | 467 / 467 | 100% | 0 | Verified from canonical source |
| `size` | 417 / 467 | 89.3% | 50 | Blank when stored download size could not be measured from the source |
| `scale` | 458 / 467 | 98.1% | 9 | Verified from canonical source |
| `task` | 467 / 467 | 100% | 0 | Verified from canonical source |
| `license` | 282 / 467 | 60.4% | 185 | Left blank when source does not state a data license or upstream terms conflict |
| `downloadUrl` | 390 / 467 | 83.5% | 77 | Blank when files require manual request, registration, or purchase |
| `origin` | 331 / 467 | 70.9% | 136 | Blank when the source does not document creation origin or mixes mechanisms |
| `derivativeOf` | 73 / 467 | 15.6% | 394 | Conditional field (not missing metadata): populated only for direct derivatives of listed catalog entries |
| `paperUrl` | 158 / 467 | 33.8% | 309 | Conditional field (not missing metadata): populated when a distinct canonical paper exists beyond `sourceUrl` |
| `lastVerified` | 424 / 467 | 90.8% | 43 | UTC date of the most recent live source inspection; blank when the source could not be inspected directly |

## Methodology Notes

- Every number and chart above is generated directly from `datasets.json` with zero external dependencies and no wall-clock timestamps.
- Aggregate storage size (total GB/TB) and aggregate sample counts are deliberately omitted: entries report heterogeneous units, multilingual totals alongside Turkish subsets, and derived releases that overlap with upstream corpora (see [METHODOLOGY.md](../METHODOLOGY.md)).
- Multi-task entries are counted once by their primary task in the task-gap chart so category and catalog totals reconcile exactly.
