# Publish to nuget.org via GitHub Actions Trusted Publishing

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

Packages are built in GitHub Actions in `maroonedai/redacta` and published under the `maroonedai` nuget.org organization. How should CI authenticate to nuget.org?

## Decision Drivers

* No long-lived secrets, since one maintainer can't afford a leaked-key incident.
* Reproducible releases from CI, not from a laptop.

## Considered Options

* nuget.org Trusted Publishing (GitHub OIDC, short-lived credentials)
* A long-lived nuget.org API key stored as a GitHub secret
* Manual `dotnet nuget push` from the maintainer's machine

## Decision Outcome

Chosen option: "Trusted Publishing", because it removes long-lived API keys while keeping publishing in CI.

Rules:

1. CI MUST NOT store a nuget.org API key.
2. The `maroonedai` nuget.org organization MUST be created before the first publish (created 2026-12-02). The `Redacta.*` ID prefix reservation SHOULD be requested from nuget.org (corrected 2026-12-01).

### Positive Consequences

* No secret to rotate or leak. Publishing is tied to the repository and workflow.
* Trusted Publishing policies have a scope for publishing new packages, so the first push of a never-published package ID needs no API key either.

### Negative Consequences

* Depends on nuget.org's Trusted Publishing feature and its policy setup.
* Package IDs are not protected until the prefix is reserved, which nuget.org staff grant on request (corrected 2026-12-01: no nuget.org rule requires a published package first).

## Pros and Cons of the Options

### Trusted Publishing

* Good, because credentials are short-lived and there is no secret management.
* Bad, because it is a newer mechanism with a one-time policy setup.

### Long-lived API key

* Good, because it is a widely documented pattern.
* Bad, because a secret has to be rotated and can leak or be exfiltrated.

### Manual push

* Good, because there is no CI setup.
* Bad, because builds are not reproducible and the result depends on the maintainer's machine.

## Links

* https://learn.microsoft.com/en-us/nuget/nuget-org/trusted-publishing
