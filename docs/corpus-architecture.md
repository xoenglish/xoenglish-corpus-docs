# Corpus Architecture & Coverage

The [XO English Corpus](https://www.xoenglish.com/corpus/) is engineered for rapid sub-20ms concordancing across four distinct registers of English usage.

## Lexical Inventory

- **Exam Vocabulary Headwords:** 14,458 curated entries spanning IELTS, TOEFL, GRE, CET-4/6, and BEC syllabi ([Exam Vocabulary Browser](https://www.xoenglish.com/browse/exam-vocab/)).
- **Multi-Word Phrases & Idioms:** 3,669 indexed multi-word expressions (2,655 core idioms + 1,100 conversational expressions, 80 overlapping) searchable via the [Phrasebook](https://www.xoenglish.com/phrasebook/).
- **Query Latency:** Median server response time across 100 stratified exam headwords is ~12 ms in the published Paper 2 replication trace (`paper2_corpus_dataset.json`).

## Why Separate TV/Film From Public Speeches?

Many corpus summaries merge all "spoken" English into a single bucket. Our [Register Stratification Study](https://www.xoenglish.com/research/english-registers-corpus-study/) demonstrates that **unplanned/scripted screen dialogue** diverges sharply from **planned public monologue (TED & speeches)**:

- Words like *weekend* (79.1% screen vs. 15.5% speech vs. 5.4% book) and *garage* (59.4% screen) are overwhelmingly conversational.
- Words like *fundamental* (52.8% speech vs. 2.7% screen) and *escalate* (62.8% speech vs. 10.0% book) concentrate in analytical talks and presentations.
- Words like *vigorous* (97.0% book) and *equable* (97.2% book) belong almost exclusively to written prose.

Learners and curriculum designers can inspect any headword's live register profile using the [Four-Register Word Checker](https://www.xoenglish.com/tools/register-checker/).
