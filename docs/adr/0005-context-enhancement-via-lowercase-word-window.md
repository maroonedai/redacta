# Context enhancement via a lowercase word window instead of spaCy lemmas

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

Upstream raises a match's confidence score when context words appear near it. `LemmaContextAwareEnhancer` compares spaCy lemmas of nearby tokens against each recognizer's context words. Its defaults are `context_prefix_count=5`, `context_suffix_count=0`, `context_similarity_factor=0.35` and `min_score_with_context_similarity=0.4`, and its default `context_matching_mode` is `"substring"` (corrected 2026-12-01). Redacta has no spaCy. How should context enhancement work?

## Decision Drivers

* C# only. No NLP pipeline dependency in strict-AOT core.
* English and Spanish. Upstream ships Spanish context words for the Spain recognizers and, through `default_recognizers.yaml`, for `CreditCardRecognizer`; the other generic recognizers have none (corrected 2026-12-01, see ADR-0019).
* Results close to upstream's on ported tests.

## Considered Options

* Lowercase word window: tokenize, lowercase, then keyword match using upstream's window sizes and substring mode
* A .NET lemmatizer or stemmer (for example a Snowball-style stemmer) applied to tokens and keywords
* Use Azure AI Language for lemmas
* Drop context enhancement

## Decision Outcome

Chosen option: "Lowercase word window", because upstream's default substring matching already absorbs most inflection ("card" matches "cards", "tarjeta" matches "tarjetas"), and it needs no dependency.

Rules:

1. A context-window word MUST be a maximal run of letters and digits, lowercased. There MUST NOT be a stop-word list.
2. The enhancer MUST use upstream's defaults: 5 words before the match, 0 after, a score boost of 0.35, a minimum score with context of 0.4, and substring matching. Deviations need a ported test that documents them (see ADR-0006). (Refined: context words of several words match as phrases, see ADR-0026.)
3. Redacta MUST ship Spanish context words for the generic recognizers and the Spain recognizers only. (Refined: upstream's Spanish words are ported where they exist, see ADR-0019.)
4. Country recognizers for languages other than English and Spanish MUST keep their upstream native-language context words.
5. The enhancer MUST NOT make network calls.

### Positive Consequences

* Deterministic, fast, and AOT-safe. Works offline in WASM and MAUI.
* Punctuation never counts as a word: "SSN:" is one word ("ssn"), and a hyphenated word counts as two.

### Negative Consequences

* Irregular forms that only a lemmatizer would connect are missed (for example a verb whose stem changes in Spanish).
* Upstream tests that depend on lemma behavior or spaCy tokenization may diverge and must go on the deviation list.
* Without stop words, function words ("the", "de") use up window slots that spaCy-based counting might treat differently.

## Pros and Cons of the Options

### Lowercase word window

* Good, because it adds no dependency and is the same for every language.
* Bad, because it loses lemma matching for irregular forms.

### .NET lemmatizer or stemmer

* Good, because it matches inflected forms more closely.
* Bad, because it adds a dependency and per-language data, and stemming is not lemmatization, so it would still not match upstream.

### Azure for lemmas

* Bad, because it adds network cost and latency to regex-only detection and breaks offline use.

### Drop context enhancement

* Good, because it is the least code.
* Bad, because scores differ from upstream, and low-confidence patterns (for example bare digit runs) lose their main way to rank higher.

## Links

* Refined by ADR-0019, ADR-0026
* Upstream: `presidio-analyzer/presidio_analyzer/context_aware_enhancers/lemma_context_aware_enhancer.py`
