# Redacta.AspNetCore 0.x references Redacta.Hosting only; Redacta.Image is added at 1.0.0

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-12-01

## Context and Problem Statement

ADR-0003 rule 7 allows `Redacta.AspNetCore` to reference `Redacta.Hosting` and `Redacta.Image`, because the image endpoint needs `Redacta.Image`. Decision 69 ships the text endpoints of `Redacta.AspNetCore` as 0.x in Phase 3 (Sprint 7) and adds the image endpoint after Phase 5. `Redacta.Image` publishes its first 0.x only in Sprint 9. A Sprint 7 `Redacta.AspNetCore` 0.x that references `Redacta.Image` would fail to restore for every consumer until `Redacta.Image` is on nuget.org, with NuGet error NU1101 ("Unable to find package"). How should the 0.x releases reference `Redacta.Image`?

## Decision Drivers

* The text endpoints should ship in Phase 3 without waiting for Phase 5.
* Text-only hosts should not carry SkiaSharp before they need it.
* The package graph test (TC-1, TC-3) must still describe exactly what each release references.

## Considered Options

* `Redacta.AspNetCore` 0.x references only `Redacta.Hosting`; the `Redacta.Image` reference arrives with the image endpoint at 1.0.0
* Publish `Redacta.Image` 0.x before Sprint 7 so `Redacta.AspNetCore` 0.x can reference it

## Decision Outcome

Chosen option: "No `Redacta.Image` reference until 1.0.0", because it keeps the Phase 3 schedule and the sprint plan unchanged.

Rules:

1. `Redacta.AspNetCore` 0.x releases MUST reference `Redacta.Hosting` and MUST NOT reference `Redacta.Image`.
2. The release that adds `POST /redacta/v1/image/redact` (1.0.0) MUST add the `Redacta.Image` reference, and from then on the ADR-0003 rule 7 edge `Redacta.AspNetCore` → `Redacta.Image` applies.
3. The package graph test MUST check the edge set for the release being packed: without `Redacta.AspNetCore` → `Redacta.Image` before 1.0.0, with it from 1.0.0.

### Positive Consequences

* Text endpoints publish in Sprint 7 as planned.
* Text-only hosts on 0.x do not pull SkiaSharp.

### Negative Consequences

* Upgrading `Redacta.AspNetCore` from 0.x to 1.0.0 adds a dependency, and with it SkiaSharp's native assets on Linux hosts (ADR-0013).
* The package graph test has two edge sets to know about.

## Pros and Cons of the Options

### No Image reference until 1.0.0

* Good, because no sprint moves and text-only hosts stay small during 0.x.
* Bad, because the dependency set changes at 1.0.0.

### Publish Image 0.x first

* Good, because ADR-0003 rule 7 holds from the first release.
* Bad, because Phase 5 image work (the Document Intelligence engine and SkiaSharp) would move into Sprints 6–7.

## Links

* Refines ADR-0003 (rule 7)
* Related: ADR-0014, ADR-0020
* PRD decision 69
