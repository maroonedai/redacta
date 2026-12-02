# CultureInvariant is required on every built-in pattern

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-12-01

## Context and Problem Statement

ADR-0006 rule 6 maps upstream's default flags to `RegexOptions.IgnoreCase | Singleline | Multiline` and says patterns SHOULD add `CultureInvariant`. PRD TC-21 says MUST. Without `CultureInvariant`, `IgnoreCase` uses the current culture's casing rules. Under `tr-TR`, `Regex.IsMatch("I", "i", RegexOptions.IgnoreCase)` returns false, and it returns true once `CultureInvariant` is added (checked on .NET on 2026-12-01). Upstream's Python `regex` matching does not depend on the process culture. Should `CultureInvariant` be optional or required?

## Decision Drivers

* Detection results must not change with the host's culture.
* Parity with upstream, whose case-insensitive matching ignores the machine locale.

## Considered Options

* `CultureInvariant` MUST be set on every built-in pattern
* `CultureInvariant` SHOULD be set (ADR-0006 rule 6 as written)

## Decision Outcome

Chosen option: "MUST", because a recognizer that silently misses matches on Turkish-locale hosts is a correctness bug, not a style choice.

Rules:

1. Every built-in `[GeneratedRegex]` pattern MUST include `RegexOptions.CultureInvariant` alongside the flags ADR-0006 rule 6 maps.
2. A test MUST run the golden tests, or a representative subset, under the `tr-TR` culture.

### Positive Consequences

* Results are the same on every host culture.

### Negative Consequences

* One more option to keep on every pattern; a missing one is caught only by the `tr-TR` test.

## Pros and Cons of the Options

### MUST

* Good, because the Turkish-I failure cannot ship.
* Bad, because it adds a culture-specific test run.

### SHOULD

* Good, because it leaves room for a pattern that wants culture-aware casing.
* Bad, because no built-in pattern needs that, and a forgotten flag fails only on some hosts.

## Links

* Refines ADR-0006 (rule 6)
* PRD TC-21
