# Presidio attribution: MIT license and port statement, without the upstream NOTICE file

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-12-01

## Context and Problem Statement

ADR-0016 rule 1 requires the repo to include Presidio's MIT copyright and permission notice "and the content of its NOTICE file". Upstream's `NOTICE` (repository root at the pinned SHA `1d597a971e5a4c2945b73a0605f08f725d6e0378`) is a third-party notice for Presidio's own Python dependencies, among them `regex`, spaCy, OpenCV, pillow and pydicom. Redacta ships none of them. PRD TC-47 already said the file is "not copied wholesale", so the PRD and ADR-0016 disagreed. What must Redacta ship to credit Presidio?

## Decision Drivers

* The MIT license requires its copyright and permission notice to be kept in copies and substantial portions of the software.
* A notice file should list what the package actually redistributes, so users can trust it.
* Attribution to Presidio must stay clear.

## Considered Options

* Presidio's MIT LICENSE text plus a "ported from Presidio" statement, without the upstream NOTICE
* Copy the upstream NOTICE file verbatim

## Decision Outcome

Chosen option: "MIT LICENSE text plus a port statement", because the MIT terms cover the ported code, and the upstream NOTICE describes Python packages Redacta does not redistribute.

Rules:

1. The repo and each package MUST include Presidio's MIT copyright and permission notice ("Copyright (c) Presidio Contributors.").
2. The repo MUST state that Redacta is ported from Presidio, with a link to the upstream repository and the pinned SHA. (Refined: every package carries the statement too, see PRD TC-46.)
3. The upstream `NOTICE` file MUST NOT be copied. Redacta's own third-party notices list only what Redacta redistributes (ADR-0016 rule 5).

### Positive Consequences

* Every notice Redacta ships describes software Redacta actually contains.

### Negative Consequences

* If a later Redacta version redistributes a dependency that upstream's NOTICE covers, that dependency must be added to Redacta's own third-party notices by hand.

## Pros and Cons of the Options

### MIT LICENSE plus port statement

* Good, because it meets the MIT terms for the ported code and lists nothing Redacta does not ship.
* Bad, because a reader comparing with upstream sees a shorter notice set.

### Copy upstream NOTICE

* Good, because nothing upstream wrote is left out.
* Bad, because it names Python packages Redacta does not ship.

## Links

* Refines ADR-0016 (rule 1)
* Upstream NOTICE: https://github.com/data-privacy-stack/presidio/blob/main/NOTICE
