# Redacta.Azure auto-chunks long text internally

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

The synchronous Azure AI Language PII API allows 5,120 characters per document, measured in `StringInfo.LengthInTextElements`, and 5 documents per PII request (limits differ by feature: NER and Entity Linking also allow 5, Sentiment Analysis and Key Phrase Extraction allow 10; corrected 2026-12-01). Upstream's recognizer sends the whole text as one document (`recognize_pii_entities([text], ...)`), so longer input fails or is cut off. How should Redacta handle long text?

## Decision Drivers

* `Analyze(text)` must work for any length without the caller knowing about Azure limits.
* Offsets must stay correct against the original text.
* Avoid missing entities that cross a chunk boundary.
* No silent partial results.

## Considered Options

* Automatic chunking inside `AzureLanguageRecognizer`
* Throw if the text is over the limit, and let callers chunk
* Use Azure's asynchronous (long-running) analyze API

## Decision Outcome

Chosen option: "Automatic chunking", because callers get one-call semantics and boundary entities are caught by overlapping chunks.

Rules:

1. Chunk length MUST be measured in text elements and MUST NOT exceed 5,120.
2. Splits MUST fall on sentence boundaries, or whitespace if there is none, with about 200 characters of overlap between neighboring chunks. (Refined: when 5,120 text elements contain neither, a split MAY fall on any text-element boundary, see PRD TC-28 and decision 105.)
3. Up to 5 chunks MUST be sent per request (the PII limit; previously 10) (corrected 2026-12-01).
4. Result offsets MUST be shifted back to the original text's coordinates.
5. Overlapping results of the same entity type MUST be merged into one result whose span is the union of both spans and whose score is the higher of the two.
6. If any chunk or document returns an error, the whole analyze call MUST throw. Partial results MUST NOT be returned.
7. The limits MUST be constants. There is no configuration option in v1.

### Positive Consequences

* Works transparently for documents of any size.
* An entity split by a chunk boundary is reported once with its full span.

### Negative Consequences

* Overlap adds billed characters, so cost is slightly higher than the raw length.
* One failing chunk discards the results of every other chunk in the call.
* Union merging can widen a span if two different same-type entities touch inside the overlap.
* Chunks are counted in text elements while results are mapped back by string index. `Azure.AI.TextAnalytics` defaults `StringIndexType` to `Utf16CodeUnit` (SDK `Constants.cs`, line 10), so returned offsets are .NET string indices and need no conversion. Tests must still cover surrogate pairs and combining characters.
* Constants need a code change if Azure changes its limits.

## Pros and Cons of the Options

### Auto-chunking

* Good, because it is transparent to callers and handles boundaries.
* Bad, because it is extra code and adds overlap cost.

### Throw over the limit

* Good, because it is trivial.
* Bad, because every caller reimplements chunking and boundary entities get missed.

### Async API

* Good, because it has higher per-document limits.
* Bad, because polling adds latency and complexity to a synchronous analyze call. It was rejected on that basis; its limits and latency were not measured.

## Links

* https://learn.microsoft.com/en-us/azure/ai-services/language-service/concepts/data-limits
* Refines ADR-0002
