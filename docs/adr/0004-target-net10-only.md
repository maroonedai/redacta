# Target net10.0 only

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

Which target frameworks should the Redacta packages build for, and when does that change?

## Decision Drivers

* .NET 8 left support on 2026-11-10. New code should not start on a framework that is out of support.
* Features we rely on: `[GeneratedRegex]`, mature trim and AOT analyzers, and the configuration binding source generator.
* One developer: every extra target multiplies testing and conditional code.

## Considered Options

* `net10.0` only
* `net10.0` + `net8.0`
* `net10.0` + `netstandard2.0` (including .NET Framework)

## Decision Outcome

Chosen option: "`net10.0` only", because it is the supported LTS release and avoids multi-targeting cost.

Rules:

1. Packages MUST target `net10.0` only in v1.
2. When `net12.0` (the next even-numbered release, LTS under Microsoft's release policy) ships, packages MUST add it as a target (corrected 2026-12-01).
3. Packages MUST drop `net10.0` when .NET 10 reaches end of support.

### Positive Consequences

* One build and test matrix. No `#if` branches and no polyfills.
* The latest regex source generator and AOT tooling are available everywhere.
* The target policy follows LTS releases, so users know in advance when a target appears and when it goes.

### Negative Consequences

* Apps on .NET 8/9 or .NET Framework cannot use Redacta until they upgrade.
* Between the `net12.0` release and .NET 10 end of support, packages multi-target, with the matrix and conditional-code cost that brings.
* Non-LTS releases (for example net11.0) get no dedicated target; they consume the `net10.0` build.

## Pros and Cons of the Options

### net10.0 only

* Good, because it is the simplest option and uses the newest APIs.
* Bad, because no one on older runtimes can adopt it.

### net10.0 + net8.0

* Good, because it reaches more users.
* Bad, because net8.0 is out of support, so we would be adding code to support a runtime that no longer gets patches.

### net10.0 + netstandard2.0

* Good, because it reaches the most users, including .NET Framework.
* Bad, because there is no `[GeneratedRegex]` and no AOT/trim annotations, so it needs polyfills and a separate code path for regexes.
