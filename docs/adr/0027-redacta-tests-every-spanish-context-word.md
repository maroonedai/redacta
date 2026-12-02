# Every Spanish context word has a Redacta test

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-12-02

## Context and Problem Statement

ADR-0019 ports upstream's Spanish context words unchanged and states that they are "covered by upstream tests" (rule 3). At the pinned SHA that is false. The ES passport test with context words asserts only a score range of 0.05 to 1.0 (`presidio-analyzer/tests/test_es_passport_recognizer.py:26-27`), which passes without any boost. The NIF and NIE tests do not exercise context, and no test loads the Spanish `CreditCardRecognizer` words from `default_recognizers.yaml:34-35`. How should the ported Spanish words be tested?

## Decision Drivers

* A context word that never raises a score should fail a test, not ship silently.
* ADR-0019's choice to port upstream's words stays.

## Considered Options

* Redacta tests every Spanish context word, ported or authored
* Author all Spanish words, as decision 5 had it

## Decision Outcome

Chosen option: "Redacta tests every Spanish context word", because it keeps upstream's maintained word lists and closes the test gap.

Rules:

1. Every Spanish context word, ported from upstream or authored by Redacta, MUST have a Redacta test showing that it raises the score of a match it precedes (TC-41). (Refined: for a match already at 1.0, the test asserts the reported supportive context word, see PRD decision 112.)
2. A ported word that cannot raise a score under the word window (ADR-0005, ADR-0026) MUST go on the deviation list instead.

### Positive Consequences

* A ported word that has no effect is caught before release.

### Negative Consequences

* More test cases to write, under a day of work.

## Pros and Cons of the Options

### Test every Spanish word

* Good, because both word sources get the same check.
* Bad, because the tests are Redacta's to maintain when upstream changes its lists.

### Author all Spanish words

* Good, because one source owns every word.
* Bad, because it drops upstream's lists and makes the upstream diff review (ADR-0024) harder.

## Links

* Refines ADR-0019 (rule 3)
* Related: ADR-0005, ADR-0026
* PRD decision 100
