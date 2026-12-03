# Context words of several words match as phrases in the word window

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-12-02

## Context and Problem Statement

ADR-0005 matches each context word against single lowercased words in a 5-word window, by substring. A context word of several words, such as "documento nacional de identidad" (`es_nif_recognizer.py:29`) or "driving licence", can never be a substring of one word, so it never raises a score. Upstream handles these words with `PhraseContextAwareEnhancer`, which its default analyzer runs after the lemma enhancer (`analyzer_engine.py:146-148`); its docstring says the lemma enhancer "never matches" a context word containing whitespace, a hyphen or a slash (`phrase_context_aware_enhancer.py:74-77`). Decision 33 left that enhancer out of v1. At the pinned SHA, 218 of the 591 `CONTEXT` entries in the country recognizers (counting the list that `za_phone_number_recognizer.py:55` appends to `PhoneRecognizer.CONTEXT`) and 5 of the 42 in the generic recognizers contain whitespace, a hyphen or a slash (corrected 2026-12-02). How should Redacta match them?

## Decision Drivers

* Ported context words, including the Spanish ones ADR-0019 ports unchanged, should have an effect.
* Scores should stay close to upstream's on ported tests.
* No new enhancer type and no NLP dependency (ADR-0005).

## Considered Options

* Match multi-word context words as phrases inside the existing word window
* Port `PhraseContextAwareEnhancer` as a second enhancer
* Accept the gap and record it on the deviation list

## Decision Outcome

Chosen option: "Match as phrases inside the word window", because it gives these words upstream's effect with one extra rule in the existing enhancer.

Rules:

1. A context word MUST be lowercased and split at runs of whitespace, hyphens and slashes. A context word with two or more parts is a phrase (upstream `_phrase_words`, `phrase_context_aware_enhancer.py:30-33`).
2. A phrase MUST be matched against the original text of the context window (the 5 words before the match), case-insensitively: its parts in order, each pair joined by whitespace or by one hyphen or slash with optional whitespace around it, starting at a word boundary. In substring mode there is no boundary after the last part, so the last part MAY be the start of a longer word. A typographic apostrophe MUST match a straight one. The match MUST end inside the window and MUST NOT overlap the finding. Any other character between parts, such as a comma or a full stop, MUST prevent the match. This is upstream's text match (`phrase_context_aware_enhancer.py:20`, `:57-67`, `:261-269`), and upstream's own test expects "driving, licence ABC12345" and "I was driving. Licence ABC12345" to get no boost (`tests/test_phrase_context_aware_enhancer.py:50-68`).
3. A phrase match MUST apply the same boost, minimum and ceiling as a single-word match, and a finding MUST be boosted at most once whether a word or a phrase matched (upstream's composite enhancer skips later enhancers for a result once one has matched, `composite_context_aware_enhancer.py:23-24`).
4. Upstream cases that match a phrase only through spaCy lemmas or tokens (for example "woman driver" against "women drivers", `phrase_context_aware_enhancer.py:82-84`) MUST go on the deviation list with reason "lemma vs word window" (ADR-0006).
5. Context words MUST be matched as written, without normalizing them by the ADR-0005 rule 1 word definition. A single-word context word with a character outside letters and digits never matches a window word: `passport#` (`us_passport_recognizer.py`, `ph_passport_recognizer.py`), `lic#`, `account#`, `rrn#`, `fin#`, `nric#`. `CreditCardRecognizer` takes its context from `default_recognizers.yaml:33-35`, where the English word is `cc` without the trailing space that the code constant `credit_card_recognizer.py:32` has (decision 113). The three Thai words in `country_specific/thai/th_tnin_recognizer.py:61-63` contain combining marks, which are not letters in .NET, so the word window splits them and they never match; they MUST go on the deviation list. Upstream matches single words by substring against spaCy lemmas (`lemma_context_aware_enhancer.py:207-217`), so it may still boost a glued form such as `Passport#123456789` when spaCy keeps it as one token; such cases MUST go on the deviation list too (corrected 2026-12-02, decision 104).

### Positive Consequences

* The 222 phrases at the pinned SHA (218 country and 4 generic context words with two or more parts under rule 1, not counting the three Thai words of rule 5) take effect (corrected 2026-12-02), including the Spanish NIF, NIE and passport phrases.
* Hyphen, slash and typographic-apostrophe variants ("driving-licence", "driver’s licence") match, as upstream's do.
* A comma or full stop between two words does not create a false boost.

### Negative Consequences

* Phrase matches that need lemmas are lost, as with single words.
* Phrases are matched on the window's text while single words are matched on its words, so the enhancer has two match paths.
* About ten context words with `#`, a trailing space or Thai combining marks have no effect.
* The window counts words, so a phrase of five words fills the whole window.

## Pros and Cons of the Options

### Phrases in the word window

* Good, because it is one rule in the existing enhancer and needs no new type.
* Bad, because it does not reproduce upstream's token and lemma phrase match.
* Good, because it reproduces upstream's text match, including what may sit between two words.

### Port `PhraseContextAwareEnhancer`

* Good, because it is closest to upstream's structure.
* Bad, because it adds a second enhancer and a composite for the same effect, about 2–3 days instead of about 1.

### Accept the gap

* Good, because it needs no work.
* Bad, because more than a third of the country context words never raise a score.

## Links

* Refines ADR-0005 (rule 2)
* Related: ADR-0006, ADR-0019
* PRD decisions 33, 49, 99, 102, 103 and 104, 113
* Upstream: `presidio-analyzer/presidio_analyzer/context_aware_enhancers/phrase_context_aware_enhancer.py` at `1d597a971e5a4c2945b73a0605f08f725d6e0378`
