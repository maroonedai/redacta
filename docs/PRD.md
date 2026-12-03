# PRD Title: Redacta — .NET 10 port of Presidio (PII detection, anonymization, image redaction)

**Author:** maroonedai maintainers
**Team:** 1 developer (side project).

| Role | Name |
|---|---|
| Product Manager | maroonedai maintainers |
| Engineering Lead/Team Lead | maroonedai maintainers |
| Designer | N/A (no UI surface) |
| Approvers/Sign-Off | maroonedai maintainers |

**PM Epic:** Created by the backlog step (GitHub Projects in maroonedai/redacta)
**Status of PRD:** Backlog

---

## One Pager

### Overview

Redacta is an open-source family of eight .NET 10 NuGet packages for PII detection, anonymization and image redaction. It is a C#-only port of the analyzer, anonymizer and image-redactor modules of Presidio, released under MIT. Presidio was originally created by Microsoft and is now community-governed under data-privacy-stack. The README will say: "port of Presidio (originally created by Microsoft); not affiliated with Microsoft". The word "Presidio" does not appear in any package name.

One API works in ASP.NET Core backends, console and worker apps, Blazor WASM and MAUI. Regex and checksum recognizers run locally and in-process. Named-entity recognition (names, locations) uses Azure AI Language PII. An optional LLM recognizer runs over any `Microsoft.Extensions.AI` `IChatClient`. Image redaction reads text with Azure Document Intelligence Read by default, or Azure AI Vision Read as an opt-in until its retirement on 2028-09-25.

The first consumers are the maintainers' own apps and the general .NET OSS community. Source lives at GitHub `maroonedai/redacta`. Packages go to nuget.org under the `maroonedai` nuget.org organization (created 2026-12-02; the GitHub organization `maroonedai` also exists). The docs site is generated with docfx and published on GitHub Pages.

### Problem

Presidio is the reference open-source PII toolkit, but it is Python. A .NET team that wants it has three options today:

- Run Presidio as a separate Docker service and call it over REST.
- Write recognizers from scratch.
- Skip PII handling.

The Docker route adds a Python runtime and a service to operate. It cannot run inside Blazor WASM or MAUI, so client apps have no local detection at all. The decision log records the driver as a community .NET library for the ecosystem, usable client-side, and explicitly not a REST wrapper over Presidio Docker.

Evidence of demand beyond the maintainers' own apps (issues, forum threads, user requests): None collected yet.

### Objectives

1. Provide a single .NET API for PII analysis and anonymization that works server-side and client-side (Blazor WASM, MAUI) with no Python dependency.
2. Match upstream behavior on ported tests: every ported upstream regex-recognizer and anonymizer test case either matches its expected result exactly or has an entry in a documented deviation list.
3. Cover the same entity breadth as upstream's regex and checksum recognizers: generic recognizers plus all 18 upstream countries (78 country recognizer files), for English and Spanish text.
4. Make secure use the default. Clients never hold Azure keys or encryption keys, and `MapRedacta` endpoints require authorization unless the host explicitly opts out.
5. Release 0.x previews of each package as its phase lands, then 1.0.0 per package, within about 16 to 18 weeks of side-project time, with a published docs site, samples and a keyless CI publishing pipeline.

### Constraints

