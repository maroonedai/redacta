# Image DTOs ship additively in Redacta 1.1.0, not 1.0.0

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-12-01

## Context and Problem Statement

The wire DTOs and their `JsonSerializerContext` live in `Redacta` core, so `Redacta.AspNetCore` and `Redacta.Client` share one source-generated serializer (TC-34). ADR-0008 rule 9 makes `POST /redacta/v1/image/redact` part of contract version 1. ADR-0014 rule 5 lets `Redacta.AspNetCore` and `Redacta.Client` add the image endpoint and reach 1.0.0 only after Phase 5, when `Redacta.Image` lands. `Redacta` core reaches 1.0.0 in Sprint 7, with the text DTOs and long before the image endpoint exists (corrected 2026-12-01). Should the image request and response DTOs be in `Redacta` 1.0.0?

## Decision Drivers

* `Redacta` 1.0.0 should not ship types for an endpoint no package serves yet.
* Adding types is a minor-version change under SemVer, so it does not break 1.0.0 users.
* Contract version 1 stays one contract; the image route is part of it once it lands.

## Considered Options

* Add the image DTOs additively in `Redacta` 1.1.0, together with the image endpoint
* Ship the image DTOs in `Redacta` 1.0.0, unused until Phase 5

## Decision Outcome

Chosen option: "Add the image DTOs in `Redacta` 1.1.0", because a type that ships before its endpoint can still change shape, and changing a 1.0.0 type would be a breaking change.

Rules:

1. The image DTOs (`/redacta/v1/image/redact` request and response) MUST NOT be part of `Redacta` 1.0.0.
2. They MUST be added additively in `Redacta` 1.1.0, in the same release window as the image endpoint in `Redacta.AspNetCore` and the image call in `Redacta.Client`.
3. `Redacta.AspNetCore` and `Redacta.Client` MUST declare a minimum `Redacta` version of 1.1.0 once they reference the image DTOs (ADR-0014 rule 2).

### Positive Consequences

* The image DTOs can still change shape during Phase 5 without a breaking change to `Redacta`.

### Negative Consequences

* Contract version 1 is complete on the wire only after `Redacta` 1.1.0, so the endpoint list in ADR-0008 rule 9 is served in two steps.

## Pros and Cons of the Options

### Image DTOs in 1.1.0

* Good, because 1.0.0 carries no unused contract types.
* Bad, because clients need `Redacta` 1.1.0 for image redaction.

### Image DTOs in 1.0.0

* Good, because the whole contract version 1 ships in one core release.
* Bad, because a shape change found in Phase 5 would break 1.0.0.

## Links

* Refines ADR-0008 (rule 9) and ADR-0014 (rule 5)
* PRD decision 79, TC-34
