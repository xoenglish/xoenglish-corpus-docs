# Pronoun-Slot Idiom Retrieval Benchmark

English idioms frequently contain mandatory syntactic slots (`one's`, `someone`, `somebody`, `something`). When a learner searches a literal subtitle database for `"worth one's while"` or `"spare somebody something"`, exact-string matching fails catastrophically because real speakers instantiate those slots with `my`, `your`, `her`, `him`, `us`, or full noun phrases.

## Benchmark Results (30 Open-Slot Idioms, 4.84M Sentences)

- **Smart Slot-Aware Attestations:** **5,412** real sentences retrieved
- **Exact-String Attestations:** **8** sentences retrieved (**0.15%** recall!)
- **Complete Zero-Hit Failure Rate:** **27 of 30 idioms (90.0%)** return **0** exact matches

## Sample Head-to-Head Results

| Idiom Pattern | Slot Type | Smart Hits | Exact Hits | Exact Recall | Concordance Page |
| :--- | :--- | ---: | ---: | ---: | :--- |
| Spare somebody something | `somebody` | 3,591 | 0 | 0.00% | [View clips](https://www.xoenglish.com/phrase/spare-somebody-something/) |
| In one's defense | `one's` | 509 | 0 | 0.00% | [View clips](https://www.xoenglish.com/phrase/in-one-s-defense/) |
| Worth one's while | `one's` | 240 | 6 | 2.50% | [View clips](https://www.xoenglish.com/phrase/worth-one-s-while/) |
| Blow sth on someone | `someone` | 128 | 0 | 0.00% | [View clips](https://www.xoenglish.com/phrase/blow-something-on-someone/) |
| Shoot someone down | `someone` | 117 | 0 | 0.00% | [View clips](https://www.xoenglish.com/phrase/shoot-someone-down/) |
| Sing one's praise | `one's` | 113 | 0 | 0.00% | [View clips](https://www.xoenglish.com/phrase/sing-one-s-praise/) |
| Take one's breath away | `one's` | 109 | 1 | 0.92% | [View clips](https://www.xoenglish.com/phrase/take-one-s-breath-away/) |
| Get on one's nerves | `one's` | 76 | 0 | 0.00% | [View clips](https://www.xoenglish.com/phrase/get-on-one-s-nerves/) |

Explore all 2,650+ slot-indexed idioms in the [XO English Phrasebook](https://www.xoenglish.com/phrasebook/).
