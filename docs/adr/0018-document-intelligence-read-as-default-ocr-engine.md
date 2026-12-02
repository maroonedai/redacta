# Azure Document Intelligence Read as the default OCR engine, Azure AI Vision Read as opt-in

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-12-01

## Context and Problem Statement

ADR-0012 put both Azure OCR engines behind `IOcrEngine` and made Azure AI Vision Read the default. Microsoft has since announced that "the Image Analysis 4.0 service in Azure Vision in Foundry Tools is deprecated and will be retired on September 25, 2028, after which calls made to the service will fail", and its migration guide points OCR and Read users to Document Intelligence. Vision Read is the `VisualFeatures.Read` feature of that service (`Azure.AI.Vision.ImageAnalysis` 1.0.0). A default engine with a published end date would break every user who keeps the default. Which engine should be the default?

## Decision Drivers

* The default must keep working for the life of v1 and beyond, with no forced migration for users who never chose an engine.
* Screenshots, photos and DICOM burned-in text still need OCR.
* `IOcrEngine` already hides which engine runs, so the switch changes configuration, not redaction logic.

## Considered Options

* Document Intelligence Read as the default, Vision Read as opt-in until its retirement
* Keep Vision Read as the default and document the retirement
* Ship Document Intelligence Read only

## Decision Outcome

Chosen option: "Document Intelligence Read as the default", because it is the engine Microsoft names as the OCR replacement, and the default should not have a known end date.

Rules:

1. `Redacta.Image` MUST depend on `IOcrEngine`, not on a specific OCR SDK, for redaction logic.
2. `IOcrEngine` MUST be asynchronous, so the polling-based Document Intelligence engine fits behind it.
3. The default engine MUST be Azure Document Intelligence Read, built on `Azure.AI.DocumentIntelligence` 1.0.0. It is used for screenshots, photos, DICOM burned-in text, scanned forms and ID documents.
4. Azure AI Vision Read, built on `Azure.AI.Vision.ImageAnalysis` 1.0.0, MUST be opt-in through a builder extension (for example `.UseVisionReadOcr(...)`). Docs MUST state its retirement date, 2028-09-25. The engine MUST be removed in the first major version of `Redacta.Image` after that date.
5. Both engines MUST ship in `Redacta.Image`. There is no separate OCR package (see ADR-0003).
6. PDF redaction MUST NOT be in v1. Input is PNG and JPEG only, even though Document Intelligence accepts PDF.
7. OCR from client apps MUST go through the host's MapRedacta image endpoint, `POST /redacta/v1/image/redact` (see ADR-0008). Azure credentials stay on the server.
8. Image redaction MUST require a language, as text analysis does. Upstream's default of `en` is not kept.

### Positive Consequences

* The default engine has no announced retirement.
* Upstream's image-redactor also supports Document Intelligence, which gives a behavioral reference for ported tests.
* Users who prefer Vision Read's synchronous call can still opt in until 2028-09-25.

### Negative Consequences

* Every default OCR call is asynchronous with polling, which adds latency to MapRedacta image requests and to screenshot and photo redaction.
* The Document Intelligence free tier (F0) accepts files up to 4 MB, below Redacta's 10 MB default image limit. Docs must say that F0 users lower the limit or use the paid tier (500 MB).
* Images leave the process for Azure, with the same residency and cost concerns as ADR-0002.
* Two SDKs and two integration-test setups remain until Vision Read is removed.

## Pros and Cons of the Options

### Document Intelligence default, Vision opt-in

* Good, because the default outlives the Vision retirement and the switch needs no API change.
* Bad, because the default path is asynchronous.

### Keep Vision default

* Good, because the synchronous default suits the request/response endpoint.
* Bad, because every user on the default breaks on 2028-09-25 unless they reconfigure.

### Document Intelligence only

* Good, because it is one SDK and the least code.
* Bad, because users lose the synchronous engine before it is retired, and ADR-0012's two-engine design already covers the opt-in at about 3–4 days of extra work.

## Links

* Supersedes ADR-0012
* Related: ADR-0003, ADR-0008, ADR-0013
* Image Analysis 4.0 retirement: https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-image-analysis
* Migration guide (OCR and Read to Document Intelligence): https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/migration-options
