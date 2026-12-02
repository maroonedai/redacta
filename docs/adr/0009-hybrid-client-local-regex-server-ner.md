# Hybrid Redacta.Client: local regex, server only for NER, image and encryption

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

`Redacta.Client` implements the same `IPiiAnalyzer`, `IAnonymizer` and `IDeanonymizer` (plus an image method) as the in-process library, so client code doesn't change. Should the client send all analysis to the server, or run what it can locally, and how are the two result sets combined?

## Decision Drivers

* Responsive UI: instant feedback for pattern-based PII.
* Send as little raw PII over the wire as possible.
* The same interface and the same results as the in-process library.
* No silent loss of detection.

## Considered Options

* Hybrid: run core regex and checksum recognizers locally, and call the server only for NER entities, images and encryption
* Thin client: everything goes to the server
* Local only: no server calls, no NER on clients

## Decision Outcome

Chosen option: "Hybrid", because regex results come back instantly and offline, and NER is still available.

Rules:

1. The client MUST call the server only when the requested entities include an entity from the contract's static NER list (see ADR-0008), for image redaction, or for anonymize and deanonymize calls that use the encrypt or decrypt operator (see ADR-0017).
2. For client calls, the server MUST run only remote recognizers.
3. The client MUST merge local and remote results, deduplicate them with the same rules as in-process analysis, and only then apply the score threshold and the allow list. (Refined: the threshold comes before deduplication, as in-process analysis does, see PRD decision 111.)
4. If the client cannot reach the server, the call MUST throw. It MUST NOT return partial local-only results.
5. Serialization MUST use `System.Text.Json` source generation (strict AOT, see ADR-0003).
6. `Redacta.Client` MUST implement `IDeanonymizer` by calling `POST /redacta/v1/deanonymize`. Decryption runs on the server with the server-configured key; the client never holds the key.
7. The client image method MUST call `POST /redacta/v1/image/redact`.

### Positive Consequences

* Regex-only scenarios cost nothing on the server and work offline.
* Regex runs once per call, not on both sides.
* Applying threshold and allow list after the merge gives the same result as in-process analysis.

### Negative Consequences

* Two execution paths can disagree. Tests must show that hybrid output equals in-process output for the same configuration.
* Text that needs NER still travels to the server.
* A call that needs NER fails entirely while offline, even though local results were available.

## Pros and Cons of the Options

### Hybrid

* Good, because it gives the lowest latency and lowest server cost.
* Bad, because merge logic and two paths to keep consistent add complexity.

### Thin client

* Good, because it is the simplest client, with one source of truth.
* Bad, because every keystroke-level check needs a round trip, and all text goes over the wire.

### Local only

* Good, because it is private and offline.
* Bad, because it gives no NER on clients, so PERSON, LOCATION and similar are missed.

## Links

* Refines ADR-0008
* Related: ADR-0017
