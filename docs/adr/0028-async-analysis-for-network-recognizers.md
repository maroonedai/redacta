# Async analysis for recognizers that call a network service

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-12-02

## Context and Problem Statement

`IRecognizer.Analyze` and `IPiiAnalyzer.Analyze` are synchronous, as `EntityRecognizer.analyze` is upstream. `Redacta.Azure` calls Azure AI Language and `Redacta.AI` calls an `IChatClient`, whose methods are async only. A synchronous recognizer would have to block on those calls. Blazor WASM runs on one thread, so blocking on network I/O there does not work, and in ASP.NET Core it holds a thread per call. How should a recognizer that calls a network service plug into analysis?

## Decision Drivers

* Regex-only analysis keeps its synchronous API, which upstream ports and tests use.
* Network recognizers must not block a thread.
* One analyzer pipeline, with the same deduplication, threshold and allow-list rules on both paths.

## Considered Options

* Add async methods beside the synchronous ones
* Keep the synchronous interfaces and block on the network call

## Decision Outcome

Chosen option: "Add async methods", because it works on every target, including Blazor WASM, without changing the synchronous API.

Rules:

1. `IRecognizer` MUST add `ValueTask<IReadOnlyList<RecognizerResult>> AnalyzeAsync(string text, IReadOnlyCollection<string> entities, CancellationToken cancellationToken)`. Its default implementation MUST return the synchronous `Analyze` result, so pattern recognizers need no change.
2. `IPiiAnalyzer` MUST add `AnalyzeAsync` with the same parameters as `Analyze` plus a `CancellationToken`. It MUST run the same pipeline as `Analyze` (registry filter, recognizers, context, threshold, deduplication, allow list).
3. The Azure and AI recognizers MUST implement `AnalyzeAsync` with their async SDK calls. Their synchronous `Analyze` MUST throw `NotSupportedException` that names `AnalyzeAsync`, rather than block.
4. A synchronous `IPiiAnalyzer.Analyze` call with a registered network recognizer MUST throw the same `NotSupportedException` before any recognizer runs.
5. `Redacta.Client` MUST implement `IPiiAnalyzer.AnalyzeAsync`, because its NER path is an HTTP call.

### Positive Consequences

* Network recognizers work in Blazor WASM and do not hold threads in hosts.
* Pattern-only code and the ported upstream tests stay synchronous.

### Negative Consequences

* Two methods on each core interface, and a caller that adds a network recognizer must switch to `AnalyzeAsync`.

## Pros and Cons of the Options

### Add async methods

* Good, because nothing blocks and the synchronous API stays as upstream has it.
* Bad, because the interfaces grow, and a misuse is found at run time, not at compile time.

### Stay synchronous and block

* Good, because the API is the smallest.
* Bad, because Azure and AI recognizers cannot run in Blazor WASM, and blocking limits host throughput.

## Links

* Related: ADR-0002, ADR-0003, ADR-0009
* PRD decision 109
