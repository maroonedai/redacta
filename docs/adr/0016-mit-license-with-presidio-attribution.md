# MIT license with Presidio attribution; no "Presidio" in package names

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

Redacta is a port of Presidio. Presidio is MIT licensed ("Copyright (c) Presidio Contributors.") and ships a `NOTICE` file. Presidio was originally created by Microsoft and is now community-governed under the `data-privacy-stack` organization (upstream [project_transition.md](https://github.com/data-privacy-stack/presidio/blob/main/docs/project_transition.md)) (corrected 2026-12-01). Redacta also redistributes third-party packages under their own licenses, among them fo-dicom (MS-PL). Which license should Redacta use, and how should it credit Presidio and its dependencies?

## Decision Drivers

* The port is derived from MIT code, whose notice must be preserved.
* Third-party licenses of shipped dependencies must be acknowledged.
* Easy adoption by commercial and OSS users.
* Avoid suggesting an official Microsoft or Presidio product.

## Considered Options

* MIT, keeping Presidio's LICENSE and NOTICE attribution
* Apache-2.0, keeping Presidio's MIT notice
* A copyleft license (LGPL or GPL)

## Decision Outcome

Chosen option: "MIT with Presidio attribution", because it matches upstream, is the simplest for adopters and meets the attribution requirement.

Rules:

1. The repo MUST include Presidio's MIT copyright and permission notice, and the content of its NOTICE file. (Refined: the NOTICE file is not copied, see ADR-0021 rule 3.)
2. Package IDs MUST NOT contain "Presidio".
3. The README MUST describe Redacta as a "port of Presidio (originally created by Microsoft); not affiliated with Microsoft".
4. The README MUST NOT describe Presidio as a current Microsoft project.
5. The repo MUST include a third-party notices file listing each redistributed dependency with its license, including fo-dicom (MS-PL), SkiaSharp (MIT) and, if adopted after its spike, libphonenumber-csharp (Apache-2.0). (Refined: direct references only; transitive packages carry their own notices, see PRD decision 106.)
6. Redacta's own MIT license MUST use the copyright line "Copyright (c) Redacta contributors". No personal names appear in the license or package metadata; authorship is "maroonedai maintainers".

### Positive Consequences

* It is under the same license as upstream, so there are no compatibility questions.
* The wording credits Microsoft's origin without implying endorsement or current ownership.

### Negative Consequences

* No explicit patent grant (Apache-2.0 has one).
* The third-party notices file must be updated whenever a dependency is added or changes license.

## Pros and Cons of the Options

### MIT

* Good, because it is permissive, the same as upstream, and minimal to apply.
* Bad, because it has no patent grant.

### Apache-2.0

* Good, because it includes an explicit patent grant and a NOTICE convention.
* Bad, because two licenses then sit side by side in the repo (Apache for new code, MIT for ported code), which adds friction for a small project.

### Copyleft

* Bad, because it would deter commercial adoption, against the "community .NET library" goal.

## Links

* Refined by ADR-0021
* Upstream LICENSE and NOTICE: https://github.com/data-privacy-stack/presidio
