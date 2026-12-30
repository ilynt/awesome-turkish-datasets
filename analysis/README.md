<!-- Generated from datasets.json by scripts/build.mjs. Do not edit by hand; run: node scripts/build.mjs -->
# Catalog Analysis

Deterministic profile of **503 verified datasets** in [`datasets.json`](../datasets.json) (SHA-256: `3da40706e52f`, machine-readable snapshot: [`summary.json`](summary.json)).

## Key Findings

- **Open access vs. permissive licensing:** 436 of 503 entries (86.7%) are openly downloadable, but only **162 (32.2%)** carry an open permissive license (`CC0 1.0`, `CC BY`, `Apache-2.0`, `MIT`, `BSD-3-Clause`, `CDLA-Permissive-2.0`, `ODC Attribution`). Another **183 open entries (42% of open)** have their license intentionally left blank because the source does not specify a data license or upstream terms conflict.
- **Task-level bottlenecks:** **1 of 35 primary tasks** currently have zero open-permissive datasets, and **2 tasks** have 3 or fewer entries in total.
- **Recent release acceleration:** 315 of 503 entries (62.6%) were released in 2024–2026.
- **Platform concentration:** Canonical sources hosted on Hugging Face rose from **12.4%** (2022 and earlier) to **89.2%** (2024–2026), while persistent DOI repositories (Zenodo / OSF) account for **23 entries (4.6%)** across the entire catalog.
- **Origins, lineage, and papers:** **362 of 503 entries (72%)** have a verified creation origin (**136** Original, **85** Translated, **71** Derived, **48** Synthetic, **22** Template; **141** unstated or mixed). **86 entries** record direct in-catalog lineage (133 edges across 80 upstream parents; 62 root parents), and **164 entries (32.6%)** link to a distinct canonical paper.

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
| **All catalog** | 503 | 162 (32.2%) | 56 | 35 | 183 (36.4%) | 36 | 31 |
| Text, NLP & LLM | 343 | 117 (34.1%) | 48 | 20 | 117 (34.1%) | 24 | 17 |
| Speech & Audio | 79 | 20 (25.3%) | 5 | 4 | 29 (36.7%) | 9 | 12 |
| Vision, OCR & Multimodal | 81 | 25 (30.9%) | 3 | 11 | 37 (45.7%) | 3 | 2 |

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
| **All catalog** | 503 | 326 (64.8%) | 58 (11.5%) | 29 | 23 (4.6%) | 67 |
| 2022 and earlier | 137 | 17 (12.4%) | 45 (32.8%) | 18 | 6 (4.4%) | 51 |
| 2023 | 41 | 28 (68.3%) | 4 (9.8%) | 7 | 1 (2.4%) | 1 |
| 2024–2026 | 315 | 281 (89.2%) | 9 (2.9%) | 4 | 16 (5.1%) | 5 |

## Dataset Origins and Lineage

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="../assets/dataset-origins-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="../assets/dataset-origins.svg">
  <img alt="Dataset origins by modality and release era" src="../assets/dataset-origins.svg">
</picture>

| Scope | Entries | Original | Translated | Synthetic | Template | Derived | Unstated / Mixed |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **All catalog** | 503 | 136 (27%) | 85 (16.9%) | 48 | 22 | 71 | 141 (28%) |
| Text, NLP & LLM | 343 | 90 (26.2%) | 64 (18.7%) | 30 | 13 | 38 | 108 (31.5%) |
| Speech & Audio | 79 | 22 (27.8%) | 2 (2.5%) | 16 | 0 | 27 | 12 (15.2%) |
| Vision, OCR & Multimodal | 81 | 24 (29.6%) | 19 (23.5%) | 2 | 9 | 6 | 21 (25.9%) |
| 2022 and earlier | 137 | 52 (38%) | 16 (11.7%) | 0 | 1 | 20 | 48 (35%) |
| 2023 | 41 | 14 (34.1%) | 8 (19.5%) | 0 | 0 | 4 | 15 (36.6%) |
| 2024–2026 | 315 | 63 (20%) | 61 (19.4%) | 48 | 21 | 47 | 75 (23.8%) |

### Most-Referenced Upstream Datasets (86 derived entries · 133 lineage edges)

86 catalog entries reference 80 listed upstream datasets (62 root parents; 20 multi-parent entries). External upstreams not listed in `datasets.json` remain documented in entry descriptions rather than `derivativeOf`.

| Upstream dataset | Direct derivatives |
| :--- | ---: |
| Common Voice Scripted Speech 26.0 - Turkish | 12 |
| FLEURS | 7 |
| FineWeb 2 | 6 |
| Wikipedia (Turkish) | 6 |
| FLORES-200 | 5 |
| METU Turkish Corpus (MTC) | 3 |
| YODAS | 3 |
| AkademikDerlem | 2 |
| Belebele (Turkish) | 2 |
| BeyazPerde Top 300 Movie Reviews | 2 |

## Metadata Completeness

Note: `derivativeOf` and `paperUrl` are conditional provenance fields rather than missing metadata — an entry only populates them when it derives directly from another listed catalog dataset or has a canonical paper distinct from `sourceUrl`.

| Field | Populated | Coverage | Blank | Notes |
| :--- | ---: | ---: | ---: | :--- |
| `released` | 493 / 503 | 98% | 10 | Undated entries are excluded from time-series axes |
| `description` | 503 / 503 | 100% | 0 | Verified from canonical source |
| `size` | 453 / 503 | 90.1% | 50 | Blank when stored download size could not be measured from the source |
| `scale` | 494 / 503 | 98.2% | 9 | Verified from canonical source |
| `task` | 503 / 503 | 100% | 0 | Verified from canonical source |
| `license` | 299 / 503 | 59.4% | 204 | Left blank when source does not state a data license or upstream terms conflict |
| `downloadUrl` | 423 / 503 | 84.1% | 80 | Blank when files require manual request, registration, or purchase |
| `origin` | 362 / 503 | 72% | 141 | Blank when the source does not document creation origin or mixes mechanisms |
| `derivativeOf` | 86 / 503 | 17.1% | 417 | Conditional field (not missing metadata): populated only for direct derivatives of listed catalog entries |
| `paperUrl` | 164 / 503 | 32.6% | 339 | Conditional field (not missing metadata): populated when a distinct canonical paper exists beyond `sourceUrl` |
| `lastVerified` | 455 / 503 | 90.5% | 48 | UTC date of the most recent live source inspection; blank when the source could not be inspected directly |

## Methodology Notes

- Every number and chart above is generated directly from `datasets.json` with zero external dependencies and no wall-clock timestamps.
- Aggregate storage size (total GB/TB) and aggregate sample counts are deliberately omitted: entries report heterogeneous units, multilingual totals alongside Turkish subsets, and derived releases that overlap with upstream corpora (see [METHODOLOGY.md](../METHODOLOGY.md)).
- Multi-task entries are counted once by their primary task in the task-gap chart so category and catalog totals reconcile exactly.
