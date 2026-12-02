# Image text extraction via IOcrEngine, with Azure AI Vision Read by default and Azure Document Intelligence Read as opt-in

* Status: superseded by ADR-0018
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

Image redaction reads the text in an image (OCR), analyzes it, then covers PII bounding boxes. Upstream image-redactor supports Tesseract (`tesseract_ocr.py`, `pytesseract`) and Azure Document Intelligence (`document_intelligence_ocr.py`, `azure-ai-formrecognizer`). Redacta's inputs range from screenshots, photos and DICOM burned-in text to scanned forms and ID documents. Microsoft's OCR guidance splits these cases between two services: Azure AI Vision Read is synchronous and meant for general, non-document images such as photos and screenshots; Document Intelligence Read is asynchronous and meant for text-heavy scanned and digital documents. Which OCR engine or engines should Redacta ship?

## Decision Drivers

* No native installs for users to manage. Users create their own Azure resources.
* C# only.
* Good results on both general images and scanned documents, following Microsoft's guidance per input type.
* The MapRedacta image endpoint is a request/response call, so the default engine should answer synchronously.
* The engine should be replaceable later.

## Considered Options

* Both Azure engines behind `IOcrEngine`: Azure AI Vision Read (default) and Azure Document Intelligence Read (opt-in)
* Azure AI Vision Read only
* Azure Document Intelligence Read only (upstream offers it, but its default is Tesseract) (corrected 2026-12-01)
* Tesseract through a .NET wrapper

## Decision Outcome

Chosen option: "Both Azure engines behind `IOcrEngine`", because each Microsoft service fits one class of input, and the abstraction lets users pick per workload without code changes elsewhere.

Rules:

1. `Redacta.Image` MUST depend on `IOcrEngine`, not on a specific OCR SDK, for redaction logic.
2. `IOcrEngine` MUST be asynchronous, so the polling-based Document Intelligence engine fits behind it.
3. The default engine MUST be Azure AI Vision Read, built on `Azure.AI.Vision.ImageAnalysis` 1.0.0. It is used for screenshots, photos and DICOM burned-in text.
4. Azure Document Intelligence Read, built on `Azure.AI.DocumentIntelligence` 1.0.0, MUST be opt-in through a builder extension (for example `.UseDocumentIntelligenceOcr(...)`), for scanned forms and ID documents.
5. Both engines MUST ship in `Redacta.Image`. There is no separate OCR package (see ADR-0003).
6. PDF redaction MUST NOT be in v1. Input is PNG and JPEG only, even though Document Intelligence accepts PDF.
7. OCR from client apps MUST go through the host's MapRedacta image endpoint, `POST /redacta/v1/image/redact` (see ADR-0008). Azure credentials stay on the server.
8. Image redaction MUST require a language, as text analysis does. Upstream's default of `en` is not kept.

### Positive Consequences

* No Tesseract binaries or language data files to ship.
* Each input type gets the service Microsoft recommends for it.
* Document Intelligence keeps a behavioral reference to upstream's engine for document-style tests.
* Other engines can be added later without breaking changes.

### Negative Consequences

* Images leave the process for Azure, with the same residency and cost concerns as ADR-0002.
* Two SDKs, two engines and two integration-test setups to maintain. Estimated extra effort is about 3–4 days.
* Document Intelligence polls until the result is ready, so opting in adds latency to MapRedacta image calls.
* Vision Read differs from upstream's engines, so OCR results from ported image tests may not match. Those go on the deviation list (see ADR-0006).
* `Redacta.Image` pulls both Azure SDKs even for users who only need one engine.

## Pros and Cons of the Options

### Both engines behind IOcrEngine

* Good, because it covers both general images and documents with the recommended service.
* Good, because the synchronous default suits the request/response endpoint.
* Bad, because of two dependencies and roughly 3–4 extra days of work.

### Vision Read only

* Good, because it is one synchronous SDK and the least code.
* Bad, because text-heavy scanned documents fall outside the use case Microsoft recommends it for.

### Document Intelligence Read only

* Good, because upstream already supports it, which gives a reference for behavior.
* Bad, because every call is asynchronous with polling, which adds latency to screenshot and photo redaction where Vision Read fits better.

### Tesseract

* Good, because it works offline and is free.
* Bad, because it needs native binaries and language data on every platform, which is impractical in WASM and heavy in MAUI.

## Links

* Superseded by ADR-0018
* https://learn.microsoft.com/en-us/azure/ai-services/computer-vision/overview-ocr
* Related: ADR-0002, ADR-0003, ADR-0013
