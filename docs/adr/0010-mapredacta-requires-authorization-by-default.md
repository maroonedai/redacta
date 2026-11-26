# MapRedacta endpoints require authorization by default

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

The MapRedacta endpoints accept raw PII and call paid Azure resources. If they are mapped without authentication, they become an open PII proxy billed to the host. What should the default be?

## Decision Drivers

* Secure by default. A misconfiguration should fail closed.
* The host keeps control of its own auth scheme, policies and rate limiting.

## Considered Options

* Call `RequireAuthorization()` by default. The host must call `AllowAnonymous()` explicitly to opt out.
* Anonymous by default, with documentation telling hosts to add auth
* Built-in Redacta auth (for example an API-key header)

## Decision Outcome

Chosen option: "RequireAuthorization by default", because it fails closed and reuses whatever auth the host already has.

Rules:

1. `MapRedacta()` MUST return an endpoint convention builder with `RequireAuthorization()` already applied.
2. Anonymous access MUST require an explicit `AllowAnonymous()` call by the host.
3. Documentation MUST warn that anonymous mapping exposes a PII proxy on the host's Azure bill.
4. `MapRedacta()` MUST NOT apply a rate-limiting policy. Rate limiting is left to the host, and documentation SHOULD show how to attach one to the returned builder.

### Positive Consequences

* A missing auth setup surfaces as a failure, not as an open endpoint.
* Hosts keep a single rate-limiting configuration of their own.

### Negative Consequences

* Hosts without authentication and authorization middleware configured get runtime failures until they set it up. Samples must show the setup.
* An authenticated caller can still run up the host's Azure bill if the host adds no rate limiting.

## Pros and Cons of the Options

### RequireAuthorization by default

* Good, because it fails closed and works with any ASP.NET Core auth scheme.
* Bad, because it adds friction for quick demos.

### Anonymous by default

* Good, because it works without any setup.
* Bad, because one forgotten line exposes PII and cost.

### Built-in Redacta auth

* Bad, because it duplicates host auth, adds secrets to manage and expands security scope for one maintainer.

## Links

* Refines ADR-0008
