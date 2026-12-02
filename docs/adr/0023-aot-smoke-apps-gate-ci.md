# Native AOT and trimmed WASM smoke apps gate CI

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-12-01

## Context and Problem Statement

ADR-0003 rule 1 requires the strict-tier packages (`Redacta`, `Redacta.Hosting`, `Redacta.Client`) to build with zero trim and AOT analyzer warnings, and says CI SHOULD publish a Native AOT smoke app that references them. PRD TC-6 says CI MUST publish a NativeAOT console app and a trimmed Blazor WASM app, and that any trim or AOT warning fails the build. Analyzer warnings in a library build do not catch everything: some warnings only appear when an app that uses the library is published with `PublishAot` or trimming. Is the smoke app optional or a gate?

## Decision Drivers

* AOT and trim safety is a headline promise of the strict tier (NFR-02).
* A warning found by a user after release is costlier than a failed CI job.

## Considered Options

* The smoke apps are published on every CI run and any trim or AOT warning fails the build
* The smoke app is recommended but optional (ADR-0003 rule 1 as written)

## Decision Outcome

Chosen option: "The smoke apps gate CI", because only a published app proves the strict tier works for its users.

Rules:

1. CI MUST publish a Native AOT console app that references `Redacta` and `Redacta.Hosting`, and a trimmed Blazor WASM app that references `Redacta.Client`, on every pull request.
2. Any trim or AOT warning from either publish MUST fail the build.

### Positive Consequences

* AOT and trim regressions are caught on the pull request that causes them.

### Negative Consequences

* CI takes longer, because each run publishes two extra apps.

## Pros and Cons of the Options

### Smoke apps gate CI

* Good, because the strict-tier promise is tested the way users consume it.
* Bad, because of the longer CI run.

### Optional smoke app

* Good, because CI is faster.
* Bad, because a warning that only shows at publish time can ship.

## Links

* Refines ADR-0003 (rule 1)
* PRD TC-6, NFR-02
