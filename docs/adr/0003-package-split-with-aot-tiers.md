# Eight NuGet packages split by dependency, with two AOT/trim tiers

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

Redacta brings in heavy, optional dependencies: the Azure SDKs, Microsoft.Extensions.AI, ASP.NET Core, SkiaSharp (with native binaries) and fo-dicom. Client apps (Blazor WASM, MAUI) need small, trimmable builds. How should the code be split into packages, and which packages must guarantee Native AOT and trim safety?

## Decision Drivers

* A user who only needs regex detection must not pull in Azure, ASP.NET Core, SkiaSharp or fo-dicom.
* Core, DI wiring and the client must trim cleanly in Blazor WASM and MAUI.
* Some third-party dependencies are not guaranteed AOT-safe, and we cannot fix them.
* One developer: few packages to version and release.

## Considered Options

* Eight packages split along dependency boundaries, with strict and best-effort AOT tiers
* One package with everything
* Three packages that mirror upstream (analyzer, anonymizer, image-redactor)
* Eight packages, all strictly AOT-safe

## Decision Outcome

Chosen option: "Eight packages with AOT tiers", because it is the only option that keeps client builds free of heavy dependencies without promising AOT safety for third-party libraries we don't control.

| Package | Contents | Depends on (Redacta packages) | AOT/trim tier |
|---|---|---|---|
| `Redacta` | analyzer, recognizers, context enhancer, anonymizer operators, deanonymize | none | strict |
| `Redacta.Hosting` | `AddRedacta` and options binding | `Redacta` | strict |
| `Redacta.Client` | typed `HttpClient` implementing `IPiiAnalyzer`/`IAnonymizer`/`IDeanonymizer` | `Redacta` | strict |
| `Redacta.Azure` | `AzureLanguageRecognizer`, `AddAzureLanguage` builder extension | `Redacta.Hosting` | best-effort |
| `Redacta.AI` | `LlmRecognizer` over `IChatClient`, its builder extension | `Redacta.Hosting` | best-effort |
| `Redacta.AspNetCore` | `MapRedacta` endpoints | `Redacta.Hosting`, `Redacta.Image` | best-effort |
| `Redacta.Image` | image redaction, `IOcrEngine`, Azure AI Vision Read engine, Azure Document Intelligence Read engine (see ADR-0018; corrected 2026-12-01), SkiaSharp, its builder extension | `Redacta.Hosting` | best-effort |
| `Redacta.Image.Dicom` | DICOM redaction via fo-dicom | `Redacta.Image` | best-effort |

Rules:

1. Strict-tier packages MUST build with zero trim and AOT analyzer warnings (`IsAotCompatible=true`), and CI SHOULD publish a Native AOT smoke app that references them. (Refined: now MUST, see ADR-0023.)
2. `Redacta.Hosting` MUST bind options without reflection (the configuration binding source generator).
3. `Redacta.Client` MUST serialize with `System.Text.Json` source generation.
4. Best-effort packages SHOULD enable the analyzers and document any known warnings rather than suppress them.
5. Core `Redacta` MUST NOT depend on any other Redacta package.
6. There MUST NOT be a ninth package for the ASP.NET Core image endpoint (`POST /redacta/v1/image/redact`). `Redacta.AspNetCore` references `Redacta.Image` directly, and the README MUST document the SkiaSharp Linux native-assets package for hosts. (Refined: from `Redacta.AspNetCore` 1.0.0 only, see ADR-0025.)
7. Package references MUST follow only these edges: `Redacta.Hosting` → `Redacta`; `Redacta.Client` → `Redacta`; `Redacta.Azure`, `Redacta.AI` and `Redacta.Image` → `Redacta.Hosting`; `Redacta.Image.Dicom` → `Redacta.Image`; `Redacta.AspNetCore` → `Redacta.Hosting` and `Redacta.Image`. `Redacta.Hosting` MUST NOT reference any provider package (`Redacta.Azure`, `Redacta.AI`, `Redacta.Image`, `Redacta.Image.Dicom`). Provider packages reference `Redacta.Hosting` because their builder extensions (e.g. `services.AddRedacta().AddAzureLanguage(...)`) need the builder type, and core `Redacta` holds no DI abstractions. (Refined: the `Redacta.AspNetCore` → `Redacta.Image` edge starts at 1.0.0, see ADR-0025.)

Amendment (2026-11-26): provider packages `Redacta.Azure`, `Redacta.AI` and `Redacta.Image` previously referenced core `Redacta` directly. They now reference `Redacta.Hosting` so they can ship builder extensions on the type returned by `AddRedacta()`; the "Depends on" column and rule 7 were added. Recorded as PRD decision 78.

### Positive Consequences

* Regex-only users get one small dependency-light package. Medical-imaging dependencies stay out of non-medical apps.
* The anonymizer lives in core, so analyze-then-anonymize needs a single package.

### Negative Consequences

* Eight packages to version, document and release (see ADR-0014 for versioning).
* Users have to know which packages to combine. The README needs a package matrix.
* Best-effort packages may produce AOT warnings in the user's app.
* Every host that maps the endpoints carries SkiaSharp native assets and both OCR SDKs, even if it never redacts images.

## Pros and Cons of the Options

### Eight packages with AOT tiers

* Good, because each dependency is opt-in.
* Good, because the AOT promise covers only what we can guarantee.
* Bad, because of more release overhead for one maintainer.

### One package

* Good, because it is the simplest to release and to discover.
* Bad, because every user pulls Azure, ASP.NET Core, SkiaSharp and fo-dicom, and WASM and MAUI apps grow larger.

### Three packages that mirror upstream

* Good, because the structure is familiar to Presidio users.
* Bad, because the analyzer package would still pull the Azure SDK and the image package would still pull fo-dicom. It doesn't follow dependency boundaries.

### Eight packages, all strict

* Good, because AOT is uniform.
* Bad, because it depends on third-party AOT support (Azure SDK, SkiaSharp native assets, fo-dicom) that we cannot guarantee or fix.

## Links

* Refined by ADR-0014, ADR-0023, ADR-0025
* Related: ADR-0018
