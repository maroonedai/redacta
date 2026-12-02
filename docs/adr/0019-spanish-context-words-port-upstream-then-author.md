# Spanish context words: port upstream's, author the rest

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-12-01

## Context and Problem Statement

ADR-0005 rule 3 says Redacta ships Spanish context words for the generic recognizers and the Spain recognizers. Decision 5 assumed upstream's context words are English only, so Redacta would write all Spanish words itself. That premise is wrong at the pinned upstream SHA: the Spain recognizers carry Spanish words in code (for example `country_specific/spain/es_nif_recognizer.py:29`, `CONTEXT = ["documento nacional de identidad", "DNI", "NIF", "identificación"]`), and `conf/default_recognizers.yaml` lines 34–35 give `CreditCardRecognizer` a Spanish context list (`tarjeta`, `credito`, `visa`, ...). Where should Redacta's Spanish context words come from?

## Decision Drivers

* Parity with upstream wherever upstream has an answer (decision 12).
* Less authoring work in Phase 1.
* Every Spanish word needs a test.

## Considered Options

* Port upstream's Spanish words where they exist, author the rest
* Author all Spanish words, ignoring upstream's

## Decision Outcome

Chosen option: "Port upstream's Spanish words where they exist, author the rest", because upstream's words are already reviewed and maintained upstream. Upstream does not test them (corrected 2026-12-02, see ADR-0027).

Rules:

1. Recognizers that have Spanish context words upstream (the Spain recognizers in code, and `CreditCardRecognizer` through `default_recognizers.yaml`) MUST use those words unchanged.
2. Redacta MUST author Spanish context words only for the generic recognizers that have none upstream.
3. Ported Spanish words are covered by ported upstream tests. Authored words MUST have their own tests (TC-41). (Refined: every Spanish word, ported or authored, needs a Redacta test, see ADR-0027.)

### Positive Consequences

* Spanish behavior matches upstream wherever upstream defines it.
* Fewer words to write and justify.

### Negative Consequences

* Two sources of Spanish words, so the source of each list must be recorded next to it.

## Links

* Refines ADR-0005 (rule 3)
* Refined by ADR-0027
* Related: ADR-0006
