# Every release reviews the upstream Presidio diff

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-12-01

## Context and Problem Statement

ADR-0006 rule 8 requires the repo to record the upstream commit SHA that was ported, and says each release SHOULD review the upstream diff since that SHA. PRD R26 and TC-49 say MUST. Redacta's golden tests are pinned to that SHA, so upstream changes never break the build, and drift stays invisible unless someone reads the diff. Upstream changes after the pin can matter to Redacta: four days after the v1 baseline, upstream commit `ab2dd2af` ("keep analyzed text out of context and iban logs") changed what the analyzer logs. Is the review optional or required?

## Decision Drivers

* Bug, privacy and security fixes upstream should reach Redacta.
* "Presidio parity" should describe a recent upstream, not only the 2026-11-24 baseline.
* The review must stay cheap for one maintainer.

## Considered Options

* Every release MUST review the upstream diff since the recorded SHA
* Each release SHOULD review it (ADR-0006 rule 8 as written)
* Review only when upstream publishes a new version, and before every Redacta minor or major release

## Decision Outcome

Chosen option: "Every release MUST review the upstream diff", because a required step that usually takes minutes is cheaper than missing a fix.

Rules:

1. Each release MUST review `git diff <recorded SHA>..<latest upstream>` for the paths TC-49 lists.
2. Each changed file MUST be sorted into one of four outcomes:
   * changed upstream test cases are re-extracted (TC-36) and run as golden tests;
   * changed recognizer patterns, scores or context words are ported to C#;
   * changed logic (validators, anonymizer engine, image redactor) is rewritten in C#;
   * Python-only changes (dependencies, packaging, spaCy, logging internals) are recorded as not applicable.
3. Ported changes and new deviation entries MUST land in the same pull request that bumps the recorded SHA. A review that finds nothing to port still bumps the SHA.

### Positive Consequences

* Upstream fixes reach Redacta within one release.
* The recorded SHA always shows how current the port is.

### Negative Consequences

* Every release, including a patch, carries a review step.

## Pros and Cons of the Options

### MUST every release

* Good, because drift never accumulates silently.
* Bad, because even a quiet upstream needs the step done.

### SHOULD

* Good, because a busy release can skip it.
* Bad, because skipped reviews let drift pile up unseen.

### On upstream release and Redacta minor or major only

* Good, because patch releases skip the step.
* Bad, because a fix merged upstream but not yet released waits for upstream's release.

## Links

* Refines ADR-0006 (rule 8)
* PRD R26, TC-49, decision 20