1. One developer, side project. The plan is about 16 to 18 weeks, starting 2026-12-07 (decision 84). Bus factor is 1.
2. Target framework is `net10.0` only in v1. There is no net8.0, netstandard2.0 or .NET Framework. `net12.0` is added when it ships (the next even-numbered release, LTS under Microsoft's release policy), and `net10.0` is dropped at its end of support.
3. No Python at any point. Expected test spans come from upstream test files, read as data and never executed. No Python interop or compatibility is offered.
4. No infrastructure is maintained by the project. Users create their own Azure Language, Vision and (optionally) Document Intelligence resources. Docs give `az` CLI steps only.
5. Azure AI Language sync PII limits: 5,120 characters per document (counted in `StringInfo.LengthInTextElements`) and 5 documents per PII request (limits differ by feature: NER and Entity Linking also allow 5, Sentiment Analysis and Key Phrase Extraction allow 10). The async Language API is not used.
6. Text and images sent to Azure leave the user's process boundary. They go to the user's own resource, and data residency is the user's responsibility.
7. Azure cost (text billed per 1,000-character record) falls on the user.
8. `Redacta`, `Redacta.Hosting` and `Redacta.Client` must be strictly AOT- and trim-safe. The other five are best-effort.
9. Image manipulation uses SkiaSharp (MIT). ImageSharp is excluded because its Six Labors Split License is revenue-gated and replaced Apache-2.0 at 3.0.0, so the vendor can change its terms again (it costs Redacta's users nothing today, decision 98), and `System.Drawing` is excluded.
10. Python `regex` and .NET `Regex` differ in semantics. This is a known source of deviations.
11. Presidio's MIT LICENSE text and a "ported from Presidio" statement must be kept; the upstream NOTICE file is not copied (decision 88). Third-party notices list SkiaSharp (MIT), fo-dicom (MS-PL) and libphonenumber-csharp (Apache-2.0).
12. AES from `System.Security.Cryptography` throws `PlatformNotSupportedException` in Blazor WASM. Encrypt and decrypt from WASM must go through the server.
13. SDK baselines: `Azure.AI.TextAnalytics` 5.3.0 (stable; `Azure.AI.Language.Text` is still 1.0.0-beta.4), `Azure.AI.Vision.ImageAnalysis` 1.0.0, `Azure.AI.DocumentIntelligence` 1.0.0.
14. Upstream pin: commit `1d597a971e5a4c2945b73a0605f08f725d6e0378`, presidio-analyzer 2.2.366.

### Persona

| Persona | Description |
|---|---|
| Key Persona: .NET application developer | Builds ASP.NET Core APIs, worker services, Blazor WASM or MAUI apps. Needs to find and remove PII from text and images before storage, logging or sending to a third party, without running Python. The maintainers are the first instance of this persona. |
| Persona 2: OSS adopter | A .NET developer outside the maintainers' apps who evaluates Redacta from nuget.org, the README and the docs site. Needs quick install, clear entity lists and honest limits. |
| Persona 3: Medical-imaging developer | Needs DICOM redaction. Wants `fo-dicom` pulled in only when they opt in through `Redacta.Image.Dicom`. |
| Persona 4: Host operator / security reviewer | Deploys a backend that exposes `MapRedacta` endpoints. Needs secure defaults and clarity on where PII travels. |

Personas 2 to 4: Unvalidated assumptions. Their needs are inferred from the decisions and risks list, with no adopter or reviewer research behind them.

### Use Cases

**Scenario 1: Backend scrubbing before logging or storage.** An ASP.NET Core developer calls `services.AddRedacta().AddAzureLanguage(...)`, injects `IPiiAnalyzer` and `IAnonymizer`, detects PII in free text with local recognizers plus Azure NER, and masks or replaces it before the text is stored.

**Scenario 2: Client-side detection in Blazor WASM or MAUI.** A client app uses `Redacta.Client`. Regex entities (email, credit card, SSN) are detected locally with no network call. For names and locations, and for encrypt and decrypt, the client calls the developer's own backend `MapRedacta` endpoint, so no Azure key and no encryption key is shipped to the client.

**Scenario 3: Image and DICOM redaction.** A developer passes a PNG or JPEG screenshot or photo to `Redacta.Image`. OCR runs through Azure Document Intelligence Read, detected PII regions are covered with a solid fill, and the redacted image is returned in the same format. A developer who wants a synchronous call opts into Azure AI Vision Read until its retirement on 2028-09-25. A medical-imaging developer redacts burned-in text in DICOM pixel data through `Redacta.Image.Dicom`.

**Scenario 4: Reversible pseudonymization.** A worker service encrypts PII with AES-GCM before sending text to a downstream LLM, then decrypts the placeholders in the response with the same key.

---

## PRD

### Features In

Priority uses Critical (blocks 1.0.0), High (required for 1.0.0), Medium (nice-to-have within 1.0.0) and Low (defer).

**F1. `Redacta` core (Critical)**
- R1. MUST expose `IPiiAnalyzer`, `IRecognizer` and `RecognizerResult`, plus a registry/orchestrator that runs all registered recognizers and merges results. `IPiiAnalyzer` and `IRecognizer` also expose `AnalyzeAsync` for recognizers that call a network service (decision 109, ADR-0028).
- R2. MUST use Presidio's canonical entity names (PERSON, CREDIT_CARD, US_SSN, ...) for every recognizer.
- R3. MUST implement regex recognizers with `[GeneratedRegex]` and checksum validators where upstream uses them.
- R4. MUST include generic recognizers and all 18 upstream countries (78 country recognizer files). Countries: Australia, Canada, Finland, Germany, India, Italy, Korea, Nigeria, Philippines, Poland, Singapore, South Africa, Spain, Sweden, Thai, Turkey, UK, US.
- R5. MUST include a context enhancer that uses a lowercase word-window in place of spaCy lemmas. A context word is a run of letters or digits, lowercased, with no stop-word list. Defaults come from upstream: 5 words before, 0 after, boost +0.35, minimum score with context 0.4, substring match. Presidio's text normalizer and `PhraseContextAwareEnhancer` are not ported. A context word of two or more parts (split at whitespace, hyphens and slashes) MUST match as a phrase in the window's text, joined only by whitespace or one hyphen or slash, with optional whitespace around the hyphen or slash; it MUST start at a word boundary, end inside the window and not overlap the finding, and a typographic apostrophe MUST match a straight one; context words are matched as written (decisions 99, 102 and 103, ADR-0026).
- R6. MUST support English and Spanish. Spanish context words cover generic and Spain recognizers only: upstream's Spanish words are ported where they exist (Spain recognizers, credit card), and Redacta authors the rest (decision 82, ADR-0019). A request for any other language MUST throw. A request for an entity with no registered recognizer MUST throw.
- R7. MUST be AOT- and trim-safe.
- R32. MUST implement the phone recognizer with libphonenumber-csharp (Apache-2.0) after a Phase 1 AOT and WASM-size spike. If the spike fails, the fallback is a deviation-list entry. MUST implement email with regex only, with no Public Suffix List validation, recorded as a deviation.
- R33. MUST run every regex with a timeout. Built-in `[GeneratedRegex]` patterns MUST use a fixed 1-second timeout set at compile time. User-supplied patterns MUST use the timeout from options, 1 second by default. A timeout MUST skip that pattern and log a warning.
- R34. MUST register country recognizers for non-English and non-Spanish countries (de, it, ko, pl, sv, fi, th, tr and others) as language-agnostic, so they run for any requested supported language. They keep their native context words as well.
- R35. MUST configure recognizers in code and options (countries, entities), with no YAML or reflection loading. `options.Entities` is the default entity list for a request that names none; a request\'s own list overrides it, and every recognizer stays registered (decision 118). Country recognizers are on by default. Apps MAY opt into a subset through `options.Countries`. Upstream disables 70 recognizers in `default_recognizers.yaml` (68 of them country-specific); Redacta enables every country recognizer, and one deviation-list entry records the difference (decision 91).
- R36. MUST emit telemetry through `ILogger` and `ActivitySource`, and MUST NOT log input text or detected values. The core MAY depend on `Microsoft.Extensions.Logging.Abstractions`.

**F2. Anonymizer and deanonymizer in `Redacta` (Critical)**
- R8. MUST provide the operators replace, mask, hash, encrypt, redact and keep. Encrypt MUST use AES-GCM (authenticated) from `System.Security.Cryptography`. AES-CBC is not provided.
- R9. MUST provide a separate `IDeanonymizer` with decrypt. `IAnonymizer` returns `AnonymizerResult`.
- R50. MUST take encryption keys as raw 128-, 192- or 256-bit byte values, Base64-encoded in configuration, with no string-to-key conversion. The encrypted value MUST be `Base64Url(nonce[12] ‖ ciphertext ‖ tag[16])`.
- R10. SHOULD follow upstream defaults. Upstream's default operator is replace, with `<ENTITY_TYPE>` as the replacement value.
- R37. MUST support a custom operator by letting the user implement their own `Operator` class. The `surrogate_ahds` operator is not provided.
- R38. MUST provide the conflict strategies `MergeSimilarOrContained` (default) and `RemoveIntersections`. There is no `None` strategy.

**F3. `Redacta.Azure` (High)**
- R11. MUST provide `AzureLanguageRecognizer` over `Azure.AI.TextAnalytics`, with Azure PII categories mapped onto Presidio entity names. Address maps to LOCATION, Organization to ORGANIZATION and USUKPassportNumber to US_PASSPORT. Unmapped categories pass through uppercased, so no PII is lost.
- R12. MUST support Entra ID (`TokenCredential`) and API key authentication. Docs recommend Entra ID.
- R13. MUST auto-chunk long text:
  - Split at sentence or whitespace boundaries with about 200 characters of overlap.
  - Batch up to 5 documents per call, with a limit of 5,120 text elements per document.
  - Shift offsets back to the original text. Merge overlapping results of the same entity type into the union span, keeping the higher score.
  - Limits are constants, with no config option in v1.
- R39. MUST throw from the whole analyze call if any Azure chunk or document returns an error.

**F4. `Redacta.Hosting` (High)**
- R14. MUST provide `services.AddRedacta(...)` with options binding. It MUST be AOT- and trim-safe.
- R40. MUST NOT reference provider packages. Each provider package adds its own builder extension, for example `services.AddRedacta().AddAzureLanguage(...)`.

**F5. `Redacta.AspNetCore` (High)**
- R15. MUST provide `app.MapRedacta()`, which mounts these versioned routes inside the host's own backend: `POST /redacta/v1/analyze`, `POST /redacta/v1/anonymize`, `POST /redacta/v1/deanonymize` and `POST /redacta/v1/image/redact`. There is no DICOM endpoint.
- R16. MUST call `RequireAuthorization()` by default. The host MUST call `AllowAnonymous()` explicitly to opt out, because the endpoints accept raw PII.
- R41. MUST read the encryption key for `/anonymize` and `/deanonymize` from server configuration only. The key MUST NOT be part of the request contract.
- R42. MUST keep the wire contract additive-only within a version and serve the current and previous contract versions (from contract v2 onward; deferred while only v1 exists, decision 80). Images MUST be sent as multipart/form-data. Default limits are 1 MB for text and 10 MB for images, configurable. Endpoints MUST NOT accept user-supplied regex (ReDoS). Rate limiting is left to the host.
- R43. From its 1.0.0, MUST depend on `Redacta.Image`, so SkiaSharp is present in every host; 0.x releases MUST NOT reference it (ADR-0025, decision 96). Docs MUST cover the Linux native-assets package. There is no ninth package.

**F6. `Redacta.Client` (High)**
- R17. MUST provide a typed `HttpClient` that implements the same `IPiiAnalyzer`, `IAnonymizer` and `IDeanonymizer`, plus an image method.
- R18. MUST be hybrid: local regex recognizers run on the client, and for client calls the server runs only remote recognizers. The client merges local and remote results, applies the threshold, then dedupes and applies the allow list, in the same order as in-process analysis (DET-6, decision 111). The NER entity list is a static list shipped in the client per contract version.
- R19. MUST use System.Text.Json source generation and be AOT- and trim-safe.
- R44. MUST throw when the server cannot be reached. It MUST NOT return silent partial results.
- R45. MUST send encrypt through `/redacta/v1/anonymize` and decrypt through `/redacta/v1/deanonymize`, because AES is unsupported in Blazor WASM.

**F7. `Redacta.AI` (Medium)**
- R20. MUST provide `LlmRecognizer` over any `Microsoft.Extensions.AI` `IChatClient`. Samples use Foundry.
- R51. MUST ask the model for structured JSON `{entity_type, text, start, end, score}`. MUST verify `text[start..end]`; if it does not match, MUST use the first exact occurrence of `text`; otherwise MUST drop the finding. Minimum score is 0.5. Unknown labels pass through uppercased.

**F8. `Redacta.Image` (High)**
- R21. MUST define `IOcrEngine` and ship two implementations: Azure Document Intelligence Read (default; async polling; screenshots, photos, DICOM burned-in text, scanned forms and IDs) and Azure AI Vision Read (opt-in, for example `.UseVisionReadOcr(...)`; sync; retires 2028-09-25). MUST expose `IImageRedactor`.
- R22. MUST use SkiaSharp for image manipulation.
- R46. MUST accept PNG and JPEG, return the same format, and cover regions with a solid-color fill. PDF redaction and OCR pre-processing (OpenCV filters) are not provided.
- R52. MUST require a language for image redaction, as for text. A missing or unsupported language MUST throw.

**F9. `Redacta.Image.Dicom` (Medium)**
- R23. MUST redact DICOM through `fo-dicom`, shipped as a separate package so non-medical users do not pull `fo-dicom`. MUST expose `IDicomRedactor`.
- R47. MUST port upstream behavior: redact burned-in text in pixel data, with fill contrast or background, padding 25 and crop ratio 0.75 as defaults, and optional metadata-assisted detection. MUST accept streams and `DicomFile` objects only, with no file-path or directory helpers. A language MUST be given; there is no default (decision 116).

**F10. Distribution and docs (Critical)**
- R24. MUST version each package independently with SemVer using MinVer 8.0.0 and a per-package git tag prefix, not in lockstep. Each package ships 0.x previews as its phase lands, then 1.0.0 on its own.
- R25. MUST publish through GitHub Actions with nuget.org Trusted Publishing (GitHub OIDC, no long-lived API key).
- R26. MUST record the ported upstream commit SHA in the repo (initial pin `1d597a971e5a4c2945b73a0605f08f725d6e0378`) and review the upstream diff each release (decision 94, ADR-0024).
- R27. MUST ship a docfx site on GitHub Pages and a README. Samples cover ASP.NET Core, worker and Blazor WASM. MAUI is a docs snippet only.
- R28. MUST keep Presidio's MIT LICENSE text and a "ported from Presidio" statement with a link to the upstream repository and the pinned SHA, without copying the upstream NOTICE file (decision 88, ADR-0021), and list SkiaSharp (MIT), fo-dicom (MS-PL) and libphonenumber-csharp (Apache-2.0) in third-party notices.
- R29. MUST publish a deviation list for regex and anonymizer parity and a mapping table from Azure categories to Presidio entities.
- R30. MUST document `az` CLI steps for creating Language, Vision and Document Intelligence resources, the data-residency caveat, and Azure cost.
- R31. MUST point users to `Microsoft.Extensions.Compliance.Redaction` for log redaction.
- R48. MUST run BenchmarkDotNet in CI and report results, with no failing threshold in v1.
- R49. MUST measure and report WASM size, with no size gate in v1.

### Features Out

- **presidio-cli.** Not needed for a library-first port (decision 25).
- **presidio-structured (pandas).** Tied to Python data frames (decision 25).
- **Standalone Docker service.** The driver is an in-process library (decisions 1 and 25).
- **Bicep or azd templates.** The project maintains no infrastructure. Docs give `az` steps only (decisions 15 and 25).
- **Local ONNX or other local NER.** Azure AI Language only in v1. It can be added later behind `IRecognizer` (decisions 3 and 25).
- **Python interop or compatibility.** For example, no guarantee that encrypted output is decryptable by Python Presidio (decisions 13 and 25).
- **Other TFMs in v1.** No net8.0, netstandard2.0 or .NET Framework (decisions 4 and 65).
- **Languages other than English and Spanish.** Deferred.
- **Chunking configuration.** Limits are constants in v1 (decision 18).
- **Async Azure Language API.** Rejected on polling latency and complexity, not measured (decision 67).
- **Own log-redaction feature.** Users use `Microsoft.Extensions.Compliance.Redaction` (decision 26).
- **MAUI sample project.** Docs snippet only (decision 21).
- **Azure-hosted or project-hosted anything.** Including shared Azure keys for clients (decisions 15 and 16).
- **External NER evaluation dataset.** The project does not own the model (decision 19).
- **`surrogate_ahds` operator and `custom` as a built-in operator.** Users implement their own `Operator` class (decision 27).
- **AES-CBC.** AES-GCM only (decision 28).
- **Public Suffix List validation for email.** Regex only, recorded as a deviation (decision 30).
- **Text normalizer and `PhraseContextAwareEnhancer`.** Out of v1 (decision 33). Multi-word context words still match, as phrases in the word window (decision 99).
- **OCR pre-processing (OpenCV filters).** Out of v1 (decision 34).
- **PDF redaction.** Out of v1 (decision 35).
- **Image formats other than PNG and JPEG, and fills other than solid color.** Out of v1 (decision 36).
- **DICOM file-path and directory helpers.** Streams and `DicomFile` only (decision 37).
- **YAML or reflection loading of recognizers.** Configuration is code and options (decision 51).
- **User-supplied regex over HTTP and built-in rate limiting.** Rate limiting is left to the host (decisions 57 and 76).
- **`None` conflict strategy.** Not provided (decision 58).
- **Docs-site analytics and an issue-response SLA.** Out (decision 46).
- **DICOM HTTP endpoint.** DICOM redaction is in-process only (decision 75).
- **Upstream features not named in the decisions.** Example: the batch anonymizer engine, confirmed out on 2026-11-26.

### Requirements

Functional requirements are listed first, then non-functional. "Upstream tests" means test files in the upstream clone, read as data only.

| ID | Requirement | Acceptance criteria | Priority |
|---|---|---|---|
| US-01 | As a .NET developer, I want to analyze text and get typed PII results, so that I can decide what to redact. (`Redacta`; satisfies F1 R1, R2) | Given text containing a credit card number, when I call `IPiiAnalyzer`, then I get a `RecognizerResult` with entity type CREDIT_CARD, start, end and score.<br>Given any built-in recognizer, when it reports an entity, then the type string is the Presidio canonical name. | Critical |
| US-02 | As a developer, I want checksum-validated recognizers, so that random digit strings are not flagged. (`Redacta`; R3) | Given a 16-digit string that fails Luhn, when analyzed, then no CREDIT_CARD result is returned.<br>Given a valid Luhn number, then CREDIT_CARD is returned. | Critical |
| US-03 | As a developer, I want all 18 upstream countries plus generic recognizers, so that I do not write them myself. (`Redacta`; R4, R32, R34, R35) | Given the 78 country recognizer files, when 1.0.0 of `Redacta` ships, then each has a C# recognizer and a ported test class.<br>Given an upstream test case, when run against the C# recognizer, then the span matches exactly or the case has an entry in the deviation list (satisfies decision 12).<br>Given a German recognizer and a request in "en" or "es", then the recognizer runs.<br>Given `options.Countries` set to a subset, then only those country recognizers are registered.<br>Given the phone recognizer and a failed AOT/WASM spike, then the gap has a deviation-list entry. | Critical |
| US-04 | As a developer, I want recognizers to support English and Spanish text, so that I can process Spanish content. (`Redacta`; R6) | Given language "es", when I analyze, then Spanish context words are applied to generic and Spain recognizers.<br>Given language "en", then English context words are applied.<br>Given any other language, then the analyzer throws an explicit unsupported-language error.<br>Given a requested entity with no registered recognizer, then the analyzer throws. | High |
| US-05 | As a developer, I want a context enhancer, so that nearby words raise confidence. (`Redacta`; R5) | Given a pattern match with a context word inside the 5 words before it, when analyzed, then the score is raised by 0.35 and is at least 0.4.<br>Given a context word only after the match, then the score is unchanged.<br>Given mixed-case text, then matching is case-insensitive via lowercase comparison. | High |
| US-06 | As a developer, I want to add my own recognizer, so that I can detect domain-specific identifiers. (`Redacta`; R1) | Given a class implementing `IRecognizer` registered in the registry, when I analyze, then its results appear alongside built-in results. | High |
| US-07 | As a developer, I want to anonymize text with replace, mask, hash, encrypt, redact and keep, so that I choose the protection per entity type. (`Redacta`; R8, R37) | Given results and an operator map, when I anonymize, then each span is transformed by its operator and I get an `AnonymizerResult`.<br>Given no operator for an entity or no default, then replace with `<ENTITY_TYPE>` is used.<br>Given a user-written `Operator` subclass in the map, then it is applied to its entity type.<br>Given hash without a salt, then a random 32-byte salt is used per entity, so output differs per entity occurrence (upstream behavior).<br>Given hash with a caller salt shorter than 16 bytes, then an error is raised. | Critical |
| US-08 | As a developer, I want AES-GCM encrypt and decrypt, so that I can reverse anonymization. (`Redacta`; R8, R9, R41, R45, R50) | Given a key, when I encrypt then decrypt the same text through `IDeanonymizer`, then I get the original back.<br>Given a wrong key or altered ciphertext, when I decrypt, then an exception is thrown (no silent garbage).<br>Given a key that is not 128, 192 or 256 bits of raw bytes, then it is rejected; a string is never converted to a key.<br>Given an encrypted value, then it is `Base64Url(nonce[12] ‖ ciphertext ‖ tag[16])`.<br>Given a request to `/anonymize` or `/deanonymize` that carries a key, then the key is not read; the server-configured key is used.<br>Given a Blazor WASM app, then encrypt goes through `POST /redacta/v1/anonymize` and decrypt through `POST /redacta/v1/deanonymize`.<br>Given output from Python Presidio, then no compatibility is expected (out of scope). | High |
| US-09 | As a developer, I want overlapping results handled predictably, so that anonymized output is not corrupted. (`Redacta`; R38) | Given two overlapping results and the default strategy, when I anonymize, then similar or contained results are merged and each character is replaced at most once.<br>Given `RemoveIntersections`, then intersecting results are removed.<br>Given the ported upstream anonymizer and deanonymizer tests, then 100% match the expected output or are in the deviation list. Upstream expected score ranges are reported and do not fail the run. | High |
| US-10 | As a developer, I want NER for names and locations from Azure, so that non-pattern PII is found. (`Redacta.Azure`; R11) | Given text containing a person name and an Azure resource, when I analyze, then a PERSON result with correct offsets is returned.<br>Given the Azure category Address, then the result is LOCATION; Organization gives ORGANIZATION; USUKPassportNumber gives US_PASSPORT.<br>Given an Azure category with no Presidio equivalent, then the result carries the category name uppercased.<br>Given an Azure result, then its score is Azure's confidence score unchanged. | High |
| US-11 | As a developer, I want to authenticate with Entra ID or an API key, so that I can match my security posture. (`Redacta.Azure`; R12) | Given a `TokenCredential`, when I configure the recognizer, then calls authenticate with it.<br>Given an API key, then calls authenticate with the key.<br>Given neither, then configuration fails at startup with a clear message. | High |
| US-12 | As a developer, I want long text handled automatically, so that I do not hit Azure limits. (`Redacta.Azure`; R13, R39) | Given a text of 12,000 text elements, when analyzed, then it is split at sentence or whitespace boundaries into chunks of at most 5,120 elements with about 200 overlap.<br>Given more than 5 chunks, then calls are batched at most 5 documents each.<br>Given overlapping results of the same entity type, then they are merged into the union span with the higher score and offsets relative to the original text.<br>Given text with emoji or combining marks, then length is counted in `StringInfo.LengthInTextElements`.<br>Given an error on any chunk or document, then the whole analyze call throws. | High |
| US-13 | As a developer, I want a short registration, so that setup is quick. (`Redacta.Hosting`; R14, R40) | Given `services.AddRedacta(...)` with options bound from configuration, when the host builds, then `IPiiAnalyzer`, `IAnonymizer` and `IDeanonymizer` resolve from DI.<br>Given `services.AddRedacta().AddAzureLanguage(...)`, then the Azure recognizer is registered by the Azure package's own extension.<br>Given `Redacta.Hosting`, then it has no reference to any provider package.<br>Given a native-AOT publish of an app using it, then there are no trim or AOT warnings from the package. | High |
| US-14 | As a host operator, I want to mount Redacta endpoints in my own backend, so that clients can reach NER and OCR without Azure keys. (`Redacta.AspNetCore`; R15, R42, R43) | Given `app.MapRedacta()`, when the app starts, then `POST /redacta/v1/analyze`, `/redacta/v1/anonymize`, `/redacta/v1/deanonymize` and `/redacta/v1/image/redact` are registered (the image route from `Redacta.AspNetCore` 1.0.0, decision 96), and no DICOM endpoint exists.<br>Given an image request with no language or an unsupported language, then the request is rejected.<br>Given a valid request, then the response matches the in-process result for the same input.<br>Given text over 1 MB or an image over 10 MB with default options, then the request is rejected; the limits are configurable.<br>Given an image upload, then it is multipart/form-data.<br>Given a request that includes a regex, then the contract has no field for it.<br>Given the current and previous contract versions, then both are served. (Applies from contract v2 onward; deferred while only v1 exists, decision 80.) | High |
| US-15 | As a host operator, I want the endpoints secure by default, so that I do not run an open PII proxy on my Azure bill. (`Redacta.AspNetCore`; R16) | Given `MapRedacta()` with no further config, when an unauthenticated request arrives, then the response is 401.<br>Given the host explicitly calls `AllowAnonymous()` on the group, then unauthenticated requests succeed. | Critical |
| US-16 | As a Blazor WASM or MAUI developer, I want the same interfaces over HTTP, so that my code is identical on client and server. (`Redacta.Client`; R17, R45) | Given `Redacta.Client` registered, when I inject `IPiiAnalyzer`, `IAnonymizer` or `IDeanonymizer`, then it resolves to the typed `HttpClient` implementation.<br>Given the client packages, then no Azure key, encryption key or Azure SDK reference is needed in the client app. | High |
| US-17 | As a client app developer, I want regex entities detected locally and NER merged from my backend, so that results are complete and the client holds no secrets. (`Redacta.Client`; R18, R44) | Given a request whose entities are all regex-detected, when analyzed, then no server call is made.<br>Given a request that includes NER entities, then the server runs only remote recognizers and the client merges local and remote results, dedupes, then applies the threshold and allow list.<br>Given the server is unreachable, then the call throws and no partial result is returned.<br>Given the client, then the NER entity list is a static list per contract version. | High |
| US-18 | As a developer, I want an LLM-based recognizer, so that I can use my own model for detection. (`Redacta.AI`; R20, R51) | Given any `IChatClient` (Foundry, OpenAI, Ollama), when I register `LlmRecognizer`, then its findings are returned as `RecognizerResult`s with canonical entity names.<br>Given a model reply that cannot be parsed, then an exception is raised, not an empty result.<br>Given a reply, then it is structured JSON with `entity_type`, `text`, `start`, `end` and `score` per finding.<br>Given a finding whose `text[start..end]` does not match its `text`, then it is placed at the first exact occurrence of `text`, or dropped if there is none.<br>Given a finding with a score below 0.5, then it is dropped.<br>Given a label with no mapping, then it passes through uppercased. | Medium |
| US-19 | As a developer, I want to redact PII in images, so that screenshots, photos and scanned documents can be shared safely. (`Redacta.Image`; R21, R22, R46, R52) | Given an image redaction call with no language or an unsupported language, then it throws.<br> Given a PNG or JPEG with text containing an email, when I redact it, then the email's bounding region is covered with a solid fill and the output has the same format.<br>Given default configuration, then OCR uses Azure Document Intelligence Read.<br>Given `.UseVisionReadOcr(...)`, then OCR uses Azure AI Vision Read.<br>Given an `IOcrEngine` supplied by the user, then redaction uses it instead.<br>Given a PDF, then it is not supported in v1. | High |
| US-20 | As a developer, I want to redact DICOM files without pulling `fo-dicom` into non-medical apps, so that dependencies stay small. (`Redacta.Image.Dicom`; R23, R47) | Given a DICOM stream or `DicomFile` with burned-in text in pixel data, when redacted, then PII regions are covered using the upstream defaults (padding 25, crop ratio 0.75) and the output is a valid DICOM file.<br>Given metadata-assisted detection is enabled, then PII found in metadata is used to guide detection.<br>Given a file path or directory, then no helper exists; the caller passes a stream or `DicomFile`.<br>Given an app that references only `Redacta.Image`, then `fo-dicom` is not in its dependency graph. | Medium |
| US-21 | As an adopter, I want to install each package independently, so that I only take what I need. (R24) | Given a git tag with the `Redacta.Image` prefix, when released, then only that package's version is set.<br>Given each package, then its nuspec lists only its own dependencies.<br>Given a package whose phase has landed, then it first ships as 0.x and moves to 1.0.0 on its own. | High |
| US-22 | As a maintainer, I want keyless publishing, so that no NuGet API key can leak. (R25) | Given a tagged release, when the GitHub Actions workflow runs, then packages are pushed to nuget.org through Trusted Publishing OIDC.<br>Given the repo, then no long-lived nuget.org API key is stored as a secret. | High |
| US-23 | As a maintainer, I want to track upstream, so that drift is visible. (R26) | Given the repo, then it contains the ported upstream commit SHA.<br>Given a release, then the upstream diff since that SHA has been reviewed and the SHA updated. | High |
| US-24 | As an adopter, I want docs and samples, so that I can start fast. (R27, R29, R30, R31, R43) | Given the docs site on GitHub Pages, then it contains API docs, the supported-entity list, the Azure mapping table, the deviation list, `az` setup steps for Language, Vision and Document Intelligence, the Linux SkiaSharp native-assets note, the data-residency and cost caveats, and the pointer to `Microsoft.Extensions.Compliance.Redaction`.<br>Given the repo, then ASP.NET Core, worker and Blazor WASM samples build and run.<br>Given the docs, then a MAUI snippet is present. | High |
| US-25 | As an OSS adopter, I want attribution kept, so that licensing is compliant. (R28) | Given the repo and each package, then Presidio's MIT LICENSE text and a "ported from Presidio" statement with the upstream link and pinned SHA are included, the upstream NOTICE file is not, and SkiaSharp (MIT), fo-dicom (MS-PL) and libphonenumber-csharp (Apache-2.0) are listed in third-party notices.<br>Given any package id or title, then it does not contain "Presidio".<br>Given the README, then it says "port of Presidio (originally created by Microsoft); not affiliated with Microsoft". | Critical |
| NFR-01 | Parity: ported upstream regex-recognizer and anonymizer tests. | Given the full set of ported upstream regex test cases and anonymizer and deanonymizer test cases, then 100% match the expected result or are listed in the deviation list.<br>Upstream expected score ranges are reported and do not fail the run. | Critical |
| NFR-02 | AOT and trim safety for `Redacta`, `Redacta.Hosting`, `Redacta.Client`. | Given a publish of a sample app with PublishAot and trimming, then zero trim and AOT analyzer warnings originate from these three packages. | Critical |
| NFR-03 | Security: no secrets on clients, secure-by-default endpoints. | Given the Blazor WASM sample, then no Azure key and no encryption key appears in its config or output.<br>Given US-15, then the unauthenticated default is 401. | Critical |
| NFR-04 | Azure integration accuracy check. | Given a labeled sample of 50 English and 50 Spanish sentences written by the maintainers, when the manual `workflow_dispatch` workflow runs against the maintainers' own test resource before each release, then precision and recall against that sample are reported. There is no pass threshold. The workflow never runs on pull requests. | Medium |
| NFR-05 | Performance of local analysis. | Given CI, then BenchmarkDotNet results for local analysis are reported on each run. There is no failing threshold in v1. | Medium |
| NFR-06 | Supportability: single-maintainer bus factor. | Given the repo, then CONTRIBUTING, build instructions and the upstream-sync procedure are documented. There is no issue-response SLA. | Low |
| NFR-07 | WASM size. | Given a Blazor WASM sample with all country recognizers on, then the published size is measured and reported. There is no size gate in v1. | Medium |
| NFR-08 | No PII in telemetry. | Given any log message or `Activity` emitted by the packages, then it contains no input text and no detected value. | Critical |

### Design

N/A — no UI surface (library; docs site and samples only)

### Technical Considerations

![Package dependency graph](assets/diagrams/package-graph.svg)

This section is the engineering technical approach. The domain model is in the DDD, and individual decisions are recorded as ADRs starting at ADR-0001 (native port). The target repository is greenfield, so there is no existing Redacta code to build on. Every upstream path below is relative to the root of the Presidio clone, ported at commit `1d597a971e5a4c2945b73a0605f08f725d6e0378` (2026-11-24), `presidio-analyzer` version `2.2.366` (`presidio-analyzer/pyproject.toml`). Numbered rules (`TC-n`) are binding so that Tasks can cite them. Numbers are never reused; rules added in revision are appended (TC-50 onward) inside the section they belong to.

| ADR | Decision | Decision Log | TC rules |
|---|---|---|---|
| ADR-0001 | Native C# port instead of wrapping Presidio REST | 1, 13 | intro |
| ADR-0002 | NER through Azure AI Language PII | 3, 19, 64 | TC-26, TC-40, TC-60 |
| ADR-0003 | Eight packages with two AOT/trim tiers | 14, 17, 38, 78, 97, 101 | TC-1 to TC-3, TC-5 |
| ADR-0004 | Target `net10.0` only | 4, 65 | TC-57 |
| ADR-0005 | Context enhancement via a lowercase word window | 5, 49, 101 | Feasibility table |
| ADR-0006 | `[GeneratedRegex]`, golden tests and deviation list | 12, 20, 50, 62, 70, 97 | TC-21 to TC-23, TC-36 to TC-39 |
| ADR-0007 | Presidio names canonical, Azure categories mapped | 11, 52 | TC-24 to TC-26 |
| ADR-0008 | `MapRedacta` endpoints in the host backend | 16, 29, 38, 57, 68, 75, 80, 101 | TC-17 to TC-19, TC-32 to TC-35, TC-52 to TC-54, TC-58 |
| ADR-0009 | Hybrid `Redacta.Client` | 55, 56, 68, 111 | TC-54, TC-59 |
| ADR-0010 | `MapRedacta` requires authorization by default | 76 | TC-17 |
| ADR-0011 | `Redacta.Azure` auto-chunks long text | 18, 53, 54, 67, 105 | TC-27 to TC-31 |
| ADR-0012 | Superseded by ADR-0018 (OCR via `IOcrEngine`, Vision Read default) | 35, 74 | None |
| ADR-0013 | Image manipulation with SkiaSharp | 77, 98 | Package table |
| ADR-0014 | Independent SemVer per package | 14, 42, 63, 69, 101, 107, 108 | TC-44, TC-45 |
| ADR-0015 | Publish via nuget.org Trusted Publishing | 23, 24 | TC-42 |
| ADR-0016 | MIT license with Presidio attribution | 6, 44, 88, 97, 106 | TC-46, TC-47, TC-56 |
| ADR-0017 | AES-GCM for the encrypt and decrypt operators | 13, 28, 29, 61, 68, 71 | TC-13 to TC-15, TC-55, TC-59 |
| ADR-0018 | OCR via `IOcrEngine`, Document Intelligence Read default, Vision Read opt-in (supersedes ADR-0012) | 35, 74, 81 | Feasibility table, TC-61 |
| ADR-0019 | Spanish context words: port upstream's, author the rest (refines ADR-0005) | 5, 32, 82 | TC-41 |
| ADR-0026 | Multi-word context words match as phrases in the word window (refines ADR-0005) | 99, 102, 103, 104, 113 | R5, Feasibility table |
| ADR-0027 | Every Spanish context word has a Redacta test (refines ADR-0019) | 100, 112 | TC-41 |
| ADR-0028 | Async analysis for recognizers that call a network service | 109 | R1 |
| ADR-0029 | Dependency version floors and per-package tag format (refines ADR-0014) | 107, 108 | TC-44 |
| ADR-0020 | Image DTOs ship additively in `Redacta` 1.1.0 (refines ADR-0008 and ADR-0014) | 79 | TC-34 |
| ADR-0021 | Presidio attribution without the upstream NOTICE file (refines ADR-0016) | 88 | TC-46, TC-47 |
| ADR-0022 | `CultureInvariant` required on every built-in pattern (refines ADR-0006) | 89 | TC-21 |
| ADR-0023 | Native AOT and trimmed WASM smoke apps gate CI (refines ADR-0003) | 93 | TC-6 |
| ADR-0024 | Every release reviews the upstream Presidio diff (refines ADR-0006) | 20, 94 | TC-49 |
| ADR-0025 | `Redacta.AspNetCore` 0.x references `Redacta.Hosting` only; `Redacta.Image` added at 1.0.0 (refines ADR-0003) | 96 | TC-3 |

#### 1. Package architecture and dependency graph (ADR-0003)

| Package | Depends on (Redacta) | Third-party / framework deps | AOT/trim (ADR-0003) |
|---|---|---|---|
| `Redacta` | none | BCL (incl. `System.Diagnostics.ActivitySource`), `Microsoft.Extensions.Logging.Abstractions`, `libphonenumber-csharp` 9.0.44 (pending the TC-4 spike) | Strict |
| `Redacta.Hosting` | `Redacta` | `Microsoft.Extensions.DependencyInjection/Options/Configuration` abstractions | Strict |
| `Redacta.Client` | `Redacta` | `System.Net.Http.Json`, System.Text.Json source-gen | Strict |
| `Redacta.Azure` | `Redacta.Hosting` | `Azure.AI.TextAnalytics` 5.3.0 (ADR-0002), `Azure.Core` (TokenCredential, AzureKeyCredential) | Best-effort |
| `Redacta.AI` | `Redacta.Hosting` | `Microsoft.Extensions.AI.Abstractions` (IChatClient) | Best-effort |
| `Redacta.Image` | `Redacta.Hosting` | SkiaSharp (ADR-0013), `Azure.AI.Vision.ImageAnalysis` 1.0.0, `Azure.AI.DocumentIntelligence` 1.0.0 (ADR-0018) | Best-effort |
| `Redacta.Image.Dicom` | `Redacta.Image` | fo-dicom | Best-effort |
| `Redacta.AspNetCore` | `Redacta.Hosting`; `Redacta.Image` from 1.0.0 (ADR-0025) | `Microsoft.AspNetCore.App` framework reference | Best-effort |

- **TC-1** MUST: dependencies point only toward `Redacta`, directly or through `Redacta.Hosting` (decision 78). `Redacta` holds no DI abstractions, so provider builder extensions live on the `Redacta.Hosting` builder. `Redacta` MUST NOT reference any other Redacta package, ASP.NET Core, Azure SDKs or SkiaSharp. Its only allowed non-BCL dependencies are `Microsoft.Extensions.Logging.Abstractions` (for TC-50) and the phone-number library chosen in TC-4.
- **TC-2** MUST: `Redacta.Client` MUST NOT reference `Redacta.Image`, `Redacta.Azure` or `Redacta.AI`. Its image method sends bytes over HTTP, so SkiaSharp and Azure SDKs never ship to WASM/MAUI clients (ADR-0009).
- **TC-3** MUST: `Redacta.Azure`, `Redacta.AI` and `Redacta.Image` reference `Redacta.Hosting`, and `Redacta.Image.Dicom` references `Redacta.Image` (decision 78, ADR-0003). `Redacta.Hosting` MUST NEVER reference `Redacta.Azure`, `Redacta.AI`, `Redacta.Image` or `Redacta.Image.Dicom`. Each provider package contributes its own extension on the `AddRedacta()` builder, e.g. `services.AddRedacta().AddAzureLanguage(...)` or `.UseDocumentIntelligenceOcr(...)`, so Hosting stays strict AOT.
- Consequence of ADR-0008 (MapRedacta mounts the image endpoint): from its 1.0.0, `Redacta.AspNetCore` depends on `Redacta.Image` (0.x releases do not, decision 96), so every host that maps endpoints pulls in SkiaSharp native assets. This is accepted; there is no separate image-endpoint package. The docs MUST tell Linux container hosts to add the `SkiaSharp.NativeAssets.Linux*` package.
- **TC-4** MUST: two upstream generic recognizers depend on third-party libraries:
  - `PhoneRecognizer` uses `phonenumbers.PhoneNumberMatcher` (`presidio-analyzer/presidio_analyzer/predefined_recognizers/generic/phone_recognizer.py`, lines 3, 68). `ZaPhoneNumberRecognizer` uses it too (`.../country_specific/south_africa/za_phone_number_recognizer.py`). Redacta ports both on `libphonenumber-csharp` 9.0.44 (Apache-2.0), but only after a Phase 1 spike shows that it passes TC-6 and reports its WASM size impact. If the spike fails, both recognizers are entered in the deviation list (TC-38) and the dependency is not taken.
  - `EmailRecognizer.validate_result` uses `tldextract` with the Public Suffix List (`.../generic/email_recognizer.py:52`). Redacta ports the regex only, with no Public Suffix List validation. This is a deviation-list entry.
- **TC-57** MUST (ADR-0004): every package targets `net10.0` only in v1. `net12.0` is added when it ships (the next even-numbered release, LTS under Microsoft's release policy), and `net10.0` is dropped at its end of support.

#### 2. Feasibility

| Area | Assessment | Grounding |
|---|---|---|
| Pattern + checksum recognizers (about 88 recognizer files: 78 country-specific plus 10 generic; the generic folder also holds `iban_patterns.py`) | Feasible. Mostly declarative `Pattern(name, regex, score)` plus small `validate_result`/`invalidate_result` methods. Volume is the main risk for 1 developer over 16–18 weeks. | `pattern_recognizer.py` lines 193–281 |
| Orchestrator pipeline | Feasible. Sequence: registry filter, run recognizers, context enhancement, low-score filter, `remove_duplicates`, allow-list. | `analyzer_engine.py` lines 268–360 (allow-list at 341–351) |
| Context enhancer without spaCy (ADR-0005) | Feasible but lossy. Upstream compares spaCy lemmas in a window of `context_prefix_count=5`, `context_suffix_count=0`, boost `0.35`, floor `0.4`, with default "substring" matching. Redacta keeps these defaults and uses a word window instead (a word is a run of letters/digits, lowercased, no stop-word list). Substring matching hides most lemma loss (e.g. "cards" contains "card"). `PhraseContextAwareEnhancer` is not ported; context words of several words (218 of 591 country and 5 of 42 generic `CONTEXT` entries contain whitespace, a hyphen or a slash, counting the list that `za_phone_number_recognizer.py:55` appends; corrected 2026-12-02) match as phrases in the word window instead (decision 99, ADR-0026). | `context_aware_enhancers/lemma_context_aware_enhancer.py` lines 37–40, 164–165, 207–217 |
| Text normalization | Out of v1. Upstream normalizes text, then maps offsets back and re-runs pattern recognizers on raw text; Redacta does not port this. Affected golden cases go to the deviation list (TC-38). | `analyzer_engine.py` lines 282–319 |
| Anonymizer operators and conflict resolution | Feasible. Operators: replace, mask, hash, encrypt, decrypt, redact, keep; Upstream `custom` takes a lambda (`operators/custom.py`); Redacta replaces it with a user-implemented `Operator` class. `surrogate_ahds` is out. Port the sort, same-type merge, contained removal, optional `REMOVE_INTERSECTIONS`, and the merge of same-type results separated only by ASCII spaces, optionally followed by one trailing newline (`anonymizer_engine.py:285`, decision 90). | `presidio-anonymizer/presidio_anonymizer/anonymizer_engine.py` lines 91–290; `entities/conflict_resolution_strategy.py` |
| Image redaction (ADR-0018, ADR-0013) | Feasible. OCR pre-processing (upstream OpenCV `cv2.bilateralFilter`, `adaptiveThreshold`, `THRESH_OTSU`, `resize`) is out of v1. Both OCR engines sit behind `IOcrEngine`: Azure Document Intelligence Read (default; asynchronous polling; photos, screenshots, DICOM burned-in text, scanned forms and IDs) and Azure AI Vision Read (opt-in via `.UseVisionReadOcr(...)`; synchronous; retires 2028-09-25). PNG and JPEG in, same format out, solid-color fill. PDF redaction is out of v1. The second engine adds about 3–4 days. | `presidio-image-redactor/presidio_image_redactor/image_processing_engine.py` lines 132–369 |
| DICOM | Feasible. Port upstream behavior: redact burned-in text on pixel data, fill with contrast or background color, defaults padding 25 and crop ratio 0.75, optional metadata-assisted detection. Input is streams or `DicomFile` objects only, with no file-path or directory helpers. Upstream decompresses pixel data, redacts it, then re-compresses as RLE Lossless via the `gdcm` plugin. fo-dicom codec support on each platform must be verified. | `dicom_image_redactor_engine.py` lines 775–894 |
| Spanish | Partial upstream coverage: `CreditCardRecognizer` has `es` context in `conf/default_recognizers.yaml` lines 34–35, and the three Spain recognizers (NIF, NIE, passport; YAML lines 261–278, where upstream sets `EsPassportRecognizer` to `enabled: false` at line 277; Redacta enables it by default, decision 87, with a deviation-list entry) are `es` and carry Spanish context words in code (e.g. `country_specific/spain/es_nif_recognizer.py:29`). Redacta ports those words and authors Spanish context words for the remaining generic recognizers (decisions 5 and 82, ADR-0019). | as cited |
| Non-en/es country recognizers | Upstream defaults these to their own language: `de`, `it`, `ko`, `pl`, `sv`, `fi`, `th`, `tr` (e.g. `germany/de_tax_id_recognizer.py:63`) with native-language context words. Decision 5 limits text languages to en/es. See TC-51. | as cited |

- **TC-51** MUST: non-en/es country recognizers are registered language-agnostic, so they run for any requested language. They keep their upstream native-language context words.
- **TC-61** MUST (ADR-0018): image redaction requires a language, as text analysis does; upstream's default of `en` (`image_analyzer_engine.py` lines 73–75) is not kept. OCR confidence is on a 0–1 scale for both `IOcrEngine` implementations, with no default confidence filter. Each OCR word polygon is converted to an axis-aligned rectangle from the min and max of its points.

#### 3. Non-functional requirements

**AOT / trimming (ADR-0003)**
- **TC-5** MUST: `Redacta`, `Redacta.Hosting` and `Redacta.Client` set `IsAotCompatible=true` and build with zero IL2xxx/IL3xxx warnings.
- **TC-6** MUST: CI publishes a NativeAOT console app that references `Redacta` + `Redacta.Hosting`, and a trimmed Blazor WASM app that references `Redacta.Client`. Any trim/AOT warning fails the build (decision 93, ADR-0023).
- **TC-7** MUST: recognizers are configured in code and options (countries, entities). Upstream builds recognizers by class name from YAML (`recognizer_registry/recognizer_registry.py` line 362 loads the YAML; `recognizer_registry/recognizers_loader_utils.py` lines 251–269 resolve the class by name). Reflection-based loading is not portable to strict AOT, so YAML/class-name loading is not supported. Options binding in Hosting MUST use the `Microsoft.Extensions.Configuration.Binder` source generator.
- **TC-8** MUST: country recognizers are on by default. Apps can opt into a subset via `options.Countries`. CI measures and reports the WASM download size of the TC-6 Blazor app; there is no size budget in v1.

**Performance**
- **TC-9** MUST: the core analyzer and anonymizer have BenchmarkDotNet benchmarks in the repo, and CI reports the results. There is no failing threshold in v1.
- **TC-10** MUST: built-in patterns use `[GeneratedRegex]`. User-supplied patterns (custom recognizers, regex allow-list) are built at runtime with `new Regex(...)`; this still works under AOT (interpreted) because `RegexOptions.Compiled` is ignored there.

**Thread safety**
- **TC-11** MUST: `IPiiAnalyzer`, `IAnonymizer`, every built-in `IRecognizer` and the built registry are immutable after construction and safe for concurrent use as DI singletons. Upstream mutates shared state per call, and Redacta MUST NOT copy any of it:
  - lazy regex compile cached on the `Pattern` object (`pattern_recognizer.py` lines 211–213)
  - lazy `recognizer.load()` and `is_loaded` (`analyzer_engine.py` lines 300–302)
  - in-place score mutation during context enhancement (`lemma_context_aware_enhancer.py` line 164)
  - runtime `add_recognizer`/`remove_recognizer` (`recognizer_registry.py` lines 292, 303)
- **TC-12** MUST: `RecognizerResult` is an immutable value. Score changes produce new instances. Per-request recognizers (upstream `ad_hoc_recognizers`, `analyzer_engine.py:211`) are passed per call and never added to the shared registry.

**Key handling and AES encryption (ADR-0017)**
- **TC-13** MUST: encryption keys and hash salts never appear in logs, exception messages, analysis explanations or HTTP responses.
- **TC-14** MUST: key length is validated as 128, 192 or 256 bits before use (as `presidio-anonymizer/presidio_anonymizer/operators/encrypt.py` lines 38–50 does).
- **TC-15** MUST: the encrypt and decrypt operators use AES-GCM (authenticated encryption), per ADR-0017. There is no CBC mode and no CBC fallback. Upstream uses AES-CBC with PKCS7 padding, a random 16-byte IV, URL-safe base64 and no authentication tag (`operators/aes_cipher.py` lines 21–30); ADR-0017 drops Python ciphertext compatibility. Upstream also accepts a string key as raw UTF-8 bytes, with no KDF (`encrypt.py` lines 24–25).
  - Redacta does not keep that behavior. Keys are raw 128-, 192- or 256-bit byte values, stored Base64-encoded in configuration, with no string-to-key conversion and no KDF. The encrypted value is `Base64Url(nonce[12] ‖ ciphertext ‖ tag[16])` (ADR-0017 rule 7).
  - `System.Security.Cryptography` AES throws `PlatformNotSupportedException` on Blazor WebAssembly. Encrypt and decrypt cannot run locally in WASM; see TC-55.
  - `AesGcm.IsSupported` on MAUI iOS and Android, for apps that use Redacta core locally, is checked by a Phase 1 verification task.
- **TC-16** MUST: the hash operator keeps upstream semantics. By default it uses a random 32-byte salt per entity, so output is non-deterministic. A user salt MUST be at least 16 bytes (`operators/hash.py` lines 34–54). Docs state that hashing is only reproducible with a caller-supplied salt.
- **TC-55** MUST: for the HTTP endpoints, the encryption key comes only from server configuration. No request DTO has a key field, and clients never send a key. `Redacta.Client` performs encrypt only through `POST /redacta/v1/anonymize` and decrypt only through `POST /redacta/v1/deanonymize`.

**Endpoint security (ADR-0008, ADR-0009, ADR-0010)**
- **TC-17** MUST: `MapRedacta()` calls `RequireAuthorization()` on the endpoint group. Anonymous access exists only when the host explicitly calls `AllowAnonymous()`. A test asserts that an unauthenticated request returns 401 with the default mapping.
- **TC-18** MUST: endpoints enforce request body size limits, by default 1 MB for text and 10 MB for images, both configurable. Endpoints pass a cancellation token through to Azure calls, including Document Intelligence polling. The HTTP endpoints MUST NOT accept user-supplied regex (allow-list `regex` mode, `analyzer_engine.py` lines 568–580, or ad-hoc pattern recognizers), because that is a ReDoS vector. In-process callers may still supply regex, and it runs with the TC-22 match timeout. Rate limiting is left to the host.
- **TC-19** MUST: Azure keys exist only in server configuration. `Redacta.Client` has no API that accepts an Azure credential.

**Telemetry**
- **TC-50** MUST: Redacta emits diagnostics through `ILogger` and an `ActivitySource`. Logs, traces and activity tags MUST NOT contain the input text or any detected value.

**Data residency**
- **TC-20** MUST: docs state that text sent to `Redacta.Azure`/`Redacta.AI`, and images sent to Azure AI Vision or Document Intelligence, leave the process for a resource the user owns. Region choice, residency, retention and per-1,000-character cost are the user's responsibility. Redacta sends nothing anywhere unless a remote recognizer or OCR engine is registered.

#### 4. Python `regex` vs .NET `Regex` porting risks (ADR-0006)

Upstream imports the third-party `regex` module, not `re` (`pattern_recognizer.py:6`, `analyzer_engine.py:8`). Its default global flags are `DOTALL | MULTILINE | IGNORECASE` (`pattern_recognizer.py:59`; `conf/default_recognizers.yaml:3` stores this as `26`).

| Construct | Upstream example | .NET risk / handling |
|---|---|---|
| Global flags 26 | `pattern_recognizer.py:59` | Map to `Singleline \| Multiline \| IgnoreCase \| CultureInvariant`. **TC-21** MUST include `CultureInvariant` (decision 89, ADR-0022; a test runs under `tr-TR`); without it the Turkish-I casing rule breaks matching under `tr-TR`, and Redacta ports Turkish recognizers (`country_specific/turkey/`). |
| Per-call flag override | `analyze(regex_flags=...)` recompiles (`pattern_recognizer.py` lines 205–213) | `[GeneratedRegex]` fixes options at compile time. Per-call flag override is a deviation-list entry. |
| Inline flag mid-pattern | `\b(?i)((...` in `country_specific/italy/it_driver_license_recognizer.py:22` | `regex` V0 treats a non-leading `(?i)` as global. .NET scopes it from that point on. Equivalent here because `\b` is case-agnostic, but each such pattern MUST be checked, not assumed. |
| Variable-length lookbehind | `(?<=\b(?:prior\s+authorization\|prior\s+auth\|...)` in `country_specific/us/us_healthcare_admin_recognizers.py` lines 24, 79, 131, 137, 190, 251 | Supported by .NET backtracking. Rules out `RegexOptions.NonBacktracking` for these patterns. |
| Deny-list template | `(?:^\|(?<=\W))(...)(?:(?=\W)\|$)` with `re.escape` (`pattern_recognizer.py` lines 132–133) | `Regex.Escape` escapes a different character set than `regex.escape`. Equivalent inside an alternation, but golden-tested. |
| `\w`, `\d`, `\b` Unicode classes | email pattern `[!#$%&'*+\-/=?^_\`{\|}~\w]` (`generic/email_recognizer.py:26`) | The Unicode categories for `\w` differ slightly between engines (e.g. `Mn`, `Pc`). This matters for Spanish accents and non-Latin scripts. Covered by golden tests. |
| Timeout | `finditer(..., timeout=REGEX_TIMEOUT_SECONDS)`, default 60 s (`pattern_recognizer.py` lines 21, 216–217; also `generic/iban_recognizer.py:23`) | **TC-22** MUST: built-in `[GeneratedRegex]` patterns use a fixed 1 s `matchTimeout` set at compile time. The options timeout (default 1 s) applies only to user-supplied patterns. On timeout, skip that pattern and log a warning (upstream lines 272–278), never fail the whole call. |
| Validator regex in code | `re.match`/`re.fullmatch`/`re.sub` in `de_health_insurance`, `de_social_security`, `de_vat_id`, `in_gstin`, `za_driver_license`, `uk_driving_licence`, `iban_recognizer`, `mac_recognizer` (11 call sites in 8 files: 4 `re.match`, 2 `re.fullmatch`, 1 `re.sub`, 2 `re.search` in `za_driver_license` and `in_gstin`, 1 compiled-pattern `.sub` in `de_vat_id`, 1 `re.finditer` in `iban_recognizer`) | `re.match` anchors at the start only, while `fullmatch` anchors both ends. Port with explicit `^...$` or `\A...\z`. Python `$` also matches before a trailing `\n`; use `\z` where upstream used `fullmatch`. |
| Offsets | Python `str` indices are code points | .NET indices are UTF-16 code units. They diverge on any non-BMP character (emoji, some CJK). **TC-23** MUST: offsets in the Redacta API are UTF-16 indices, and the golden-test extractor flags any upstream case containing non-BMP characters for manual conversion. |

Search of `predefined_recognizers/` found no possessive quantifiers, atomic groups, POSIX classes, `\p{}` or named groups `(?P<...>)`. Search is not proof; the golden suite is the check.

#### 5. Azure entity mapping (ADR-0002, ADR-0007)

`Redacta.Azure` uses `Azure.AI.TextAnalytics` 5.3.0, the current stable SDK; `Azure.AI.Language.Text` is still `1.0.0-beta.4`. Upstream does **not** map. It upper-cases the Azure category and emits it as the entity type (`presidio-analyzer/presidio_analyzer/predefined_recognizers/third_party/azure_ai_language.py` lines 139, 150–155). As a result `PhoneNumber` becomes `PHONENUMBER`, not `PHONE_NUMBER`, and `Email` becomes `EMAIL`, not `EMAIL_ADDRESS`. Redacta needs its own table.

- **TC-24** MUST: `Redacta.Azure` holds one static mapping from the SDK's `PiiEntityCategory` to Presidio canonical names. Category names below were verified against the `Azure.AI.TextAnalytics` 5.3.0 enum on 2026-12-01 (decision 83):

  | Azure category | Presidio name |
  |---|---|
  | `Person` | `PERSON` |
  | `PhoneNumber` | `PHONE_NUMBER` |
  | `Email` | `EMAIL_ADDRESS` |
  | `IPAddress` | `IP_ADDRESS` |
  | `URL` | `URL` |
  | `CreditCardNumber` | `CREDIT_CARD` |
  | `InternationalBankingAccountNumber` | `IBAN_CODE` |
  | `USSocialSecurityNumber` | `US_SSN` |
  | `USBankAccountNumber` | `US_BANK_NUMBER` |
  | `USDriversLicenseNumber` | `US_DRIVER_LICENSE` |
  | `ABARoutingNumber` | `ABA_ROUTING_NUMBER` |
  | `UKNationalHealthNumber` | `UK_NHS` |
  | `USIndividualTaxpayerIdentification` | `US_ITIN` |
  | `Address` | `LOCATION` |
  | `Organization` | `ORGANIZATION` |
  | `USUKPassportNumber` | `US_PASSPORT` |

  Presidio names are confirmed in the upstream recognizers (e.g. `us/aba_routing_recognizer.py`, `uk/uk_nhs_recognizer.py`). This table is canonical; the DDD references it rather than repeating it.
- **TC-25** MUST: the mapping is unit-tested for totality. Every enum value is either mapped or explicitly listed as pass-through. Unmapped categories (e.g. `Age`, `Date`) pass through upper-cased, so no detected PII is dropped. Upstream passes through only categories in the SDK enum (or a caller's list) and drops the rest (`azure_ai_language.py:139-145`); Redacta passes every category through, including ones newer than the 5.3.0 enum (e.g. `DateOfBirth`). The table is keyed by the category's wire string (`USUKPassportNumber`), not the C# property name (`UsukPassportNumber`).
- **TC-26** MUST: Azure `confidenceScore` is used as the result score unchanged, as upstream does (line 155), and the explanation records the original Azure category.
- `Azure.AI.TextAnalytics` defaults `StringIndexType` to `Utf16CodeUnit` (SDK `Constants.cs` line 10), so returned offsets are .NET string indices and match TC-23 with no conversion.
- **TC-60** MUST (`Redacta.AI`, ADR-0002): `LlmRecognizer` asks the model for structured JSON, one object per finding: `{entity_type, text, start, end, score}`.
  - Offsets are untrusted. A finding is kept at `[start, end)` only if `text[start..end]` equals its `text`. Otherwise it is placed at the first exact occurrence of `text` in the input. Otherwise it is dropped.
  - Findings with a score below 0.5 are dropped (upstream minimum, `lm_recognizer.py` line 38).
  - Labels with no mapping pass through uppercased, as for Azure (TC-25).
  - A reply that cannot be parsed raises an exception, never an empty result.

#### 6. Azure chunking (ADR-0011)

- **TC-27** MUST: documents are at most 5,120 characters, measured with `StringInfo.LengthInTextElements`, and requests carry at most 5 documents (the PII limit). Both are internal constants, not configuration.
- **TC-28** MUST: split points prefer sentence ends, then whitespace. A hard split is allowed only when a span of 5,120 text elements contains neither. Splits MUST fall on text-element boundaries, so a split never lands inside a surrogate pair or grapheme cluster. Text elements are counted for the Azure limit, but slicing and offsets use UTF-16 indices.
- **TC-29** MUST: chunks overlap by about 200 characters. Result offsets are shifted back by the chunk's UTF-16 start.
- **TC-30** MUST: overlapping results with the same entity type from adjacent chunks are merged into their union span, keeping the higher score. Exact duplicates are a special case of this rule. This covers an entity that straddles a chunk boundary and is truncated in one chunk.
- **TC-31** MUST: any per-chunk or per-document error from Azure makes the whole analyze call throw, never silently missing results. Upstream silently drops errored documents (`azure_ai_language.py:135`); silently missing PII is a data-exposure bug.

#### 7. Wire contract between `Redacta.AspNetCore` and `Redacta.Client` (ADR-0008, ADR-0009)

The server and client are deployed separately and versioned independently (ADR-0014), so the wire format needs its own version, separate from either package's SemVer.

- **TC-32** MUST: routes carry a contract version, `/redacta/v1/...`. The contract version is separate from either package's SemVer.
- **TC-33** MUST: within one contract version, changes are additive only. Both sides ignore unknown JSON members. Entity types are strings, never enums, so new recognizers on the server don't break older clients.
- **TC-34** MUST: request/response DTOs and their `JsonSerializerContext` live in `Redacta` core, so both sides share one source-generated serializer. The image DTOs (`/redacta/v1/image/redact` request and response) are not part of `Redacta` 1.0.0; they are added additively in `Redacta` 1.1.0 together with the image endpoint (decision 79, ADR-0020). The image response is JSON: the redacted image as Base64, its format, and the covered regions, each with entity type, score and box (decision 115).
- **TC-35** MUST: checked-in JSON fixtures per contract version are deserialized by the client tests and produced by the server tests. A fixture change that is not additive fails CI.
- **TC-52** MUST: the image endpoint accepts images as `multipart/form-data`.
- **TC-53** MUST: the server maps the current and the previous contract version. This applies from contract v2 onward; while only v1 exists the criterion is deferred (decision 80).
- **TC-54** MUST: the hybrid client knows which entities to request from the server (remote recognizers only) from a static list shipped in the client per contract version. There is no capabilities endpoint.
- **TC-58** MUST (ADR-0008): contract version 1 has exactly four routes: `POST /redacta/v1/analyze`, `POST /redacta/v1/anonymize`, `POST /redacta/v1/deanonymize` and `POST /redacta/v1/image/redact`. There is no DICOM endpoint.
- **TC-59** MUST (ADR-0009, ADR-0017): `Redacta.Client` implements `IPiiAnalyzer`, `IAnonymizer` and `IDeanonymizer`, plus an image method that calls `/redacta/v1/image/redact`. Its `IDeanonymizer` calls `/redacta/v1/deanonymize`, and the server decrypts with its configured key.

#### 8. Testing strategy

- **TC-36** MUST (golden tests, ADR-0006): expected cases are extracted from upstream test files by static parsing of their `pytest.mark.parametrize` tuples, most often `(text, expected_len, expected_positions, expected_score_ranges)`, with 13 shapes starting `(text, expected_len` or `(iban, expected_len` across `test_*recognizer*.py` (e.g. `(text, expected_len, expected_positions)`; `presidio-analyzer/tests/test_us_ssn_recognizer.py` lines 17–61). Some tests pass a module-level variable instead of a literal list (e.g. `palindrome_test_set` and `verhoeff_test_set` in `presidio-analyzer/tests/test_in_aadhaar_recognizer.py` lines 58 and 85) (examples corrected 2026-12-02). The extractor MUST handle every shape and MUST resolve those variables statically (decision 86). No Python runs at any point. Each case MUST match 100% of spans, or reference an entry in the deviation list.
- **TC-37** MUST: golden tests report mismatches against upstream `expected_score_ranges`, but a score mismatch does not fail the build. Only spans are binding.
- **TC-38** MUST: the deviation list is one versioned file in the repo. Each entry gives the upstream test id, upstream SHA, reason (regex semantics, lemma vs word-window, unported dependency, out-of-scope normalizer, per-call flags) and observed vs expected span. Each entry has a kind: `test` entries carry the upstream test id and the stale check applies; `behavior` entries record a deliberate difference with no failing upstream test and are exempt from it (decision 119). CI fails on any golden failure with no entry, and on any entry whose case now passes (stale).
- **TC-39** MUST: anonymizer tests port `presidio-anonymizer/tests` cases for conflict resolution and operators, at the same bar as TC-36: 100% pass or a deviation-list entry. Encrypt round-trip tests use Redacta's own AES-GCM vectors, since ADR-0017 drops Python compatibility.
- **TC-40** MUST (Azure, decisions 19 and 73): integration tests run against real Azure on a labeled sample of 50 English and 50 Spanish sentences authored by the maintainers. They assert mapping, chunk-boundary merging (TC-30) and offset correctness, and report precision and recall. There is no pass threshold for precision or recall. They run only from a manual `workflow_dispatch` workflow against the maintainers' own test resource before each release, never on PRs.
- **TC-41** MUST: every Spanish context word, ported from upstream or authored by Redacta (decisions 5 and 82), has a Redacta test showing it raises the score of a match it precedes, or, when the match already scores 1.0, is reported as its supportive context word (decisions 100 and 112, ADR-0027). Upstream has no test that checks its Spanish words: the ES passport test with context asserts only a score range of 0.05 to 1.0 (`presidio-analyzer/tests/test_es_passport_recognizer.py` lines 26–27).

#### 9. CI and publishing (ADR-0014, ADR-0015)

- **TC-42** MUST: GitHub Actions builds, tests and packs on every PR. Publishing uses nuget.org Trusted Publishing (GitHub OIDC), with no stored API key (ADR-0015).
  - Blocker: the `maroonedai` nuget.org organization exists and its email is confirmed (both 2026-12-02; nuget.org blocks uploads until it is, per its organization page: "Uploading packages requires that you confirm your organization account"), but the Trusted Publishing policy is not set up yet.
  - Trusted Publishing policies have a scope for publishing new packages, so the first push of a never-published package ID needs no API key.
- **TC-43** MUST: builds are deterministic, with `ContinuousIntegrationBuild=true` in CI, SourceLink (built into the .NET SDK for GitHub), `.snupkg` symbol packages and embedded untracked sources.
- **TC-44** MUST: each package is versioned and released independently with MinVer 8.0.0 and a per-package git tag prefix (ADR-0014). Only the tagged package is packed. Each package ships 0.x previews as its phase lands, then 1.0.0. A package MUST NOT reach 1.0.0 before its Redacta dependencies have (ADR-0014 rule 5); `Redacta.AspNetCore` and `Redacta.Client` therefore reach 1.0.0 only after Phase 5. Tags are `<PackageId>-v<SemVer>` (decision 108), and each Redacta dependency is packed with an explicit, already-published minimum version (decision 107, ADR-0029).
- **TC-45** SHOULD: `EnablePackageValidation` with a baseline version per package, so CI catches breaking API changes that the independent SemVer would otherwise hide. The baseline is set from each package\'s 1.0.0; 0.x previews are not checked, because SemVer allows breaking changes there (decision 117).
- Docs: docfx to GitHub Pages (decision 22), built in the same workflow.
- Solution: one `Redacta.slnx` at the repo root, in the XML solution format, which `dotnet new sln` creates by default from .NET 10 (https://learn.microsoft.com/en-us/dotnet/core/compatibility/sdk/10.0/dotnet-new-sln-slnx-default). There is no `.sln` file (decision 120).

#### 10. Licensing and attribution (ADR-0016)

- **TC-46** MUST: the repo and every package include Redacta's MIT `LICENSE` (copyright line "Copyright (c) Redacta contributors", ADR-0016) plus the upstream Presidio MIT notice (copyright line "Presidio Contributors", upstream `LICENSE` line 3), stating that the recognizers, patterns and algorithms are ported from it, with a link to the upstream repository and the pinned SHA (decision 88).
- **TC-47** MUST: Redacta maintains its own third-party notices for the packages it references directly (transitive packages, such as SkiaSharp's native assets with Skia, FreeType and libpng, carry their own notices; decision 106):
  - SkiaSharp (MIT)
  - fo-dicom (MS-PL)
  - `libphonenumber-csharp` (Apache-2.0), if adopted after the TC-4 spike

  The upstream `NOTICE` lists Python dependencies (`regex`, spaCy, OpenCV, pydicom, ...) that Redacta does not ship, so it is not copied (decision 88, ADR-0021).
- **TC-56** MUST: the README describes Redacta as a "port of Presidio (originally created by Microsoft); not affiliated with Microsoft". Upstream is now community-governed under `data-privacy-stack`, not Microsoft (upstream [project_transition.md](https://github.com/data-privacy-stack/presidio/blob/main/docs/project_transition.md), lines 5–7). This amends decision 6.

#### 11. Upstream drift (decision 20)

- **TC-48** MUST: the repo records the ported upstream commit SHA in one file. The initial value is `1d597a971e5a4c2945b73a0605f08f725d6e0378`.
- **TC-49** MUST (decision 94, ADR-0024): every release reviews the upstream diff since that SHA for:
  - `presidio-analyzer/presidio_analyzer/predefined_recognizers/`
  - `presidio-analyzer/tests/`
  - `presidio-anonymizer/presidio_anonymizer/operators/`
  - `presidio-anonymizer/presidio_anonymizer/anonymizer_engine.py`
  - `presidio-image-redactor/presidio_image_redactor/`

  New or changed test cases go through TC-36/TC-38, and the recorded SHA is bumped in the same PR.
- Upstream changes fast: `analyzer_engine.py` already marks unsupported-entity tolerance as deprecated (lines 246–250), and the Azure recognizer carries in-code notes on regressions (`azure_ai_language.py` lines 47–52). Drift review is a release-checklist step, with no fixed time budget.

### Success Metrics

Binding goals: 100% parity, 8 packages published, and 0 AOT warnings in the strict packages. Downloads, stars and adopters are tracked with no target.

| Metric | Measured by | Baseline | Target |
|---|---|---|---|
| Parity (regex and anonymizer) | Ported upstream cases matching or listed as deviations, divided by all ported cases | None (nothing ported yet) | 100% (decisions 12 and 62) |
| Packages published | Count of the 8 packages on nuget.org under `maroonedai` | 0 | 8 at 1.0.0 |
| AOT/trim warnings from the 3 strict packages | Publish a sample app with PublishAot and trimming | None | 0 |
| NuGet downloads | nuget.org stats per package | 0 | Tracked, no target |
| GitHub stars | GitHub | 0 | Tracked, no target |
| Adopters beyond the maintainers | Issues, mentions, dependents | 0 | Tracked, no target |
| Time to 1.0.0 | Weeks from start until all 8 packages have shipped 1.0.0 | None | 16 to 18 weeks (planning target) |
| Local analysis performance | BenchmarkDotNet in CI | None | Reported, no threshold |
| WASM size | Published size of the Blazor WASM sample | None | Reported, no threshold |
| Open deviation-list entries per release | Count in the docs | None | Tracked, no target |

Deviation-list count has no target. Time to first working sample is not measured.

Analytics requirements: the library collects no telemetry that includes text or detected values. There are no docs-site analytics. Public sources (nuget.org, GitHub) are the only data. Adoption numbers cannot be tied to the maintainers' own apps without private data.

### GTM Approach

Open-source release with no sales or marketing team.

**Messaging (plain statement).** Redacta is a C# port of Presidio's analyzer, anonymizer and image-redactor, packaged as eight NuGet packages for .NET 10. Pattern-based detection runs locally and works in Blazor WASM and MAUI. Name detection uses the user's own Azure AI Language resource. Image redaction uses Azure Document Intelligence Read, or Azure AI Vision Read until its retirement. The README wording is: "port of Presidio (originally created by Microsoft); not affiliated with Microsoft".

**Channels and artifacts.**
- nuget.org: the `maroonedai` nuget.org organization (created 2026-12-02). Request the `Redacta.*` ID prefix reservation from nuget.org (email account@nuget.org); NuGet staff decide.
- GitHub `maroonedai/redacta`: README, MIT license, Presidio attribution, issues, releases.
- docfx site on GitHub Pages, including quickstart, entity list, Azure mapping table, deviation list and `az` steps.
- Samples in the repo: ASP.NET Core, worker, Blazor WASM. MAUI is a docs snippet.

**Launch sequence.**
1. Create the nuget.org org (done 2026-12-02) and GitHub Actions Trusted Publishing.
2. Release 0.x previews of each package as its phase lands.
3. Release 1.0.0 per package. There is no single family launch date.

**Announcement.** A GitHub release and the README at 1.0 only. No preview announcement, blog or social posts.

**Honest limits to state in the launch material.**
- English and Spanish only.
- NER needs Azure and incurs Azure cost.
- Data sent to Azure is the user's residency responsibility.
- Not compatible with Python Presidio outputs.
- Single maintainer.
- PDF redaction is not supported.

### Open Issues

Ranked by how much the answer changes the plan. These are verification tasks, not product questions.

1. **libphonenumber-csharp spike.** The Phase 1 AOT and WASM-size spike decides whether the phone recognizers ship or become deviation-list entries (decision 30).
2. **`AesGcm` on MAUI.** `AesGcm.IsSupported` on MAUI iOS and Android is checked by a Phase 1 verification task (TC-15).

Resolved on 2026-12-01:
- Azure category names: all 16 TC-24 Azure values exist in the `Azure.AI.TextAnalytics` 5.3.0 `PiiEntityCategory` enum. `USUKPassportNumber` is the wire value; the C# property is `UsukPassportNumber` (decision 83).

Resolved on 2026-11-26:
- `Redacta.AspNetCore` and `Redacta.Image` ordering: text endpoints ship as 0.x in Phase 3; the image endpoint and the 1.0.0 of `Redacta.AspNetCore` and `Redacta.Client` come after Phase 5. A package never reaches 1.0.0 before its Redacta dependencies (decision 69, ADR-0014).
- Trusted Publishing on first publish: policies have a scope for publishing new packages, so no one-time API key is needed (ADR-0015).
- LLM recognizer contract: decision 72.
- Azure confidence: used unchanged as the score (ADR-0007).
- Hash salt: upstream behavior is kept, a random 32-byte salt per entity or a caller salt of at least 16 bytes (TC-16).
- Azure integration sample: decision 73.
- Batch anonymizer engine: out of v1.
- Both OCR engines live in `Redacta.Image` (decisions 35 and 81, ADR-0018).

**Risks and how to address them**

| Risk | Mitigation |
|---|---|
| Python `regex` vs .NET `Regex` differences | Deviation list; port tests first per recognizer, then the implementation |
| Data leaves user boundary via Azure | Document residency and cost; clients never call Azure directly |
| Azure names and scores differ from Presidio | Documented mapping table and integration tests |
| Upstream drift | Record the SHA and review the diff each release |
| Open PII proxy via unauthenticated `MapRedacta` | `RequireAuthorization()` by default; docs warning |
| Bus factor 1 | Documented sync and release procedures; keep v1 scope fixed |
| Scope: 78 country files plus 7 other packages in 16 to 18 weeks | Packages release independently, so a slip in Phase 4 or 5 does not block the 1.0.0 of `Redacta`, `Redacta.Azure` or `Redacta.Hosting`. A Phase 5 slip does delay the 1.0.0 of `Redacta.AspNetCore` and `Redacta.Client` (decision 69) |
| Second OCR engine adds about 3 to 4 days to Phase 5 | Vision Read is opt-in; Document Intelligence Read is the default (decision 81) |
| Azure Vision Image Analysis 4.0, which hosts Vision Read, retires on 2028-09-25 | Document Intelligence Read is the default; Vision Read is opt-in and is removed in the first major version of `Redacta.Image` after that date (ADR-0018) |
| The Document Intelligence free tier (F0) accepts files up to 4 MB, below the 10 MB default image limit | Docs tell F0 users to lower the limit or use the paid tier |
| libphonenumber-csharp may not be AOT- or WASM-size friendly | Phase 1 spike; fallback is a deviation-list entry |
| AES unsupported in Blazor WASM | Encrypt and decrypt go through the server |
| SkiaSharp in every ASP.NET Core host | Document the Linux native-assets package |

### Q&A

Questions are anticipated, not collected. No asker is on record. Rows that restated settled decisions without change were removed; the rows below changed with the latest answers.

| Asked by | Question | Answer |
|---|---|---|
| Anticipated: adopter | Does it work in Blazor WASM and MAUI? | Yes. `Redacta.Client` runs regex locally and calls your backend for NER, encrypt and decrypt, because AES is unsupported in Blazor WASM (decisions 1, 14, 16, 28, 29). |
| Anticipated: adopter | Which languages are supported? | English and Spanish. Spanish context words cover generic and Spain recognizers. Other countries' recognizers run for any supported language. Other request languages throw (decisions 5, 31, 32, 48). |
| Anticipated: adopter | Do I need Azure? | For names and locations, yes: Azure AI Language PII. For image text, Azure Document Intelligence Read (default) or Azure AI Vision Read. Pattern-based detection needs no Azure. An optional `Redacta.AI` recognizer works with any `IChatClient` (decisions 3, 14, 35, 81). |
| Anticipated: adopter | Can I put my keys in a client app? | No. Neither Azure keys nor the encryption key reach clients. Client NER, OCR and encryption go through your backend using `Redacta.AspNetCore` (decisions 16, 29). |
| Anticipated: adopter | Can I use my own OCR engine or local NER? | OCR: yes, via `IOcrEngine`; two engines ship. NER: only through `IRecognizer`; local NER is not built in v1 (decisions 3, 14, 35). |
| Anticipated: adopter | How does this relate to Presidio? | It is a port. Presidio was originally created by Microsoft and is MIT. Attribution is kept. Redacta is not affiliated with Microsoft (decision 44, which amends decision 6). |
| Anticipated: adopter | Do I need to install all eight packages? | No. Each package has independent SemVer, with 0.x previews and then its own 1.0.0 (decisions 14, 42). |
| Anticipated: adopter | What .NET versions work? | .NET 10 in v1. `net12.0` is added when it ships, and `net10.0` is dropped at its end of support (decisions 4, 65). |

### Feature Timeline and Phasing

Phases follow build order. The total is 16 to 18 weeks of one developer's side-project time, shown as the backlog's two-week sprints, counted from Sprint 1, which starts 2026-12-07, with calendar dates (decision 84 amends decision 41; decision 92 aligns the phases to the sprints).

| Feature | Status | Sprints, weeks (dates) |
|---|---|---|
| **Phase 1: `Redacta` core and recognizers.** Repo, CI, Trusted Publishing, phone AOT/WASM-size spike, `IPiiAnalyzer`, `IRecognizer`, registry, generic and 78 country recognizers, context enhancer (en/es), anonymizer operators, deanonymize, parity tests and deviation list, docfx skeleton. | Backlog | Sprints 1–4, weeks 1 to 8 (2026-12-07 to 2027-01-31) |
| **Phase 2: `Redacta.Azure` and `Redacta.Hosting`.** Azure NER, mapping, auth, chunking, integration tests on labeled sample, `AddRedacta`. | Backlog | Sprint 5, weeks 9 to 10 (2027-02-01 to 2027-02-14) |
| **Phase 3: `Redacta.AspNetCore` and `Redacta.Client`.** `MapRedacta` with the text endpoints (analyze, anonymize, deanonymize), secure defaults, hybrid typed client including `IDeanonymizer`, ASP.NET Core and Blazor WASM samples. Both packages ship as 0.x here. The image endpoint `/redacta/v1/image/redact` and their 1.0.0 come after Phase 5 (decision 69). The image DTOs are not in `Redacta` 1.0.0; they are added additively in `Redacta` 1.1.0 together with the image endpoint (decision 79). | Backlog | Sprints 6–7, weeks 11 to 14 (2027-02-15 to 2027-03-14); image endpoint and 1.0.0 in Sprint 9 (2027-03-29 to 2027-04-11) |
| **Phase 4: `Redacta.AI`.** `LlmRecognizer`, Foundry sample. | Backlog | Sprint 8, weeks 15 to 16 (2027-03-15 to 2027-03-28) |
| **Phase 5: `Redacta.Image` and `Redacta.Image.Dicom`.** `IOcrEngine`, Azure Document Intelligence Read (default) and Vision Read (opt-in) (about 3 to 4 days), SkiaSharp redaction, `fo-dicom` redaction, MAUI docs snippet. | Backlog | Sprints 8–9, weeks 15 to 18 (2027-03-15 to 2027-04-11) |
| **Releases.** 0.x previews as each phase lands, then 1.0.0 per package. `Redacta` reaches 1.0.0 in Sprint 7, with `Redacta.Hosting` and `Redacta.Azure`, once the text DTOs (TC-34) exist (decision 95). No package reaches 1.0.0 before its Redacta dependencies. Docs site complete, worker sample, final deviation list, upstream SHA recorded. | Backlog | After each package's phase |

Dependencies: the nuget.org `maroonedai` organization (created and email-confirmed 2026-12-02) must have a Trusted Publishing policy before the first publish. Phases 2 to 5 depend on Phase 1's interfaces. If time runs out, defer Phase 4 or 5 and not Phase 1 to 3. Deferring Phase 5 leaves `Redacta.AspNetCore` and `Redacta.Client` at 0.x (decision 69).

### Decision Log

All decisions were confirmed by the user. Decisions 1 to 26 came from a grilling session. Decisions 27 to 67 are the answers to the follow-up batch, and decisions 68 to 75 are the final batch (F1 to F8), and decisions 76 and 77 record ADR-0010 and ADR-0013 on their own, and decisions 78 to 80 are amendments C1, M2 and M7, all confirmed on 2026-11-26 and all accepted. Decisions 81 to 97 were confirmed on 2026-12-01 and decisions 98 to 119 on 2026-12-02, after a live fact check of the docs and an independent readiness review. Number 66 is retired: it was only a cross-reference to decision 65. Numbers are never reused. Alternatives are listed only where recorded. ADR numbers mark the decisions each ADR records.

| Date | Decision | Why | Alternatives rejected |
|---|---|---|---|
| 2026-11-26 | 1. Driver: a community .NET library, also usable client-side (WASM/MAUI). (ADR-0001) | Serves the .NET ecosystem and client apps. | A REST wrapper over Presidio Docker |
| 2026-11-26 | 2. First consumers: the maintainers' own apps (ASP.NET Core, console/worker, Blazor WASM, MAUI) and the OSS community. | Gives real use cases from day one. | None recorded |
| 2026-11-26 | 3. NER uses Azure AI Language PII only (`Azure.AI.TextAnalytics`). Local ONNX NER can be added later behind `IRecognizer`. (ADR-0002) | Keeps v1 scope and package size small. | Local ONNX NER in v1 |
| 2026-11-26 | 4. Target framework is `net10.0` only. (Extended by decision 65.) (ADR-0004) | net8.0 is out of support since 2026-11-10. | net8.0, netstandard2.0, .NET Framework |
| 2026-11-26 | 5. Text languages are English and Spanish. Redacta writes its own Spanish context words. (Amended by decision 82, because the premise in the next column is wrong.) (ADR-0005) | Upstream context words are English only. | None recorded |
| 2026-11-26 | 6. License is MIT, with Presidio MIT LICENSE/NOTICE attribution kept (NOTICE handling set by decision 88). "Presidio" is not used in package names. The README says "port of Microsoft Presidio". (README wording amended by decision 44.) (ADR-0016) | Upstream is MIT; avoids implying endorsement. | None recorded |
| 2026-11-26 | 7. Repo is GitHub org `maroonedai`, repo `maroonedai/redacta`. | The org exists. | None recorded |
| 2026-11-26 | 8. 1 developer, side project; v1.0 in about 16 to 18 weeks, no fixed date. (Release shape amended by decision 42.) | Team capacity. | None recorded |
| 2026-11-26 | 9. DI entry point is `services.AddRedacta(...)`. | One-line setup. | None recorded |
| 2026-11-26 | 10. All 18 upstream countries (77 recognizer files) plus generic recognizers are in v1. (File count corrected to 78 by decision 83.) | Matches upstream breadth. | None recorded |
| 2026-11-26 | 11. Canonical entity names are Presidio's (PERSON, CREDIT_CARD, US_SSN, ...). Azure categories are mapped onto them. (ADR-0007) | Consistent names across recognizers. | None recorded |
| 2026-11-26 | 12. Regex parity: 100% span match on ported upstream test cases, or an entry in a documented deviation list. Expected spans come from upstream test files; no Python runs. (ADR-0006) | Measurable parity bar that tolerates .NET regex differences. | None recorded |
| 2026-11-26 | 13. No Python interop or compatibility (for example, encrypt output need not be decryptable by Python Presidio). (ADR-0001, ADR-0017) | C# only keeps scope small. | None recorded |
| 2026-11-26 | 14. v1 has eight packages, all in v1, with independent SemVer per package rather than lockstep: `Redacta`, `Redacta.Azure`, `Redacta.AI`, `Redacta.Hosting`, `Redacta.AspNetCore`, `Redacta.Client`, `Redacta.Image`, `Redacta.Image.Dicom`. (OCR engine set amended by decision 35.) (ADR-0003, ADR-0014) | Users take only what they need. | Lockstep versioning |
| 2026-11-26 | 15. No infrastructure maintained by the project. Docs give `az` CLI steps only. | Single maintainer capacity. | Bicep or azd templates |
| 2026-11-26 | 16. Clients never hold Azure keys. NER and OCR from client apps go through the user's backend via `Redacta.AspNetCore`. (ADR-0008) | Secrets stay server-side. | None recorded |
| 2026-11-26 | 17. `Redacta`, `Redacta.Hosting` and `Redacta.Client` are strictly AOT- and trim-safe. `Redacta.Azure`, `Redacta.AI`, `Redacta.AspNetCore` and `Redacta.Image*` are best-effort. (ADR-0003) | Client targets need it; dependencies on Azure SDK, MEAI, fo-dicom and SkiaSharp may not allow it. | None recorded |
| 2026-11-26 | 18. `Redacta.Azure` auto-chunks internally, with fixed constants: 5,120 characters per document, 10 documents per call, split at sentence or whitespace boundaries, about 200-character overlap, dedupe keeping the higher score. No config option. (Document count corrected to 5 by decision 83.) (ADR-0011) | Azure's data limits; small API. | A configurable chunking option |
| 2026-11-26 | 19. NER accuracy is checked by integration tests against real Azure on a small labeled sample the maintainers write. (Sample size set by decision 73.) (ADR-0002) | The project does not own the model. | An external evaluation dataset |
| 2026-11-26 | 20. Upstream sync: record the ported upstream commit SHA in the repo and review the upstream diff each release, as a release-checklist step with no fixed time budget. (ADR-0006) | Makes drift visible. | None recorded |
| 2026-11-26 | 21. Samples in repo: ASP.NET Core, worker, Blazor WASM. MAUI is a docs snippet only. | Limits maintenance load. | A MAUI sample project |
| 2026-11-26 | 22. Docs are a docfx-generated site on GitHub Pages, plus the README. | Generated from XML docs and free to host. | None recorded |
| 2026-11-26 | 23. CI and publishing use GitHub Actions with nuget.org Trusted Publishing (GitHub OIDC, no long-lived API key). (ADR-0015) | No key to leak. | A long-lived API key |
| 2026-11-26 | 24. NuGet owner is the `maroonedai` organization on nuget.org (to be created). Reserve ID prefix `Redacta.*` after first publish. (Prefix wording corrected by decision 83.) (Organization created 2026-12-02.) (ADR-0015) | Ownership and ID protection. | None recorded |
| 2026-11-26 | 25. Out of scope: presidio-cli, presidio-structured (pandas), standalone Docker service, Bicep/azd templates, local NER, Python compat, older TFMs. | Scope control for one developer. | The listed items |
| 2026-11-26 | 26. Logging redaction: point users to `Microsoft.Extensions.Compliance.Redaction`; do not build it. | Already exists in the platform. | Building a logging redactor |
| 2026-11-26 | 27. (S1) Operators are replace, mask, hash, encrypt, decrypt, redact and keep. `custom` means the user implements their own `Operator` class. `surrogate_ahds` is out. | Redact and keep are small. | `surrogate_ahds` |
| 2026-11-26 | 28. (S2) Encryption uses AES-GCM (authenticated). No CBC. (ADR-0017) | Authenticated encryption. | AES-CBC |
| 2026-11-26 | 29. (S3) The encryption key for `/anonymize` comes from server configuration only and is never sent by clients. (ADR-0008, ADR-0017) | Secrets stay server-side. AES throws `PlatformNotSupportedException` in Blazor WASM, so encrypt and decrypt from WASM go through the server. | None recorded |
| 2026-11-26 | 30. (S4) The phone recognizer uses libphonenumber-csharp (Apache-2.0) after a Phase 1 AOT/WASM-size spike; fallback is a deviation-list entry. Email is regex only, with no Public Suffix List validation, recorded as a deviation. | Confirmed by the user; the spike checks the strict AOT constraint. | Public Suffix List validation for email |
| 2026-11-26 | 31. (S5) Recognizers for non-en/es countries (de, it, ko, pl, sv, fi, th, tr and others) are registered language-agnostic, running for any requested language, and keep their native context words. | Confirmed by the user. | None recorded |
| 2026-11-26 | 32. (S6) Spanish context words cover generic and Spain recognizers only. (Source of the words set by decision 82.) | Limits Phase 1 effort. | None recorded |
| 2026-11-26 | 33. (S7) Text normalizer and `PhraseContextAwareEnhancer` are out of v1. | Confirmed by the user. | None recorded |
| 2026-11-26 | 34. (S8) OCR pre-processing (OpenCV filters) is out of v1. | Confirmed by the user. | None recorded |
| 2026-11-26 | 35. (S9) Both OCR engines ship behind `IOcrEngine`: Azure AI Vision Read (default; sync; screenshots, photos, DICOM burned-in text; suits `MapRedacta`) and Azure Document Intelligence Read (opt-in, for example `.UseDocumentIntelligenceOcr(...)`; scanned forms and IDs; async polling). PDF redaction is out of v1. Adds about 3 to 4 days. Amends decision 14. (Default engine changed by decision 81.) (ADR-0012) | Microsoft OCR guidance splits these use cases. | Vision Read only |
| 2026-11-26 | 36. (S10) Images: PNG and JPEG in, same format out, solid-color fill. | Small v1 scope. | None recorded |
| 2026-11-26 | 37. (S11) DICOM ports upstream behavior: burned-in text on pixel data, fill contrast or background, padding 25, crop ratio 0.75 defaults, optional metadata-assisted detection. Streams and `DicomFile` objects only, with no file-path or directory helpers. | Parity with upstream. | None recorded |
| 2026-11-26 | 38. (S12) `Redacta.AspNetCore` depends on `Redacta.Image` (SkiaSharp in every host). Docs cover the Linux native-assets package. No ninth package. (ADR-0003, ADR-0008) | Keeps the package count at eight. | A ninth package |
| 2026-11-26 | 39. (P1) Author and approvers are "maroonedai maintainers", with no personal names. | Public OSS project. | None recorded |
| 2026-11-26 | 40. (P2) Downloads, stars and adopters are tracked with no target. Binding goals: 100% parity, 8 packages published, 0 AOT warnings in the strict packages. | No baseline exists. | None recorded |
| 2026-11-26 | 41. (P3) No calendar dates. Relative weeks: Phase 1 weeks 1 to 7, Phase 2 weeks 8 to 10, Phase 3 weeks 11 to 13, Phase 4 weeks 14 to 15, Phase 5 weeks 15 to 18. (Amended by decisions 84 and 92.) | Side project with no fixed date. | None recorded |
| 2026-11-26 | 42. (P4) Releases are 0.x previews per package as its phase lands, then 1.0.0 per package. No single family launch date. Amends decision 8. (ADR-0014) | Fits independent SemVer. | None recorded |
| 2026-11-26 | 43. (P5) Announcement is a GitHub release and the README at 1.0 only. | Single maintainer capacity. | None recorded |
| 2026-11-26 | 44. (P6) README wording is "port of Presidio (originally created by Microsoft); not affiliated with Microsoft". Amends decision 6. (ADR-0016) | Presidio is now community-governed under data-privacy-stack. | None recorded |
| 2026-11-26 | 45. (P7) Performance: BenchmarkDotNet reported in CI, with no failing threshold in v1. | No baseline exists. | None recorded |
| 2026-11-26 | 46. (P8) No docs-site analytics and no issue-response SLA. | Single maintainer capacity. | None recorded |
| 2026-11-26 | 47. (P9) WASM size: measure and report only. Country recognizers are on by default, and apps can opt into a subset through `options.Countries`. | Keeps full upstream breadth by default. | None recorded |
| 2026-11-26 | 48. (D1, D2) The DDD is written in English. An unsupported language throws, and a requested entity with no recognizer throws. | Public OSS project; no silent empty results. | None recorded |
| 2026-11-26 | 49. (D3) A context word is a run of letters or digits, lowercased, with no stop-word list. Defaults from upstream: 5 words before, 0 after, +0.35, minimum 0.4, substring match. (Phrase matching added by decision 99.) (ADR-0005) | Parity with upstream. | None recorded |
| 2026-11-26 | 50. (D4) Regex timeout is 1 second by default, configurable through options. A timeout skips that pattern with a warning. (Amended by decision 70.) (ADR-0006) | ReDoS protection. | None recorded |
| 2026-11-26 | 51. (D5) Recognizers are configured in code and options (countries, entities). | Keeps AOT safety; no reflection. | YAML or reflection loading |
| 2026-11-26 | 52. (D6) Unmapped Azure categories pass through uppercased. Address maps to LOCATION, Organization to ORGANIZATION, USUKPassportNumber to US_PASSPORT. (ADR-0007) | No PII is lost. | None recorded |
| 2026-11-26 | 53. (D7) Overlapping chunk results of the same entity type merge to the union span, keeping the higher score. (ADR-0011) | Confirmed by the user. | None recorded |
| 2026-11-26 | 54. (D8) Any Azure chunk or document error makes the whole analyze call throw. (ADR-0011) | No silent partial results. | None recorded |
| 2026-11-26 | 55. (D9) Hybrid client: for client calls the server runs only remote recognizers. The client merges local and remote results, dedupes (DET rules), then applies the threshold and allow list. (Order corrected by decision 111.) (ADR-0009) | Confirmed by the user. | None recorded |
| 2026-11-26 | 56. (D10) Client cannot reach the server: throw, with no silent partial results. (ADR-0009) | Confirmed by the user. | Partial local results |
| 2026-11-26 | 57. (D11) Wire contract: versioned routes `/redacta/v1/...`, additive-only within a version, images as multipart/form-data. The server keeps the current and previous contract version (from contract v2 onward; deferred while only v1 exists, decision 80). Default limits 1 MB text and 10 MB images, configurable. HTTP endpoints do not accept user-supplied regex (ReDoS). Rate limiting is left to the host. The NER entity list for the client is a static list shipped per contract version. (ADR-0008) | Stable contract and abuse limits. | None recorded |
| 2026-11-26 | 58. (D12) Names: separate `IDeanonymizer`, result type `AnonymizerResult`, `IImageRedactor`, `IDicomRedactor`. Conflict strategies are `MergeSimilarOrContained` (default) and `RemoveIntersections`. | Confirmed by the user. | A `None` strategy |
| 2026-11-26 | 59. (D13) Telemetry uses `ILogger` and `ActivitySource` and never logs text or detected values. The core may depend on `Microsoft.Extensions.Logging.Abstractions`. | No PII in logs. | None recorded |
| 2026-11-26 | 60. (D14) Each provider package adds its own builder extension, for example `services.AddRedacta().AddAzureLanguage(...)`. `Redacta.Hosting` does not reference providers. | Keeps Hosting dependency-free. | None recorded |
| 2026-11-26 | 61. (A1) AES-GCM gets its own ADR. (ADR-0017) | Records decision 28. | None recorded |
| 2026-11-26 | 62. (A2) Anonymizer parity uses the same bar as regex: 100% on ported tests or a deviation-list entry. Upstream expected score ranges are reported, not failing. (ADR-0006) | Consistent parity bar. | None recorded |
| 2026-11-26 | 63. (A3) Versioning tool is MinVer with a per-package git tag prefix. (ADR-0014) | Fits independent SemVer. | None recorded |
| 2026-11-26 | 64. (A4) Azure integration tests run as a manual `workflow_dispatch` against the maintainers' own test resource before each release, never on pull requests. (ADR-0002) | Avoids cost and secrets on PRs. | None recorded |
| 2026-11-26 | 65. (A5) TFM policy: add `net12.0` when it ships (next LTS by Microsoft's even-numbered release policy; not yet announced) and drop `net10.0` at its end of support. (ADR-0004) | Tracks LTS support. | None recorded |
| 2026-11-26 | 67. (A6) The async Azure Language API is rejected on polling latency and complexity, not measured. (ADR-0011) | Keeps the sync path simple. | Async Azure Language API |
| 2026-11-26 | 68. (F1) Add `POST /redacta/v1/deanonymize`. `Redacta.Client` implements `IDeanonymizer`, decrypting through the server with the server-side key. (ADR-0008, ADR-0009, ADR-0017) | AES is unavailable in Blazor WASM, and the endpoint list had no decrypt route. | None recorded |
| 2026-11-26 | 69. (F2) `Redacta.AspNetCore` and `Redacta.Client` ship the text endpoints as 0.x in Phase 3; the image endpoint and their 1.0.0 come after Phase 5. A package never reaches 1.0.0 before its Redacta dependencies. (0.x references set by decision 96.) (ADR-0014) | `Redacta.AspNetCore` depends on `Redacta.Image`, which lands in Phase 5. | None recorded |
| 2026-11-26 | 70. (F3) Built-in `[GeneratedRegex]` patterns use a fixed 1-second compile-time timeout. The options timeout applies only to user-supplied patterns. Amends decision 50. (ADR-0006) | `[GeneratedRegex]` takes its timeout as a compile-time attribute argument. | None recorded |
| 2026-11-26 | 71. (F4) Encryption keys are raw 128-, 192- or 256-bit bytes, Base64 in configuration, with no string-to-key conversion. Payload: `Base64Url(nonce[12] ‖ ciphertext ‖ tag[16])`. (ADR-0017) | One unambiguous key and wire format. | String key used as raw UTF-8 bytes (upstream) |
| 2026-11-26 | 72. (F5) `LlmRecognizer` asks for structured JSON `{entity_type, text, start, end, score}`, verifies `text[start..end]`, else uses the first exact occurrence, else drops the finding. Minimum score 0.5. Unknown labels pass through uppercased. | Model offsets are untrusted; no PII is lost to unknown labels. | Consolidating unknown labels into `GENERIC_PII_ENTITY` (upstream) |
| 2026-11-26 | 73. (F6) The Azure integration sample is 50 English and 50 Spanish sentences authored by the maintainers. Precision and recall are reported, with no pass threshold. | The project does not own the model. | None recorded |
| 2026-11-26 | 74. (F7) Image redaction requires a language, as text analysis does. (ADR-0018 rule 8, which carries over superseded ADR-0012) | Same rule as decision 48; no silent default. | Upstream default of `en` |
| 2026-11-26 | 75. (F8) The image route is `POST /redacta/v1/image/redact` only. There is no DICOM endpoint. (ADR-0008) | Keeps the wire contract small. | None recorded |
| 2026-11-26 | 76. `MapRedacta()` applies `RequireAuthorization()` by default; anonymous access only through an explicit `AllowAnonymous()` by the host. Rate limiting is left to the host. (ADR-0010) | Endpoints accept raw PII and spend the host's Azure budget; a forgotten auth setup must fail closed. | Anonymous by default; built-in Redacta API-key auth |
| 2026-11-26 | 77. `Redacta.Image` uses SkiaSharp (MIT) for decoding, drawing fills and encoding. (ADR-0013) | MIT license asks only that its notice be kept (reason corrected by decision 98); cross-platform including Linux and MAUI. | SixLabors ImageSharp (Split License); System.Drawing.Common (Windows-only) |
| 2026-11-26 | 78. (C1) `Redacta.Azure`, `Redacta.AI` and `Redacta.Image` reference `Redacta.Hosting`; `Redacta.Image.Dicom` references `Redacta.Image`. `Redacta.Hosting` never references a provider package. (ADR-0003) | Builder extensions such as `AddRedacta().AddAzureLanguage(...)` need the builder type in Hosting, and core may not hold DI abstractions (TC-1). | None recorded |
| 2026-11-26 | 79. (M2) The image DTOs (`/redacta/v1/image/redact` request and response) are not part of `Redacta` 1.0.0. They are added additively in `Redacta` 1.1.0 together with the image endpoint. (ADR-0020) | The image endpoint lands after Phase 5, and additive DTOs are a minor-version change. | None recorded |
| 2026-11-26 | 80. (M7) "The server keeps the current and previous contract version" (decision 57, R42, US-14, TC-53) applies from contract v2 onward. While only v1 exists the criterion is deferred. (ADR-0008) | With one contract version there is no previous version to serve or test. | None recorded |
| 2026-12-01 | 81. Azure Document Intelligence Read is the default OCR engine; Azure AI Vision Read is opt-in (`.UseVisionReadOcr(...)`) and is removed in the first major version of `Redacta.Image` after its retirement. Amends decision 35. (ADR-0018) | Microsoft retires Image Analysis 4.0, which hosts Vision Read, on 2028-09-25. | Keep Vision Read as the default and document the retirement; ship Document Intelligence Read only |
| 2026-12-01 | 82. Spanish context words: port upstream's where they exist (the Spain recognizers in code, `CreditCardRecognizer` in `default_recognizers.yaml`), and author Spanish words only for the generic recognizers that have none. Amends decision 5. (Reason corrected and testing widened by decision 100.) (ADR-0019) | Decision 5 assumed upstream context words are English only, which is false at the pinned SHA. | Author all Spanish words |
| 2026-12-01 | 83. Fact corrections from a live check: Azure PII takes 5 documents per request, not 10 (decision 18); upstream has 78 country recognizer files, not 77 (decision 10); the `Redacta.*` prefix reservation is requested from nuget.org staff, with no publish-first rule (decision 24); Open Issue 3 is closed. Accepted ADRs get these as errata in their context text; a changed decision gets a new ADR. | The docs must match live sources. | Superseding ADRs for every factual correction |
| 2026-12-01 | 84. Calendar dates are allowed in the PRD. Sprint 1 starts 2026-12-07; nine two-week sprints; the Phasing table shows dates next to weeks. Amends decision 41. | The backlog runs on real sprint dates. | Keep calendar dates only in the backlog manifest |
| 2026-12-01 | 85. The "Redacta SDLC Backlog" GitHub project is public, like the repo. A foundation devops task sets it with `gh project edit --visibility PUBLIC` after the board is created. | The repo is public; the board setup script cannot set visibility. | A private project; recording it only in CLAUDE.md |
| 2026-12-01 | 86. The golden-test extractor resolves module-level test-case variables (e.g. `palindrome_test_set`, `verhoeff_test_set`; examples corrected 2026-12-02) statically, in addition to literal `pytest.mark.parametrize` lists. No Python runs. | Every upstream case is ported instead of falling back to deviation entries. | Literal lists only, with variable-based cases hand-ported or listed as deviations |
| 2026-12-01 | 87. `EsPassportRecognizer` is enabled by default in Redacta. Upstream disables it (`default_recognizers.yaml:277`); the difference is a deviation-list entry. | Spanish passports are detected without extra configuration. | Parity: disabled by default |
| 2026-12-01 | 88. Redacta ships Presidio's MIT copyright and permission notice and a "ported from Presidio" statement with the upstream link and pinned SHA. The upstream NOTICE file is not copied. (ADR-0021) | Upstream's NOTICE lists Python dependencies Redacta does not ship. | Copy the upstream NOTICE verbatim |
| 2026-12-01 | 89. Every built-in pattern MUST use `RegexOptions.CultureInvariant`, with a `tr-TR` test. (ADR-0022) | Under `tr-TR`, `IgnoreCase` without it misses "I" against "i". | SHOULD, as ADR-0006 rule 6 said |
| 2026-12-01 | 90. ANO-5 ports upstream's merge test exactly: same-type findings merge when the gap is one or more ASCII spaces, optionally followed by one trailing newline (Python `$` before a final `\n`). | Parity with upstream's anonymizer tests. | Spaces only, with the trailing-newline case as a deviation |
| 2026-12-01 | 91. Every country recognizer is enabled by default (R35). Upstream disables 70 recognizers in `default_recognizers.yaml` (68 of them country-specific); one deviation-list entry records that difference. Generalizes decision 87. | One rule instead of a per-recognizer list. | Upstream parity per recognizer |
| 2026-12-01 | 92. The Phasing table follows the backlog's two-week sprints: Phase 1 Sprints 1–4, Phase 2 Sprint 5, Phase 3 Sprints 6–7 with the image endpoint in Sprint 9, Phase 4 Sprint 8, Phase 5 Sprints 8–9. Amends decision 41's week numbers. | Two-week sprints cannot match odd week boundaries; the backlog is the plan that runs. | Move the AI epic into Sprint 7 to keep decision 41's weeks |
| 2026-12-01 | 93. CI MUST publish the Native AOT and trimmed WASM smoke apps on every pull request, and any trim or AOT warning fails the build. (ADR-0023) | Some warnings appear only when an app is published. | SHOULD, as ADR-0003 rule 1 said |
| 2026-12-01 | 94. Every release MUST review the upstream Presidio diff since the recorded SHA, sort each change (re-extract tests, port patterns, rewrite logic, or mark Python-only) and bump the SHA in the same pull request. (ADR-0024) | Upstream fixes, such as `ab2dd2af` keeping analyzed text out of logs, reach Redacta only through the review. | SHOULD; review only on upstream releases and Redacta minor or major releases |
| 2026-12-01 | 95. `Redacta` reaches 1.0.0 in Sprint 7, with `Redacta.Hosting` and `Redacta.Azure`, after the text DTOs (TC-34) are built. | The backlog builds the DTOs in Sprints 6 and 7. | 1.0.0 at the end of Phase 1, with the DTOs in a later minor |
| 2026-12-01 | 96. `Redacta.AspNetCore` 0.x references `Redacta.Hosting` only; the `Redacta.Image` reference arrives with the image endpoint at 1.0.0. Refines decision 69. (ADR-0025) | `Redacta.Image` publishes in Sprint 9, after the Sprint 7 text release, and a reference to an unpublished package fails restore (NU1101). | Publish `Redacta.Image` 0.x before Sprint 7 |
| 2026-12-01 | 97. When a newer ADR tightens a rule in an accepted ADR, the old rule keeps its text and gets a one-line pointer beside it: "(Refined: now MUST, see ADR-NNNN.)". Applied to ADR-0003 rule 1, ADR-0006 rules 6 and 8, and ADR-0016 rule 1. Extends decision 83. (Widened by decision 101.) (ADR-0003, ADR-0006, ADR-0016) | A reader of the old ADR must not follow the weaker rule. | A link in the Links section only; an "accepted, partly superseded" status |
| 2026-12-02 | 98. SkiaSharp stays (decision 77). The reason against ImageSharp is corrected: its Split License grants Apache-2.0 to open-source and transitive consumers, so it costs Redacta's users nothing today; it is excluded because it is revenue-gated and replaced Apache-2.0 at 3.0.0 (2023-03-01), so its terms can change again. (ADR-0013) | Decision 77's stated premise (a commercial-license cost to users) was false against the license text. | Switch to ImageSharp |
| 2026-12-02 | 99. A context word of two or more words (runs of letters or digits) matches when its words appear as consecutive words in the 5-word window; every word must be equal except the last, which in substring mode may be a prefix. One boost per finding. Refines decision 49; `PhraseContextAwareEnhancer` stays unported (decision 33). (Match rule made exact by decisions 102 and 103.) (ADR-0026) | 218 of 591 country and 5 of 42 generic context words contain whitespace, a hyphen or a slash and never matched a single word (corrected 2026-12-02). | Port `PhraseContextAwareEnhancer`; accept the gap on the deviation list |
| 2026-12-02 | 100. Every Spanish context word, ported or authored, gets a Redacta test showing it raises the score (TC-41). Decision 82 stands; its reason is corrected: upstream does not test its Spanish words. (ADR-0027) | The ES passport test accepts any score from 0.05 to 1.0, and nothing tests the Spanish credit-card, NIF or NIE context. | Author all Spanish words, as decision 5 had it |
| 2026-12-02 | 101. Decision 97's pointer applies to any rule a later ADR changes, not only a tightened one. Pointers added to ADR-0003 rules 6 and 7 (ADR-0025), ADR-0005 rules 2 and 3 (ADR-0026, ADR-0019), ADR-0008 rule 9 and ADR-0014 rule 5 (ADR-0020). (ADR-0003, ADR-0005, ADR-0008, ADR-0014) | A reader of the old rule must find the current one. | Tightening only, relying on the Links section |
| 2026-12-02 | 102. Between the parts of a multi-word context word, only whitespace or one hyphen or slash (with optional whitespace) may appear, as in upstream's phrase pattern; a comma or full stop prevents the match. The phrase is matched on the window's text, and a typographic apostrophe matches a straight one. Refines decision 99. (ADR-0026) | Upstream's own test expects "driving, licence" and "I was driving. Licence" to get no boost. | Any separator, as ADR-0005's word model allows, with two deviation entries |
| 2026-12-02 | 103. Context words are matched as written, not normalized by the window's word rule. Single words with `#` (`passport#`, `lic#`, `account#`, `rrn#`, `fin#`, `nric#`) never match a window word (reason corrected by decision 104); the three Thai words with combining marks never match and go on the deviation list. (ADR-0026) | Keeps score parity with upstream. | Normalize them, with deviation entries |
| 2026-12-02 | 104. Decision 103 stands, with its reason corrected: upstream matches single context words by substring against spaCy lemmas, so it may boost a glued form such as `Passport#123456789` that Redacta does not; those cases go on the deviation list. (ADR-0026) | The premise "as upstream" was not true for glued forms (inferred from spaCy's tokenizer, not run). | Substring search of the window text for these words |
| 2026-12-02 | 105. When 5,120 text elements contain no sentence end and no whitespace, `Redacta.Azure` cuts at a text-element boundary, as TC-28 says. (ADR-0011) | Long unbroken input, such as encoded data, is still analyzed. | Throw an error for unsplittable text |
| 2026-12-02 | 106. Redacta's third-party notices list only the packages it references directly; transitive packages, such as SkiaSharp's native assets, carry their own notices. (ADR-0016) | NuGet delivers those packages with their notices; a copied list would drift. | List Skia, FreeType and libpng too |
| 2026-12-02 | 107. Each package packs its Redacta dependencies with an explicit minimum-version property that names an already-published version, raised by the release checklist only when needed; a packaging test rejects a prerelease or unpublished minimum. (ADR-0029) | MinVer's computed version between tags is an unpublished prerelease, so a packed project reference could not be restored (ADR-0014 rule 2). | Tag a package and its dependents on the same commit |
| 2026-12-02 | 108. Package tags are `<PackageId>-v<SemVer>` (for example `Redacta.Hosting-v0.1.0`), and `MinVerTagPrefix` is `<PackageId>-v`. (ADR-0029) | `Redacta-v` does not match `Redacta.Hosting-v`, so each package reads only its own tags. | `<PackageId>/v<SemVer>` |
| 2026-12-02 | 109. `IRecognizer` and `IPiiAnalyzer` add `AnalyzeAsync`; pattern recognizers default to the synchronous path, and the Azure and AI recognizers implement only the async path. A synchronous analyze with a network recognizer registered throws `NotSupportedException`. (ADR-0028) | `IChatClient` and the Azure SDK are async; blocking cannot work in Blazor WASM and holds host threads. | Keep the interfaces synchronous and block |
| 2026-12-02 | 110. The `encrypt` operator writes URL-safe base64 with `=` padding, as Presidio's `urlsafe_b64encode` does, and `decrypt` accepts padded and unpadded input. | Output looks the same as Presidio's. | No padding |
| 2026-12-02 | 111. The hybrid client applies the threshold to local and remote findings, then deduplicates and applies the allow list, the same order as in-process analysis (DET-6). Corrects decision 55, which put deduplication first. (ADR-0009) | Upstream filters low scores before deduplication so recognizer-specific thresholds are not lost (`analyzer_engine.py:336-339`); the two paths must give the same result. | Deduplicate first, as decision 55 said |
| 2026-12-02 | 112. When a Spanish context word precedes a match that already scores 1.0, its TC-41 test asserts the word is reported as the supportive context word instead of a score rise. (ADR-0027) | A checksum-validated match cannot rise above 1.0. | None recorded |
| 2026-12-02 | 113. `CreditCardRecognizer` takes its English and Spanish context words from `default_recognizers.yaml:33-35`, as upstream does at run time, so the English word is `cc`, not the code constant's `cc ` with a trailing space. (ADR-0026) | Upstream's default registry loads the yaml context over the code constant. | The code constant's `cc ` |
| 2026-12-02 | 114. A recognizer finding outside `0 <= Start < End <= text.Length` makes the analyze call throw, naming the recognizer and entity type but not the text (DET-2). Recorded as a behavior deviation. | A bug in a custom or LLM recognizer surfaces at once. | Skip with a warning, as upstream does on its normalizer path |
| 2026-12-02 | 115. `POST /redacta/v1/image/redact` returns JSON: the redacted image as Base64, its format, and the covered regions (entity type, score, box). (TC-34) | One call gives the image and what was covered. | Image bytes only, with the image content type |
| 2026-12-02 | 116. `IDicomRedactor` requires a language, with no default, as text and image redaction do (decisions 48 and 74). (R47, IMG-7) | No silent language default anywhere. | Default to English |
| 2026-12-02 | 117. Package validation (TC-45) starts from each package's 1.0.0; 0.x previews are not checked. | SemVer allows breaking changes in 0.x. | Start from the first 0.x publish |
| 2026-12-02 | 118. `RedactaOptions.Entities` is the default entity list for a request that names none; a request's list overrides it, and every recognizer stays registered. (R35) | Matches upstream's per-call entities with a configurable default. | Filter which recognizers are registered |
| 2026-12-02 | 119. Deviation-list entries have a kind: `test` (an upstream test id; the stale check applies) or `behavior` (a deliberate difference with no failing upstream test; exempt from the stale check). (TC-38) | Behavior differences such as decisions 91 and 114 have no failing upstream test to tie to. | A separate list for behavior differences |
| 2026-12-02 | 120. The solution file is `Redacta.slnx`, not `Redacta.sln`. (CI and publishing) | `.slnx` is what `dotnet new sln` creates by default in the .NET 10 SDK and is simpler to read and merge. | `Redacta.sln` created with `--format sln` |

### Change Log

| Date | Change | Why |
|---|---|---|
| 2026-11-26 | Initial draft of the product half of the PRD from the 26 confirmed decisions and the upstream README and docs. | First version. |
| 2026-11-26 | Applied the user's answers S1 to S12, P1 to P9, D1 to D14 and A1 to A6. Added decisions 27 to 67, requirements R32 to R49, NFR-07 and NFR-08. Resolved markers, removed decided Q&A rows, and replaced calendar dates with relative weeks. | User answers to the open-input batch, all accepted. |
| 2026-11-26 | Applied the final batch F1 to F8 and the verified facts. Added decisions 68 to 75, requirements R50 to R52, and ADR citations in the Decision Log. Retired decision 66 (a pure cross-reference) and pointed its references to decision 65. Resolved all remaining markers (PM Epic, evidence of demand, personas, hash salt, Azure score, LLM contract, integration sample, Success Metrics, Open Issues). Spliced in Technical Considerations. | User answers to the final batch, all accepted. |
| 2026-11-26 | Added decisions 76 and 77 so ADR-0010 and ADR-0013 each have their own Decision Log entry instead of pointing at decision 14. | Traceability between ADRs and the Decision Log. |
| 2026-11-26 | Applied amendments C1, M2 and M7 as decisions 78 to 80: provider packages now reference `Redacta.Hosting` (package table, TC-1, TC-3, ADR index); image DTOs move to `Redacta` 1.1.0 (TC-34, Phase 3 row); the current-plus-previous contract rule is deferred until contract v2 (decision 57, R42, US-14, TC-53). US-25 role changed from "legal reviewer" to "OSS adopter". | User-approved amendments. |
| 2026-12-01 | Live fact check of every external claim: Azure PII batch size 5 (R13, US-12, TC-27, decision 18), 78 country files (Objectives, R4, US-03, Phase 1, Risks), OCR default switched to Document Intelligence Read (Overview, Scenario 3, R21, US-19, ADR index, Risks, Q&A, decisions 81 and 35), Spanish context source (R6, Feasibility, TC-41, decisions 82, 5 and 32), upstream facts (feasibility table, TC-25, TC-36, regex table), nuget.org wording, Open Issue 3 closed, decision 83. | Several claims did not match live sources (Microsoft Learn, NuGet, the pinned upstream SHA). |
| 2026-12-01 | Independent readiness review: decisions 84 to 87 (calendar dates in the Phasing table, public board, extractor resolves variables, `EsPassportRecognizer` on by default); decision 79 moved to its own ADR-0020; regex call-site breakdown, TC-24 status, TC-36 shapes and Spain YAML lines corrected. | Review found facts still wrong and a decision edited into accepted ADRs. |
| 2026-12-01 | Second independent review: decisions 88 to 91 and ADR-0021, ADR-0022; decision citations fixed (Features Out, parity metric, decisions 72, 73 and 86 no longer claim ADRs that do not record them); constraint 1 and the checklist reflect decision 84; SkiaSharp added to the notice lists; upstream cites for TC-7 and the pipeline corrected. | Review findings and owner answers. |
| 2026-12-01 | Decision 92: the Phasing table now shows sprints, weeks and dates from the backlog (Phase 4 is Sprint 8, 2027-03-15 to 2027-03-28). | The AI epic's sprint and the PRD's Phase 4 dates disagreed. |
| 2026-12-01 | Fourth independent review: decision 96 and ADR-0025; DDD dependency line fixed; Document Intelligence F0 note added to the backlog. | Review findings and owner answer. |
| 2026-12-01 | Fifth independent review: decision 97 and pointers in ADR-0003, ADR-0006 and ADR-0016; R43 and US-14 follow decision 96; decision 74 cites ADR-0018; DET-16 is MUST to match R32; IMG-4 rewritten from the pinned upstream code; Language document limits per feature (constraint 5, ADR-0011); TC-36 shape count; Presidio copyright quote and Vision migration link. | Review findings and owner answers. |
| 2026-12-02 | Sixth independent review: decision 98 corrects the ImageSharp reason (constraint 9, decision 77, ADR-0013); Decision Log entry count corrected in the checklist. | Review findings and owner answer. |
| 2026-12-02 | Seventh independent review: decisions 99 to 101 and ADR-0026, ADR-0027 (R5, Features Out, Feasibility table, TC-41); decision 86 examples corrected (TC-36); decision intro and entry count; package graph shows the 0.x exception. | Review findings and owner answers. |
| 2026-12-02 | Eighth independent review: decisions 102 and 103 (ADR-0026 match rules, R5, DDD DET-7.6 and DET-7.7); ADR-0014 rule 5 pointer added to decision 101; amendment notes in the decisions log; phrase count is 218. | Review findings and owner answers. |
| 2026-12-02 | Ninth independent review: decisions 104 to 106 (ADR-0026, ADR-0011, ADR-0016, TC-28, TC-47, DDD PRV-2.3 and DET-7.6/7.7); phrase details in R5, DET-7.6 and the backlog; "ported from Presidio" link and SHA in R28, US-25, TC-46; two DDD cites; ADR-0013 license wording. Owner accepted the docs as ready after these fixes. | Review findings and owner answers. |
| 2026-12-02 | Implementation steps written for all 73 stories exposed backlog gaps: decisions 107 to 113 and ADR-0028, ADR-0029 (R1, R18, TC-41, TC-44, DDD REM-3, ANO encrypt format, method table, DET-7.7). | Owner answers and review of the steps. |
| 2026-12-02 | Remaining conflicts from the implementation steps: decisions 114 to 119 (DET-2, TC-34, R47 and IMG-7, TC-45, R35, TC-38). | Owner answers. |
| 2026-12-01 | Decision 14 no longer cites ADR-0010 and ADR-0013; decisions 76 and 77 record them. | The new decision-to-ADR index check found the stale citation. |
| 2026-12-01 | Third independent review: decisions 93 to 95 and ADR-0023, ADR-0024; upstream disabled-recognizer count corrected to 70; cited upstream line ranges corrected. | Review findings and owner answers. |
| 2026-12-02 | Decision 120: the solution file is `Redacta.slnx` (CI and publishing section, Decision Log). | Owner decision. |
| 2026-12-02 | Readiness check fixes: DDD IMG-7 marks language-required as a deviation from upstream; country context-word counts corrected to 218 of 591 (PRD feasibility row, decision 99, ADR-0026); upload-blocking rule sourced; DEVOPS-FOUND-6 acceptance criterion now checks the email confirmation. | Readiness check findings. |
| 2026-12-02 | The `maroonedai` nuget.org organization now exists (profile `nuget.org/profiles/maroonedai`); context, TC-42 blocker, GTM channels, launch sequence, phase dependencies and decision 24 updated. Its email was confirmed the same day; the Trusted Publishing policy and prefix request remain in DEVOPS-FOUND-6. | The owner created the organization. |

---

## PRD Checklist

| # | Topic | Done |
|---|---|---|
| 1 | Title | Yes |
| 2 | Author | Yes |
| 3 | Decision Log | Yes (118 entries; number 66 retired) |
| 4 | Change Log | Yes |
| 5 | Overview | Yes |
| 6 | Success Metrics | Yes (deviation count has no target; time to first sample not measured) |
| 7 | Messaging (GTM Approach) | Yes |
| 8 | Timeline/Release Planning | Yes (weeks with dates from 2026-12-07, decision 84) |
| 9 | Personas | Yes (Personas 2 to 4 unvalidated) |
| 10 | User Scenarios | Yes |
| 11 | User Stories/Features/Requirements | Yes (all 8 packages covered) |
| 12 | Features In | Yes |
| 13 | Features Out | Yes |
| 14 | Design | Yes (N/A, no UI surface) |
| 15 | Open Issues | Yes |
| 16 | Q&A | Yes (anticipated, not collected) |
| 17 | Other Considerations | Yes (Technical Considerations) |

---

*Source: Product School — "Product Requirements Document (PRD) Template."*
