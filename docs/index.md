# XO English Open Corpus & Developer Documentation

Welcome to the technical documentation for **[XO English](https://www.xoenglish.com/)**, an open-access multi-register English concordance and audio-visual corpus spanning **4,842,274 timestamped sentences** across **8,241 works**.

## What Makes Multi-Register Retrieval Different?

Traditional learner dictionaries present isolated example sentences without measuring whether a word or idiom actually lives in casual TV dialogue, structured public speeches, or written literature. XO English indexes four aligned discourse domains simultaneously:

| Subcorpus | Works / Units | Timestamped Sentences | Audio / Video Alignment |
| :--- | ---: | ---: | :--- |
| **TV Series** | 25 series (2,552 episodes) | 1,416,284 | 89,635+ short clips |
| **Feature Films** | 518–520 films | 678,035 | 57,549+ short clips |
| **Public Speeches & TED Talks** | 6,520 talks | 1,539,514 | 76,070+ talk segments |
| **Classic Books & Audiobooks** | 1,178 books | 1,116,203 | 4,106 audio files (27,628+ min) |

## Quick Navigation & Open Empirical Studies

- **[Corpus Architecture](corpus-architecture.md)** — Subcorpus composition, tokenization, and live API endpoints on [xoenglish.com/corpus/](https://www.xoenglish.com/corpus/).
- **[Exam Register Stratification (Paper 2)](register-stratification.md)** — Empirical comparison of Core-4, IELTS-Only, BEC-Only, and GRE-Only exam headwords ([Exam Vocabulary Browser](https://www.xoenglish.com/browse/exam-vocab/)).
- **[Pronoun-Slot Idiom Benchmark (Paper 2)](pronoun-slot-benchmark.md)** — Quantifying exact-string recall failure across 30 open-slot English idioms ([2,650+ Idiom Phrasebook](https://www.xoenglish.com/phrasebook/)).
- **[Rhetorical Questions Study (Paper 3)](rhetorical-questions-pragmatics.md)** — Four-register distribution of 24 confrontational and oratorical interrogatives ([On-Site Study](https://www.xoenglish.com/research/rhetorical-questions-pragmatics-corpus-study/) · [Interactive Explorer](https://www.xoenglish.com/tools/rhetorical-questions-explorer/)).
- **[Everyday Hyperbole Study (Paper 4)](hyperbole-pragmatics.md)** — `1000x` scalar inflation across 24 hyperbolic constructions ([On-Site Study](https://www.xoenglish.com/research/hyperbole-pragmatics-corpus-study/) · [Hyperbole Explorer](https://www.xoenglish.com/tools/hyperbole-pragmatics-explorer/)).
- **[Screenwriting Metaphors Study (Paper 5)](screenwriting-metaphors-pragmatics.md)** — Conceptual metaphor chains and phrasal wordplay in *Sex and the City* S05E02 ([On-Site Study](https://www.xoenglish.com/research/screenwriting-metaphors-account-giving-study/) · [Sex and the City Study Pack](https://www.xoenglish.com/pack/sex-and-the-city/)).
- **[Antithesis & Contrastive Rhetoric (Paper 6)](antithesis-contrastive-rhetoric.md)** — Tri-Regime theory of zero-connector polarity vs. literary connectors ([On-Site Study](https://www.xoenglish.com/research/antithesis-contrastive-rhetoric-corpus-study/) · [Antithesis Explorer](https://www.xoenglish.com/tools/antithesis-contrast-rhetoric-explorer/)).
- **[Intergenerational Family Discourse (Paper 7)](intergenerational-family-discourse.md)** — Contractual parenting, spatial privacy, and parentification ([On-Site Study](https://www.xoenglish.com/research/intergenerational-authority-parentification-corpus-study/) · [Desperate Housewives Masterclass Pack](https://www.xoenglish.com/pack/desperate-housewives/)).
- **[MCP Server & OpenAPI](mcp-and-openapi.md)** — Zero-key integration via `npx -y xoenglish-mcp`, `uvx xoenglish-mcp`, and the [OpenAPI 3.1 schema](https://www.xoenglish.com/openapi-gpt.json).
- **[Open Companion Labs & Reproducibility Mirrors (CC BY 4.0)](open-companion-benchmarks-and-mirrors.md)** — Directory of interactive IELTS/spoken benchmarks, edge syllabus mirrors, archival DOIs, and [52 Real-Life Spoken Scenarios](https://www.xoenglish.com/scenarios/).
- **[Classroom OER Workflows](classroom-oer-workflows.md)** — Ready-to-use lesson routines, [Spoken Study Packs](https://www.xoenglish.com/pack/), and [printable ESL worksheets](https://www.xoenglish.com/teachers/).

## Persistent Academic Identifiers (12 Official DOIs · CC BY 4.0)

- **Paper 1 (`XOE-WP-2026-01`):** CERN Zenodo [10.5281/zenodo.25446315](https://doi.org/10.5281/zenodo.25446315)
- **Paper 2 (`XOE-WP-2026-02`):** Figshare [10.6084/m9.figshare.35444551](https://doi.org/10.6084/m9.figshare.35444551) · KCWorks [10.17613/5zthy-eaf47](https://doi.org/10.17613/5zthy-eaf47)
- **Paper 3 (`XOE-WP-2026-03`):** CERN Zenodo [10.5281/zenodo.25537340](https://doi.org/10.5281/zenodo.25537340) · KCWorks [10.17613/nr6r8-84x79](https://doi.org/10.17613/nr6r8-84x79) · Figshare [10.6084/m9.figshare.35471269](https://doi.org/10.6084/m9.figshare.35471269)
- **Paper 4 (`XOE-WP-2026-04`):** KCWorks [10.17613/y8cyt-ebk82](https://doi.org/10.17613/y8cyt-ebk82) · CERN Zenodo [10.5281/zenodo.25552977](https://doi.org/10.5281/zenodo.25552977)
- **Paper 5 (`XOE-WP-2026-05`):** KCWorks [10.17613/e778z-0b771](https://doi.org/10.17613/e778z-0b771) · CERN Zenodo [10.5281/zenodo.25559307](https://doi.org/10.5281/zenodo.25559307)
- **Paper 6 (`XOE-WP-2026-06`):** KCWorks [10.17613/1trbt-0kg42](https://doi.org/10.17613/1trbt-0kg42) · CERN Zenodo [10.5281/zenodo.25561475](https://doi.org/10.5281/zenodo.25561475)
- **Paper 7 (`XOE-WP-2026-07`):** KCWorks [10.17613/x3txv-jyc92](https://doi.org/10.17613/x3txv-jyc92) · CERN Zenodo [10.5281/zenodo.25562870](https://doi.org/10.5281/zenodo.25562870)

---

*Maintainer Disclosure: Authored by Owen Lee ([ORCID 0009-0003-8638-2870](https://orcid.org/0009-0003-8638-2870)), creator of [XO English](https://www.xoenglish.com/). All core corpus search, register breakdowns, short educational clips, and worksheets are free with no login required.*

## Latest Release (2026-12-24): Paper #8 (Authorial-Intent & MBWP), 52 Scenarios Hub & Flagship Friends Pack

- **[Working Paper XOE-WP-2026-08: Authorial-Intent Pragmatics & MBWP](https://www.xoenglish.com/research/authorial-intent-mbwp-corpus-study/)** (DOIs: [10.17613/tt5e5-zbk55](https://doi.org/10.17613/tt5e5-zbk55) & [10.5281/zenodo.25588067](https://doi.org/10.5281/zenodo.25588067), Cramer's V = 0.7066) + [Scene Subtext & Role-Play Builder](https://www.xoenglish.com/tools/scene-subtext-roleplay-builder/)
- **[52 Real-Life Spoken English Scenarios Hub](https://www.xoenglish.com/scenarios/)** & **[14 US & UK AI Speaking Coaches Sandbox](https://www.xoenglish.com/coaches/)**
- **[Friends (78,424 Lines) Spoken English Master Study Pack](https://www.xoenglish.com/pack/friends/)** & **[Official Firefox Add-on on Mozilla AMO](https://addons.mozilla.org/en-US/firefox/addon/xo-english/)**

## Active Calibration & Speaking Transfer

- [Daily 60-Second Spoken vs. Written Calibration](https://www.xoenglish.com/quiz/)
- [Timed Idiom Reflex & Same-Exam PK Arena](https://www.xoenglish.com/pk/)
- [Spaced-Repetition Cloud Wordbook (Anki Export)](https://www.xoenglish.com/wordbook/)
- [1-on-1 AI Speaking Coach (IELTS & Business English)](https://coach.xoenglish.com/)
