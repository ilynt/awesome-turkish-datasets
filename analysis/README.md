<!-- Generated from datasets.json by scripts/build.mjs. Do not edit by hand; run: node scripts/build.mjs -->
# Catalog Analysis

Deterministic profile of **452 verified datasets** in [`datasets.json`](../datasets.json) (SHA-256: `3e6678abf930`, machine-readable snapshot: [`summary.json`](summary.json)).

## Key Findings

- **Open access vs. permissive licensing:** 389 of 452 entries (86.1%) are openly downloadable, but only **138 (30.5%)** carry an open permissive license (`CC0 1.0`, `CC BY`, `Apache-2.0`, `MIT`, `BSD-3-Clause`, `CDLA-Permissive-2.0`, `ODC Attribution`). Another **162 open entries (41.6% of open)** have their license intentionally left blank because the source does not specify a data license or upstream terms conflict.
- **Task-level bottlenecks:** **1 of 35 primary tasks** currently have zero open-permissive datasets, and **4 tasks** have 3 or fewer entries in total.
- **Recent release acceleration:** 265 of 452 entries (58.6%) were released in 2024–2026.
- **Platform concentration:** Canonical sources hosted on Hugging Face rose from **12.4%** (2022 and earlier) to **89.1%** (2024–2026), while persistent DOI repositories (Zenodo / OSF) account for **17 entries (3.8%)** across the entire catalog.
- **Origins, lineage, and papers:** **319 of 452 entries (70.6%)** have a verified creation origin (**129** Original, **81** Translated, **60** Derived, **34** Synthetic, **15** Template; **133** unstated or mixed). **72 entries** record direct in-catalog lineage (103 edges across 61 upstream parents; 50 root parents), and **158 entries (35%)** link to a distinct canonical paper.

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
| **All catalog** | 452 | 138 (30.5%) | 54 | 35 | 162 (35.8%) | 32 | 31 |
| Text, NLP & LLM | 316 | 96 (30.4%) | 47 | 20 | 112 (35.4%) | 24 | 17 |
| Speech & Audio | 64 | 18 (28.1%) | 5 | 4 | 20 (31.3%) | 5 | 12 |
| Vision, OCR & Multimodal | 72 | 24 (33.3%) | 2 | 11 | 30 (41.7%) | 3 | 2 |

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
| **All catalog** | 452 | 281 (62.2%) | 58 (12.8%) | 29 | 17 (3.8%) | 67 |
| 2022 and earlier | 137 | 17 (12.4%) | 45 (32.8%) | 18 | 6 (4.4%) | 51 |
| 2023 | 40 | 28 (70%) | 4 (10%) | 7 | 0 (0%) | 1 |
| 2024–2026 | 265 | 236 (89.1%) | 9 (3.4%) | 4 | 11 (4.2%) | 5 |

## Dataset Origins and Lineage

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/dataset-origins-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/dataset-origins.svg">
  <img alt="Dataset origins by modality and release era" src="../assets/dataset-origins.svg">
</picture>

| Scope | Entries | Original | Translated | Synthetic | Template | Derived | Unstated / Mixed |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **All catalog** | 452 | 129 (28.5%) | 81 (17.9%) | 34 | 15 | 60 | 133 (29.4%) |
| Text, NLP & LLM | 316 | 87 (27.5%) | 62 (19.6%) | 20 | 10 | 34 | 103 (32.6%) |
| Speech & Audio | 64 | 18 (28.1%) | 2 (3.1%) | 13 | 0 | 20 | 11 (17.2%) |
| Vision, OCR & Multimodal | 72 | 24 (33.3%) | 17 (23.6%) | 1 | 5 | 6 | 19 (26.4%) |
| 2022 and earlier | 137 | 52 (38%) | 16 (11.7%) | 0 | 1 | 20 | 48 (35%) |
| 2023 | 40 | 14 (35%) | 8 (20%) | 0 | 0 | 3 | 15 (37.5%) |
| 2024–2026 | 265 | 56 (21.1%) | 57 (21.5%) | 34 | 14 | 37 | 67 (25.3%) |

### Most-Referenced Upstream Datasets (72 derived entries · 103 lineage edges)

72 catalog entries reference 61 listed upstream datasets (50 root parents; 15 multi-parent entries). External upstreams not listed in `datasets.json` remain documented in entry descriptions rather than `derivativeOf`.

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
| `released` | 442 / 452 | 97.8% | 10 | Undated entries are excluded from time-series axes |
| `description` | 452 / 452 | 100% | 0 | Verified from canonical source |
| `size` | 402 / 452 | 88.9% | 50 | Blank when stored download size could not be measured from the source |
| `scale` | 443 / 452 | 98% | 9 | Verified from canonical source |
| `task` | 452 / 452 | 100% | 0 | Verified from canonical source |
| `license` | 270 / 452 | 59.7% | 182 | Left blank when source does not state a data license or upstream terms conflict |
| `downloadUrl` | 375 / 452 | 83% | 77 | Blank when files require manual request, registration, or purchase |
| `origin` | 319 / 452 | 70.6% | 133 | Blank when the source does not document creation origin or mixes mechanisms |
| `derivativeOf` | 72 / 452 | 15.9% | 380 | Conditional field (not missing metadata): populated only for direct derivatives of listed catalog entries |
| `paperUrl` | 158 / 452 | 35% | 294 | Conditional field (not missing metadata): populated when a distinct canonical paper exists beyond `sourceUrl` |
| `lastVerified` | 409 / 452 | 90.5% | 43 | UTC date of the most recent live source inspection; blank when the source could not be inspected directly |

## Methodology Notes

- Every number and chart above is generated directly from `datasets.json` with zero external dependencies and no wall-clock timestamps.
- Aggregate storage size (total GB/TB) and aggregate sample counts are deliberately omitted: entries report heterogeneous units, multilingual totals alongside Turkish subsets, and derived releases that overlap with upstream corpora (see [METHODOLOGY.md](../METHODOLOGY.md)).
- Multi-task entries are counted once by their primary task in the task-gap chart so category and catalog totals reconcile exactly.
