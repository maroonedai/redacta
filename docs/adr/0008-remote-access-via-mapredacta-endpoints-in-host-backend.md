# Remote access via MapRedacta endpoints mounted in the user's own backend

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

Client apps (Blazor WASM, MAUI) can run regex detection locally but cannot call Azure safely, because a key shipped in a client binary is exposed. NER and OCR therefore need a server, as does encryption in Blazor WASM (see ADR-0017). Where does that server come from, and what contract does it expose?

## Decision Drivers

* Clients never hold Azure keys or encryption keys.
* The project runs no infrastructure.
* Reuse the host's existing auth, logging and deployment.
* Clients and servers upgrade on different schedules.
* Endpoints receive untrusted input from the internet.

## Considered Options

* `app.MapRedacta()` in `Redacta.AspNetCore`, mounting analyze, anonymize, deanonymize and image redaction endpoints inside the user's ASP.NET Core backend
* A standalone Redacta service (Docker image) that users deploy
* Clients call Azure directly with keys or tokens they hold

## Decision Outcome

Chosen option: "MapRedacta endpoints in the user's backend", because it keeps keys on the server without the project shipping or running a service.

Rules:

1. Azure credentials and encryption keys MUST exist only on the server side.
2. The endpoints MUST accept the same request and response contracts that `Redacta.Client` sends (see ADR-0009).
3. Routes MUST be versioned as `/redacta/v1/...`. Changes within a contract version MUST be additive only.
4. From contract v2 onward, the server MUST support the current and the previous contract version at the same time. While only v1 exists this rule is deferred (PRD decision 80).
5. Images MUST be uploaded as `multipart/form-data`.
6. Default request limits MUST be 1 MB for text and 10 MB for images, and both MUST be configurable.
7. The endpoints MUST NOT accept user-supplied regex patterns or ad-hoc recognizers (ReDoS risk).
8. Each contract version MUST define a static list of NER entity types. `Redacta.Client` ships that list and uses it to decide which entities need the server.
9. Contract version 1 MUST consist of exactly these endpoints: `POST /redacta/v1/analyze`, `POST /redacta/v1/anonymize`, `POST /redacta/v1/deanonymize` and `POST /redacta/v1/image/redact`. There MUST NOT be a DICOM endpoint; DICOM redaction is in-process only through `IDicomRedactor`. (Refined: the image endpoint's DTOs ship in `Redacta` 1.1.0, see ADR-0020.)

### Positive Consequences

* Users deploy nothing new. The endpoints inherit the host's auth, rate limiting, telemetry and hosting.
* Old clients keep working across one contract version bump.
* No user input reaches the regex engine as a pattern.

### Negative Consequences

* Only ASP.NET Core backends are supported. Hosts on other stacks have to write their own endpoints.
* The endpoints receive raw PII and spend the host's Azure budget (see ADR-0010).
* Two contract versions live in the server code at once.
* Adding a NER entity type for clients needs a new contract version, because the list is static per version.
* `Redacta.AspNetCore` depends on `Redacta.Image`, so every host carries SkiaSharp (see ADR-0003).

## Pros and Cons of the Options

### MapRedacta in the host backend

* Good, because there is no infrastructure and auth is integrated.
* Bad, because it is ASP.NET Core only.

### Standalone service

* Good, because it works from any client stack.
* Bad, because it is infrastructure to build, publish and patch, which is explicitly out of scope, and users would need a second deployment.

### Client-held keys

* Good, because it is the simplest topology.
* Bad, because keys can be pulled from WASM and MAUI binaries, giving an open line to the user's Azure bill. This is rejected outright.

## Links

* Refined by ADR-0009, ADR-0010, ADR-0020
* Related: ADR-0006, ADR-0017, ADR-0025
