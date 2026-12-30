<!-- Generated from datasets.json by scripts/build.mjs. Do not edit by hand; run: node scripts/build.mjs -->
# Catalog Analysis

Deterministic profile of **485 verified datasets** in [`datasets.json`](../datasets.json) (SHA-256: `0af7a8e7fd28`, machine-readable snapshot: [`summary.json`](summary.json)).

## Key Findings

- **Open access vs. permissive licensing:** 421 of 485 entries (86.8%) are openly downloadable, but only **157 (32.4%)** carry an open permissive license (`CC0 1.0`, `CC BY`, `Apache-2.0`, `MIT`, `BSD-3-Clause`, `CDLA-Permissive-2.0`, `ODC Attribution`). Another **174 open entries (41.3% of open)** have their license intentionally left blank because the source does not specify a data license or upstream terms conflict.
- **Task-level bottlenecks:** **1 of 35 primary tasks** currently have zero open-permissive datasets, and **2 tasks** have 3 or fewer entries in total.
- **Recent release acceleration:** 298 of 485 entries (61.4%) were released in 2024–2026.
- **Platform concentration:** Canonical sources hosted on Hugging Face rose from **12.4%** (2022 and earlier) to **90.3%** (2024–2026), while persistent DOI repositories (Zenodo / OSF) account for **17 entries (3.5%)** across the entire catalog.
- **Origins, lineage, and papers:** **348 of 485 entries (71.8%)** have a verified creation origin (**131** Original, **85** Translated, **67** Derived, **46** Synthetic, **19** Template; **137** unstated or mixed). **79 entries** record direct in-catalog lineage (121 edges across 73 upstream parents; 56 root parents), and **160 entries (33%)** link to a distinct canonical paper.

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
| **All catalog** | 485 | 157 (32.4%) | 55 | 35 | 174 (35.9%) | 33 | 31 |
| Text, NLP & LLM | 339 | 114 (33.6%) | 48 | 20 | 116 (34.2%) | 24 | 17 |
| Speech & Audio | 71 | 18 (25.4%) | 5 | 4 | 26 (36.6%) | 6 | 12 |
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
| **All catalog** | 485 | 314 (64.7%) | 58 (12%) | 29 | 17 (3.5%) | 67 |
| 2022 and earlier | 137 | 17 (12.4%) | 45 (32.8%) | 18 | 6 (4.4%) | 51 |
| 2023 | 40 | 28 (70%) | 4 (10%) | 7 | 0 (0%) | 1 |
| 2024–2026 | 298 | 269 (90.3%) | 9 (3%) | 4 | 11 (3.7%) | 5 |

## Dataset Origins and Lineage

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/dataset-origins-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/dataset-origins.svg">
  <img alt="Dataset origins by modality and release era" src="../assets/dataset-origins.svg">
</picture>

| Scope | Entries | Original | Translated | Synthetic | Template | Derived | Unstated / Mixed |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **All catalog** | 485 | 131 (27%) | 85 (17.5%) | 46 | 19 | 67 | 137 (28.2%) |
| Text, NLP & LLM | 339 | 88 (26%) | 64 (18.9%) | 30 | 13 | 37 | 107 (31.6%) |
| Speech & Audio | 71 | 19 (26.8%) | 2 (2.8%) | 15 | 0 | 24 | 11 (15.5%) |
| Vision, OCR & Multimodal | 75 | 24 (32%) | 19 (25.3%) | 1 | 6 | 6 | 19 (25.3%) |
| 2022 and earlier | 137 | 52 (38%) | 16 (11.7%) | 0 | 1 | 20 | 48 (35%) |
| 2023 | 40 | 14 (35%) | 8 (20%) | 0 | 0 | 3 | 15 (37.5%) |
| 2024–2026 | 298 | 58 (19.5%) | 61 (20.5%) | 46 | 18 | 44 | 71 (23.8%) |

### Most-Referenced Upstream Datasets (79 derived entries · 121 lineage edges)

79 catalog entries reference 73 listed upstream datasets (56 root parents; 18 multi-parent entries). External upstreams not listed in `datasets.json` remain documented in entry descriptions rather than `derivativeOf`.

| Upstream dataset | Direct derivatives |
| :--- | ---: |
| Common Voice Scripted Speech 26.0 - Turkish | 10 |
| FineWeb 2 | 6 |
| FLEURS | 6 |
| FLORES-200 | 5 |
| Wikipedia (Turkish) | 5 |
| METU Turkish Corpus (MTC) | 3 |
| AkademikDerlem | 2 |
| Belebele (Turkish) | 2 |
| BeyazPerde Top 300 Movie Reviews | 2 |
| BuyukSinema | 2 |

## Metadata Completeness

Note: `derivativeOf` and `paperUrl` are conditional provenance fields rather than missing metadata — an entry only populates them when it derives directly from another listed catalog dataset or has a canonical paper distinct from `sourceUrl`.

| Field | Populated | Coverage | Blank | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `released` | 475 / 485 | 97.9% | 10 | Undated entries are excluded from time-series axes |
| `description` | 485 / 485 | 100% | 0 | Verified from canonical source |
| `size` | 435 / 485 | 89.7% | 50 | Blank when stored download size could not be measured from the source |
| `scale` | 476 / 485 | 98.1% | 9 | Verified from canonical source |
| `task` | 485 / 485 | 100% | 0 | Verified from canonical source |
| `license` | 291 / 485 | 60% | 194 | Left blank when source does not state a data license or upstream terms conflict |
| `downloadUrl` | 408 / 485 | 84.1% | 77 | Blank when files require manual request, registration, or purchase |
| `origin` | 348 / 485 | 71.8% | 137 | Blank when the source does not document creation origin or mixes mechanisms |
| `derivativeOf` | 79 / 485 | 16.3% | 406 | Conditional field (not missing metadata): populated only for direct derivatives of listed catalog entries |
| `paperUrl` | 160 / 485 | 33% | 325 | Conditional field (not missing metadata): populated when a distinct canonical paper exists beyond `sourceUrl` |
| `lastVerified` | 441 / 485 | 90.9% | 44 | UTC date of the most recent live source inspection; blank when the source could not be inspected directly |

## Methodology Notes

- Every number and chart above is generated directly from `datasets.json` with zero external dependencies and no wall-clock timestamps.
- Aggregate storage size (total GB/TB) and aggregate sample counts are deliberately omitted: entries report heterogeneous units, multilingual totals alongside Turkish subsets, and derived releases that overlap with upstream corpora (see [METHODOLOGY.md](../METHODOLOGY.md)).
- Multi-task entries are counted once by their primary task in the task-gap chart so category and catalog totals reconcile exactly.
