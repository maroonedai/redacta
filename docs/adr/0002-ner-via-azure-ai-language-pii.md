# Named-entity recognition through Azure AI Language PII

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

Upstream Presidio finds entities like PERSON and LOCATION with an NLP engine (spaCy by default), and also ships an `AzureAILanguageRecognizer` (`predefined_recognizers/third_party/azure_ai_language.py`) built on `azure-ai-textanalytics`. Redacta is C# only, so spaCy is not available. Which engine should provide NER in v1?

## Decision Drivers

* C# only. No Python sidecar.
* English and Spanish text.
* One developer: we do not own, train or evaluate a model.
* Package size and feasibility for Blazor WASM and MAUI.
* No infrastructure run by the project. Users bring their own resources.

## Considered Options

* Azure AI Language PII (`Azure.AI.TextAnalytics`) in a separate `Redacta.Azure` package
* Local ONNX NER model (ONNX Runtime plus a transformer NER model)
* Python spaCy/Presidio sidecar called over HTTP
* LLM-based recognition only (any `IChatClient`)

## Decision Outcome

Chosen option: "Azure AI Language PII", because it covers English and Spanish with no model to ship or own, and upstream already treats it as a supported recognizer. Local NER stays possible later as another `IRecognizer`. An LLM recognizer ships as well, in `Redacta.AI`, but as an extra recognizer, not the main NER engine.

Rules:

1. `AzureLanguageRecognizer` MUST implement `IRecognizer` like any other recognizer. Core `Redacta` MUST NOT reference the Azure SDK.
2. `Redacta.Azure` MUST use the stable `Azure.AI.TextAnalytics` 5.3.0. It MUST NOT depend on `Azure.AI.Language.Text`, which is still prerelease (1.0.0-beta.4).
3. Authentication MUST support both Entra ID (`TokenCredential`) and an API key. Documentation SHOULD recommend Entra ID.
4. Client apps MUST NOT hold Azure credentials. They reach NER only through the host backend (see ADR-0008).
5. Integration tests against real Azure MUST run only as a manual `workflow_dispatch` workflow against the maintainers' own test resource, before each release. They MUST NOT run on pull requests.

### Positive Consequences

* No model files, tokenizer port or accuracy tuning in the repo.
* NER accuracy is checked by integration tests against real Azure on a small labeled sample we write. No external evaluation dataset is needed.

### Negative Consequences

* Text leaves the user's process for the user's own Azure resource. Data residency is the user's responsibility and must be documented.
* The user pays Azure per text record (billed per 1,000 characters).
* NER needs a network connection. It is not available offline or directly in client apps.
* Azure's category names and scores differ from Presidio's, so a mapping is needed (see ADR-0007).
* Request size limits mean long text must be chunked (see ADR-0011).
* Azure regressions are caught only at the pre-release manual run, not per pull request.

## Pros and Cons of the Options

### Azure AI Language PII

* Good, because it is a managed model that supports English and Spanish.
* Good, because upstream already offers it, so behavior is a known reference point.
* Bad, because of data egress, per-record cost and network dependency.

### Local ONNX NER

* Good, because it works offline, keeps data in-process and has no per-call cost.
* Bad, because model files are large, which is impractical to download in Blazor WASM. No model-size budget for client apps is set; it is deferred until local NER is reconsidered after v1.
* Bad, because we would need to port tokenization and choose, license, version and evaluate a model ourselves.
* Bad, because ONNX Runtime ships native binaries per platform, which complicates MAUI and AOT.

### Python spaCy sidecar

* Good, because it matches upstream NER most closely.
* Bad, because it breaks the C#-only constraint and needs infrastructure for users to run.

### LLM-only

* Good, because any provider works through `Microsoft.Extensions.AI`, including local Ollama.
* Bad, because spans and scores are not deterministic and cost and latency per call are higher. That suits an extra recognizer, not the default NER.

## Links

* https://learn.microsoft.com/en-us/azure/ai-services/language-service/personally-identifiable-information/overview
* Refined by ADR-0007, ADR-0011
