# Port regexes with [GeneratedRegex], verify with upstream golden tests, and record deviations

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

v1 ports all 18 upstream countries (78 recognizer files) plus the generic recognizers, and the anonymizer operators (corrected 2026-12-01). Upstream uses the third-party Python `regex` module (`import regex as re` in `pattern_recognizer.py`) with default flags `DOTALL | MULTILINE | IGNORECASE`. .NET `Regex` differs from it in some ways. Python's `regex` supports syntax .NET lacks, such as possessive quantifiers, and case folding and `\b`/`\w` behavior can differ. How should regexes be ported, and what counts as "correct" for the analyzer and the anonymizer?

## Decision Drivers

* Strict AOT and trim safety in core.
* Correctness must be verifiable without running Python.
* Startup cost in WASM and MAUI.
* Upstream drift over time.
* Pathological input must not hang an analyze call.

## Considered Options

* `[GeneratedRegex]` source-generated regexes; expected spans taken from upstream test files; deviation list
* Runtime `new Regex(..., RegexOptions.Compiled)` from pattern strings copied from upstream; same tests
* Port behavior by hand (non-regex parsers) where patterns are awkward
* Run Python Presidio in CI to produce the expected results

## Decision Outcome

Chosen option: "`[GeneratedRegex]` + golden tests + deviation list", because patterns are checked at compile time and AOT-friendly, and parity is measured against fixed upstream expectations without Python.

Rules:

1. Every ported upstream analyzer test case MUST produce a 100% span match (entity type, start, end), or have an entry in the documented deviation list.
2. Every ported upstream anonymizer test case MUST produce the upstream expected output, or have an entry in the deviation list. The bar is the same as for the analyzer.
3. Upstream expected score ranges MUST be reported by the test run but MUST NOT fail it.
4. Each deviation entry MUST name the upstream test, the expected and actual result, and the reason (for example a .NET regex semantic difference, or no lemma, see ADR-0005).
5. Expected results MUST come from upstream test files. Python MUST NOT run anywhere in the build or tests.
6. Upstream's default flags MUST map to `RegexOptions.IgnoreCase | Singleline | Multiline`. Patterns SHOULD add `CultureInvariant`. (Refined: now MUST, see ADR-0022.)
7. Built-in patterns MUST use `[GeneratedRegex]`. User-supplied patterns (ad-hoc recognizers in code) MAY use runtime `Regex`.
8. The repo MUST record the upstream commit SHA that was ported, and each release SHOULD review the upstream diff since that SHA. (Refined: now MUST, see ADR-0024.) The v1 baseline is `1d597a971e5a4c2945b73a0605f08f725d6e0378` (2026-11-24, presidio-analyzer 2.2.366).
9. Every regex match MUST run with a timeout. Built-in `[GeneratedRegex]` patterns MUST use a fixed 1-second timeout set at compile time. User-supplied patterns MUST use the timeout from options, which defaults to 1 second.
10. A pattern that times out MUST be skipped for that call, and a warning MUST be logged. The warning MUST NOT contain the input text or any matched value.

### Positive Consequences

* Invalid patterns fail at build time. There is no regex compilation at startup.
* The deviation list states parity honestly instead of claiming it, for both analyzer and anonymizer.
* A catastrophic-backtracking pattern costs at most the timeout per pattern instead of hanging the call.

### Negative Consequences

* Python `regex`-only syntax must be rewritten by hand, at the risk of subtle changes.
* With about 88 recognizer files to port (101 `.py` files under `predefined_recognizers/`), there are many test cases to port (corrected 2026-12-01). It is the largest work item in v1.
* Test expectations stay fixed at the recorded SHA. Upstream fixes after that point are missed until the next review.
* `[GeneratedRegex]` takes its timeout as a compile-time attribute argument, so the timeout of built-in patterns is fixed at 1 second and cannot be changed through options (rule 9). Only user-supplied patterns honor the configured value.
* A skipped pattern silently lowers recall for that call. Only the logged warning shows it.

## Pros and Cons of the Options

### [GeneratedRegex] + golden tests + deviation list

* Good, because it is AOT-safe, checked at compile time and fast to start.
* Bad, because patterns must be compile-time constants, so dynamic composition needs a separate path.

### Runtime compiled Regex

* Good, because patterns can be pasted almost verbatim.
* Bad, because `RegexOptions.Compiled` is ignored under Native AOT and falls back to the interpreter, which is slower. Errors surface only at run time.

### Hand-written parsers

* Good, because it avoids regex semantic differences entirely.
* Bad, because it is much more code and much further from upstream, which makes syncing harder.

### Python in CI

* Good, because expected results would be exact.
* Bad, because it breaks the "no Python at any point" constraint.

## Links

* Refines ADR-0001
* Refined by ADR-0022, ADR-0024
* Related: ADR-0008 (HTTP endpoints do not accept user-supplied regex)
