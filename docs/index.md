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

## Quick Navigation

- **[Corpus Architecture](corpus-architecture.md)** — Subcorpus composition, tokenization, and live API endpoints on [xoenglish.com/corpus/](https://www.xoenglish.com/corpus/).
- **[Exam Register Stratification](register-stratification.md)** — Empirical comparison of Core-4, IELTS-Only, BEC-Only, and GRE-Only exam headwords ([Exam Vocabulary Browser](https://www.xoenglish.com/browse/exam-vocab/)).
- **[Pronoun-Slot Idiom Benchmark](pronoun-slot-benchmark.md)** — Quantifying exact-string recall failure across 30 open-slot English idioms ([2,650+ Idiom Phrasebook](https://www.xoenglish.com/phrasebook/)).
- **[MCP Server & OpenAPI](mcp-and-openapi.md)** — Zero-key integration via `npx -y xoenglish-mcp`, `uvx xoenglish-mcp`, and the [OpenAPI 3.1 schema](https://www.xoenglish.com/openapi-gpt.json).
- **[Classroom OER Workflows](classroom-oer-workflows.md)** — Ready-to-use lesson routines and [printable ESL worksheets](https://www.xoenglish.com/teachers/).

## Persistent Academic Identifiers (CC BY 4.0)

- **Figshare Preprint & Dataset:** [doi:10.6084/m9.figshare.35444551](https://doi.org/10.6084/m9.figshare.35444551)
- **Knowledge Commons Works (KCWorks):** [doi:10.17613/5zthy-eaf47](https://doi.org/10.17613/5zthy-eaf47)
- **CERN Zenodo Archive:** [doi:10.5281/zenodo.25446315](https://doi.org/10.5281/zenodo.25446315)

---

*Maintainer Disclosure: Authored by Owen Lee ([ORCID 0009-0003-8638-2870](https://orcid.org/0009-0003-8638-2870)), creator of [XO English](https://www.xoenglish.com/). All core corpus search, register breakdowns, short educational clips, and worksheets are free with no login required.*
