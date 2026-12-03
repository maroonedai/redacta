# DDD — Redacta

**Source of truth for scope:** the PRD. This document fixes the domain design, not the scope. Where it contradicts the PRD, the PRD wins.

*Never reference other documents by their working `.md` filename in the body. This DDD is delivered as a PDF and the reader does not have the sources. Reference them by title (e.g. "the PRD", "ADR-0017") instead.*

**Existing code:** there is no prior art. The Redacta repository is greenfield and contains no code, tables or integrations. Every model here is derived from the upstream Presidio source code (MIT; originally created by Microsoft, now community-governed under data-privacy-stack), cited as `path:lines` relative to the upstream repository root. The ported baseline is upstream commit `1d597a971e5a4c2945b73a0605f08f725d6e0378` (2026-11-24, presidio-analyzer 2.2.366).

"Decision N" refers to the register of 26 decisions confirmed by the user on 2026-11-26. Codes such as "S1", "D2", "A2" or "F1" refer to the follow-up answers the user confirmed the same day; the F-codes are decisions 68 to 75 in the PRD Decision Log.

---

## 0. Ubiquitous language (glossary)

| Term (.NET) | Definition | Rejected synonyms |
|---|---|---|
| **PII** | Data that identifies a person (name, SSN, card number, etc.). | PHI (only in the DICOM context), "sensitive data" |
| **Entity type** (`string`, e.g. `PERSON`, `CREDIT_CARD`, `US_SSN`) | Canonical name of a PII category. Always in Presidio naming (decision 11). | Category (Azure term), label (LLM term) |
| **Analyzer** (`IPiiAnalyzer`) | Detection entry point. Takes text and language and returns the findings. Equivalent to upstream `AnalyzerEngine`. | AnalyzerEngine, detector, scanner |
| **Recognizer** (`IRecognizer`) | Unit that detects one or more entity types in a language. Equivalent to `EntityRecognizer`. | Detector, rule |
| **Pattern recognizer** (`PatternRecognizer`) | Recognizer based on regex `Pattern`s (`[GeneratedRegex]`) and/or a deny list, with optional validation (checksum). | Regex recognizer |
| **Pattern** (`Pattern`) | Triple of name + regex + base score. | Rule, regex |
| **Deny list** | List of literal terms a recognizer detects as its entity type. | Blocklist |
| **Allow list** | List of terms (exact or regex) that are not reported even when they match. | Whitelist, exclusion list |
| **Finding** (`RecognizerResult`) | Entity type + span `[Start, End)` + score. | Match, detection |
| **Span** | Half-open range `[Start, End)` of offsets into the analyzed text. In .NET these are UTF-16 code units. | Range, position |
| **Score** | Confidence from 0 to 1 that the span is of the entity type. | Confidence (Azure), probability |
| **Score threshold** | Minimum score for a finding to be reported. Resolved in this order: per request, per recognizer and entity, recognizer default, analyzer default. | Min score, cutoff |
| **Context words** | Words associated with a recognizer that raise the score when they appear near the span. Spanish ones cover the generic and Spain recognizers: ported from upstream where upstream has them, written by Redacta for the rest (decisions 5 and 82, S6). | Keywords, hints |
| **Context enhancer** | Step that raises the score using context words inside a window of lowercased words. Replaces spaCy lemmas (decision 49, ADR-0005). | Lemma enhancer (upstream), booster |
| **Analysis explanation** (`AnalysisExplanation`) | Trace of why a finding was detected (recognizer, pattern, validation, context word). Returned only on request. | Decision process, debug info |
| **Registry** (`RecognizerRegistry`) | Set of available recognizers, filterable by language and entity type. | Catalog, recognizer store |
| **Country recognizer** | Recognizer tagged with a lowercase ISO 3166-1 alpha-2 code (`us`, `es`...). There are 18 countries (decision 10). Those for countries outside en/es are language-agnostic (S5). All are on by default; an app may opt into a subset via `options.Countries`. | Locale recognizer |
| **NER provider** | Remote, model-based recognizer: `AzureLanguageRecognizer` (Redacta.Azure) or `LlmRecognizer` (Redacta.AI). | Remote recognizer, ML recognizer |
| **Chunk** | Fragment of long text sent to Azure. At most 5,120 text elements, overlapping the next one by about 200 characters (decision 18). | Batch item, page |
| **Entity mapping** | Translation of an Azure category or LLM label to the canonical entity type (decision 11). | Category normalization |
| **Anonymizer** (`IAnonymizer`) | Applies operators to the spans of a text and returns anonymized text plus the operated items. Equivalent to `AnonymizerEngine`. | Text redactor, masker |
| **Deanonymizer** (`IDeanonymizer`) | Reverts reversible operators (`decrypt`) using the list of `OperatorResult`. Separate interface from `IAnonymizer` (D12). Equivalent to `DeanonymizeEngine`. Implemented in-process in `Redacta` and over HTTP by `Redacta.Client`, which calls `POST /redacta/v1/deanonymize` (F1). | Decrypt-all, restore |
| **Operator** (`Operator`) | Transformation of a span: `replace`, `mask`, `hash`, `encrypt`, `redact`, `keep` (anonymize) and `decrypt` (deanonymize). Users add custom operators by implementing their own `Operator` class (S1). | Anonymizer (upstream uses it as a synonym), transformer |
| **Operator configuration** (`OperatorConfig`) | Operator name + parameters, assigned per entity type, with a `DEFAULT` key. | Operator options |
| **Conflict resolution strategy** (`ConflictResolutionStrategy`) | Rule for resolving overlapping spans before operating: `MergeSimilarOrContained` (default) or `RemoveIntersections`. | Overlap policy |
| **Operator result** (`OperatorResult`) | Operated item: span in the output text, entity type, new text and operator. | Anonymized item |
| **Anonymizer result** (`AnonymizerResult`) | Output text + list of `OperatorResult` (D12). Equivalent to upstream `EngineResult`. | EngineResult |
| **OCR engine** (`IOcrEngine`) | Extracts words with bounding boxes from an image. Two implementations: Azure Document Intelligence Read (default) and Azure AI Vision Read (opt-in through the builder extension `UseVisionReadOcr`, retiring 2028-09-25) (S9, decision 81). | OCR, TesseractOCR (upstream) |
| **Bounding box** | Rectangle in pixels (`Left`, `Top`, `Width`, `Height`) of an OCR word. | Bbox, region |
| **Image finding** (`ImageRecognizerResult`) | Finding + bounding box. | Image match |
| **Image redaction** (`IImageRedactor`) | Painting solid-color rectangles over the PII bounding boxes on a copy of a PNG or JPEG image. | Blur, masking |
| **DICOM redaction** (`IDicomRedactor`) | Image redaction on the pixel data of a DICOM, with `contrast` or `background` fill and optional use of the metadata. | De-identification (broader scope) |
| **`AddRedacta`** | DI registration of the core services (Redacta.Hosting, decision 9). Returns the builder that provider extensions attach to. | UseRedacta |
| **Builder extension** (e.g. `AddAzureLanguage`) | Extension method shipped by a provider package on the builder returned by `AddRedacta()`, e.g. `services.AddRedacta().AddAzureLanguage(...)`. Registers that provider without Redacta.Hosting referencing it (D14). | Plugin, module |
| **`MapRedacta`** | Mounts the versioned endpoints in the user's backend, with authorization on by default: `POST /redacta/v1/analyze`, `/redacta/v1/anonymize`, `/redacta/v1/deanonymize` and `/redacta/v1/image/redact` (F1, F8). There is no DICOM endpoint. | Redacta server |
| **Contract version** | The `v1` segment of the route prefix `/redacta/v1/`. Additive changes only within a version (D11). | API version header |
| **Redacta client** | Typed `HttpClient` that implements `IPiiAnalyzer`, `IAnonymizer` and `IDeanonymizer` on the client, plus an image method. Runs regex locally and calls the server only for NER, image redaction, `encrypt` and `decrypt` (F1). | Proxy, remote SDK |

---

## 1. Subdomains

| Subdomain | Type | Why |
|---|---|---|
| PII detection (regex and checksum recognizers, orchestration, en/es context enhancer, thresholds, deduplication) | **Core** | This is where the value is: Presidio parity in pure .NET, AOT, also on the client (decisions 1, 12, 17). Holds the largest ported volume (88 recognizer files, 78 of them country-specific; 85 define a `PatternRecognizer`, the exceptions being the phone recognizers and `kr_frn_recognizer.py`) and the largest risk (Python `regex` semantics versus .NET). |
| Text anonymization (operators, conflict resolution, deanonymization) | **Supporting** | Required for the full use case, but a bounded algorithm (about 2.6k upstream lines including its `app.py`) with no differentiating advantage. |
| NER provider mapping (Azure categories and LLM labels to canonical entity types; chunking) | **Supporting** | The NER model is bought (Azure, IChatClient). What Redacta owns is the ACL: mapping (decision 11) and chunking (decision 18). |
| Image and DICOM redaction | **Supporting** | Composes detection + OCR + drawing. OCR (Azure AI Vision, Azure Document Intelligence), drawing (SkiaSharp) and DICOM (fo-dicom) are existing packages. |
| Remote access (endpoints + hybrid client) | **Supporting** | Enables WASM/MAUI without keys on the client (decision 16). Small own contract. |
| Composition and host integration (DI, options binding) | **Generic** | Solved with `Microsoft.Extensions.DependencyInjection`/`Options`, no own design. |
| NER, OCR, cryptography, image manipulation, phone number parsing, log redaction | **Generic (bought/BCL)** | Azure AI Language, Azure AI Vision, Azure Document Intelligence, `System.Security.Cryptography`, SkiaSharp, fo-dicom, libphonenumber-csharp (S4) and `Microsoft.Extensions.Compliance.Redaction` (decision 26, not built). |

---

## 2. Bounded contexts and context map

**Identified contexts**

| # | Context | Package(s) | Responsibility |
|---|---|---|---|
| BC1 | **Detection** | `Redacta` | Find findings in text: registry, regex and checksum recognizers, context enhancer, thresholds, allow list, deduplication. |
| BC2 | **Anonymization** | `Redacta` | Transform the spans of a text with operators, resolve conflicts and deanonymize. |
| BC3 | **NER providers** | `Redacta.Azure`, `Redacta.AI` | Adapt Azure AI Language PII and `IChatClient` to the `IRecognizer` contract: entity mapping, chunking and credentials. |
| BC4 | **Image redaction** | `Redacta.Image`, `Redacta.Image.Dicom` | OCR, alignment of spans to bounding boxes, and painting. DICOM is isolated so fo-dicom is not pulled in. |
| BC5 | **Remote access** | `Redacta.AspNetCore`, `Redacta.Client` | Expose detection, anonymization, deanonymization and image redaction over HTTP inside the user's backend, and consume it from WASM/MAUI with the same contract. |
| BC6 | **Hosting** | `Redacta.Hosting` | `AddRedacta(...)` and options binding. Composition only, no domain model of its own. |

**Context map**

![Context map](assets/diagrams/context-map.svg)

| Upstream | Downstream | Relationship |
|---|---|---|
| BC1 Detection | BC2 Anonymization | Shared Kernel (`RecognizerResult`, span, entity type, score; same `Redacta` package) |
| BC1 Detection | BC3 NER providers | Conformist: BC3 implements `IRecognizer` |
| Azure AI Language PII, `IChatClient` | BC3 NER providers | ACL |
| BC1 Detection | BC4 Image redaction | Customer-Supplier: BC4 consumes `IPiiAnalyzer` |
| Azure Document Intelligence Read (default), Azure AI Vision Read (opt-in), SkiaSharp, fo-dicom | BC4 Image redaction | ACL (`IOcrEngine` for both OCR engines) |
| BC1, BC2, BC4 | BC5 `Redacta.AspNetCore` | Open Host Service with a Published Language (versioned JSON) |
| BC5 `Redacta.AspNetCore` | BC5 `Redacta.Client` | Conformist to the Published Language |
| BC1 Detection | BC5 `Redacta.Client` | Shared Kernel: the client runs BC1 locally |
| BC3, BC4 | BC6 Hosting | Builder extensions on `AddRedacta` (e.g. `AddAzureLanguage`, `UseVisionReadOcr`) |
| BC6 Hosting | BC1, BC2 | Composition only, no model |

**Shared kernel**

- **BC1 and BC2:** `RecognizerResult` (entity type, span, score) and the span rules of §3.1 (DET-2). Upstream separates them: the anonymizer has its own `RecognizerResult`/`PIIEntity` and copies the input findings (`presidio-anonymizer/presidio_anonymizer/anonymizer_engine.py:308-320`, `presidio-anonymizer/presidio_anonymizer/entities/engine/pii_entity.py`). In Redacta both live in the same package (decision 14), so sharing the type removes a conversion with no cross-team coordination cost (there is a single maintainer, decision 8). BC2's input validation (ANO-9) is kept because the anonymizer also accepts hand-built or deserialized findings.
- **BC1 and BC5 Client:** the client references `Redacta` and runs the regex recognizers locally (decision 14). It shares code, not only a contract.
- **Out of v1 (S7):** the upstream text normalizer, which maps normalized offsets back to originals (`analyzer_engine.py:282-285, 353-355`), and `PhraseContextAwareEnhancer` (`analyzer_engine.py:146-148`) are not ported.

---

## 3. Tactical patterns per context

Redacta is a stateless library with no persistence. The "aggregates" are consistency boundaries **per invocation**: the object that validates its invariants on construction or on the call. There are no transactions or storage. Invariants carry stable numbering (DET-n, PRV-n, ANO-n, IMG-n, REM-n, HST-n) so tasks can cite them.

### 3.1. Context: Detection (BC1, `Redacta`)

**Aggregates**

| Aggregate (root) | Internal entities | Invariants it protects |
|---|---|---|
| `RecognizerRegistry` | `IRecognizer` (includes `PatternRecognizer`) | DET-9, DET-12, DET-15 |
| `PatternRecognizer` | `Pattern` (VO), deny list | DET-1, DET-3, DET-4, DET-10, DET-11, DET-13, DET-16 |
| Analysis (`IPiiAnalyzer.Analyze*`, transient per request) | collection of `RecognizerResult` | DET-2, DET-5, DET-6, DET-7, DET-8, DET-14 |

**Invariants**

1. **DET-1 (score).** Every `Score` MUST be in `[0, 1]`. `Pattern` rejects out-of-range scores (`presidio-analyzer/presidio_analyzer/pattern.py:34-39`). The bounds are `MIN_SCORE = 0` and `MAX_SCORE = 1.0` (`entity_recognizer.py:41-42`), and the enhancer caps at 1.0 (`context_aware_enhancers/lemma_context_aware_enhancer.py:164-166`). Upstream `RecognizerResult` does not validate (`recognizer_result.py:34-55`). Redacta SHOULD validate on construction, so an external provider cannot introduce invalid scores.
2. **DET-2 (span).** Every emitted finding MUST satisfy `0 <= Start < End <= text.Length` (`analyzer_engine.py:421-423`, `_has_valid_span`). A recognizer that returns a finding outside this range MUST make the analyze call throw an exception naming the recognizer and the entity type, never the text (decision 114). Upstream checks the span only on its normalizer path and there skips it with a warning (`analyzer_engine.py:403-416`), so this is a behavior deviation. Offsets MUST be .NET UTF-16 code units. Upstream uses Python code points, so on text with characters outside the BMP (e.g. emoji) the expected spans of ported tests differ. Each difference MUST go on the documented deviation list (decision 12).
3. **DET-3.** Empty matches MUST be discarded (`pattern_recognizer.py:230-232`).
4. **DET-4 (validation).** If `ValidateResult` returns `true`, the score MUST become 1.0; if it returns `false`, 0. If `InvalidateResult` returns `true`, it MUST become 0. Results with score 0 MUST NOT be emitted (`pattern_recognizer.py:257-268`).
5. **DET-5 (deduplication).** Findings with score 0 MUST be removed. A finding contained in another of the **same** entity type with an equal or higher score MUST be removed. Output MUST be ordered by score descending, then `Start` ascending, then length descending (`entity_recognizer.py:276-329`). Overlapping findings of different entity types MUST be kept; their conflict is resolved in BC2.
6. **DET-6 (threshold).** Precedence: request threshold, then the recognizer's threshold for the entity type, then the recognizer's `default`, then the analyzer default (default 0). The threshold MUST be applied **before** deduplication (`analyzer_engine.py:336-339, 486-546`).
7. **DET-7 (context).**
   1. Defaults MUST match upstream: factor +0.35, minimum 0.4 after the boost, ceiling 1.0, window of 5 words before and 0 after, substring matching (`lemma_context_aware_enhancer.py:35-42, 163-166`).
   2. A word in the window MUST be a maximal run of letters or digits, lowercased. There is no stop-word list (D3). This replaces spaCy lemmas (decision 49, ADR-0005).
   3. A finding already marked as enhanced by its recognizer MUST NOT receive a second boost (`lemma_context_aware_enhancer.py:143-148`).
   4. Recognizers without context words MUST be skipped (`:136-141`).
   5. Spanish context words MUST be supplied only for the generic recognizers and the Spain recognizers (decision 5, S6). Upstream's Spanish words (Spain recognizers, `CreditCardRecognizer`) are ported unchanged; Redacta writes the rest (decision 82, ADR-0019). Country recognizers outside en/es keep their upstream native context words (S5). Every Spanish context word MUST have a Redacta test (decision 100, ADR-0027).
   6. A context word with two or more parts, split at whitespace, hyphens and slashes, is a phrase. It MUST match the window's text with its parts in order, joined only by whitespace or one hyphen or slash, with optional whitespace around the hyphen or slash; it MUST start at a word boundary, end inside the window and not overlap the finding, and a typographic apostrophe MUST match a straight one. A comma or full stop between parts MUST prevent the match. The last part MAY be the start of a longer word in substring mode. A finding MUST be boosted at most once (decisions 99 and 102, ADR-0026).
   7. Context words MUST be matched as written, not normalized; a single word containing `#` or a Thai combining mark never matches a window word. Upstream may still boost a glued form such as `Passport#123456789` through spaCy substring matching, so such cases go on the deviation list (decisions 103 and 104, ADR-0026).
8. **DET-8 (allow list).** The allow list is applied after deduplication, in `exact` or `regex` mode. Any other mode MUST throw (`analyzer_engine.py:341-351, 548-603`).
9. **DET-9 (registry).** Supported languages in v1: `en` and `es` (decision 5).
   1. A request without a language, or with an unsupported language, MUST throw (`recognizer_registry/recognizer_registry.py:213-214, 258-259`; D2).
   2. If no recognizer matches the language and entities, the call MUST throw (`recognizer_registry.py:258-259`).
   3. A requested entity with no recognizer MUST throw (D2). This deviates from upstream, which logs a warning and marks the behavior deprecated (`recognizer_registry.py:240-249`), and MUST go on the deviation list.
10. **DET-10 (pattern recognizer).** MUST have an entity type and at least one pattern or a deny list (`pattern_recognizer.py:63-70`). Each regex MUST compile (`pattern.py:26-32`). The deny list becomes an escaped whole-word regex (`pattern_recognizer.py:121-134`).
11. **DET-11 (timeout).** Each pattern MUST run with a match timeout. Built-in `[GeneratedRegex]` patterns MUST use a fixed 1 s timeout set at compile time; the options timeout (default 1 s) MUST apply only to user-supplied patterns (F3, which amends D4). A pattern that exceeds the timeout MUST be skipped with a warning, without aborting the analysis (`pattern_recognizer.py:21, 272-278`; upstream defaults to 60 s).
12. **DET-12 (country).** The country code MUST be lowercase with no whitespace (upstream strips and lowercases the value instead of rejecting other forms). A per-instance value that contradicts the class value MUST throw (`entity_recognizer.py:95-144`).
13. **DET-13 (flags).** Default `DOTALL | MULTILINE | IGNORECASE` (`pattern_recognizer.py:59`), which in .NET is `Singleline | Multiline | IgnoreCase`, plus `CultureInvariant` on every built-in pattern (decision 89, ADR-0022). Any Python/.NET regex semantic difference MUST be resolved by span parity or go on the deviation list (decision 12).
14. **DET-14.** `AnalysisExplanation` MUST be omitted from the output unless requested (`analyzer_engine.py:357-358`).
15. **DET-15 (language-agnostic country recognizers).** Country recognizers for countries outside en/es (de, it, ko, pl, sv, fi, th, tr...) MUST be registered as language-agnostic and MUST run for any supported requested language (S5). All country recognizers MUST be enabled by default; `options.Countries` MUST restrict the set to the listed countries when given (D5).
16. **DET-16 (phone and email).** The phone recognizer MUST use libphonenumber-csharp, subject to a Phase 1 AOT and WASM-size spike; if the spike fails, the gap MUST go on the deviation list (S4). The email recognizer MUST be regex-only, without Public Suffix List validation, recorded on the deviation list (S4).

**Entities and value objects**

| Name | Type | Key attributes | Equality by |
|---|---|---|---|
| `IRecognizer` / `PatternRecognizer` | Entity | `Id`, `Name`, `SupportedEntities`, `SupportedLanguage`, `Context`, `CountryCode`, `ScoreThresholds` | identity (`Id`; upstream is `name + id(self)`, `entity_recognizer.py:68`) |
| `RecognizerResult` | Value Object | `EntityType`, `Start`, `End`, `Score`, `AnalysisExplanation?`, metadata (recognizer name and id) | value: `EntityType` + `Start` + `End` + `Score` (`recognizer_result.py:145-164`); explanation and metadata excluded |
| `Pattern` | Value Object | `Name`, `Regex`, `Score` | value |
| `AnalysisExplanation` | Value Object | recognizer, pattern, original and enhanced score, context word, validation result | value |
| `ScoreThresholds` | Value Object | `default` + map per entity type | value |

**Explicit behavior, not setters**

| Domain method | In which aggregate | Invariant it applies |
|---|---|---|
| `RecognizerRegistry.Add(IRecognizer)` / `Remove(name, language?)` | `RecognizerRegistry` | DET-12, DET-15 |
| `RecognizerRegistry.GetRecognizers(language, entities?, adHoc?)` | `RecognizerRegistry` | DET-9, DET-15 |
| `PatternRecognizer.Analyze(text, entities)` | `PatternRecognizer` | DET-3, DET-4, DET-10, DET-11, DET-13 |
| `PatternRecognizer.ValidateResult` / `InvalidateResult` (overridden by checksum recognizers) | `PatternRecognizer` | DET-4 |
| `RecognizerResult.Intersects` / `ContainedIn` / `Contains` / `EqualIndices` / `HasConflict` | `RecognizerResult` | DET-5, ANO-3 (`recognizer_result.py:93-132, 175-188`) |
| `IPiiAnalyzer.Analyze(text, language, options)` | Analysis | DET-2, DET-5 to DET-8, DET-14 |
| `IPiiAnalyzer.AnalyzeAsync(text, language, options, cancellationToken)` / `IRecognizer.AnalyzeAsync` | Analysis | Same pipeline as `Analyze`; network recognizers implement only this path, and a synchronous call with one registered throws `NotSupportedException` (decision 109, ADR-0028) |

**Repositories:** not applicable. There is no persistence. The registry lives in memory. Recognizers are configured in code and through options (countries, entities). There is no YAML or reflection-based loading (D5); upstream YAML loading (`recognizer_registry.py:362`) is not ported.

**Domain services**

| Service | Operation | Aggregates/contexts involved |
|---|---|---|
| Context enhancer | Raise scores with context words (DET-7) | `RecognizerResult`, `IRecognizer` |
| Deduplicator (`RemoveDuplicates`) | DET-5 | `RecognizerResult` |
| Threshold filter | DET-6 | `RecognizerResult`, `IRecognizer.ScoreThresholds` |
| Allow list filter | DET-8 | `RecognizerResult` |

**Application services**

| Use case | Application service | Transaction boundary |
|---|---|---|
| Analyze text | `IPiiAnalyzer` | One invocation, no shared mutable state. Upstream order: select recognizers, analyze, enhance with context, apply threshold, deduplicate, apply allow list, strip explanation (`analyzer_engine.py:268-360`). |
| List supported entities and recognizers | `IPiiAnalyzer` | Registry read (`analyzer_engine.py:168-201`). |

### 3.2. Context: Anonymization (BC2, `Redacta`)

Anonymization is held to the same parity bar as detection: 100% on the ported upstream tests, or an entry on the deviation list (A2).

**Aggregates**

| Aggregate (root) | Internal entities | Invariants it protects |
|---|---|---|
| Anonymization (`IAnonymizer.Anonymize`, transient per request) | `RecognizerResult` (input), `OperatorConfig` per entity type | ANO-1 to ANO-13 |
| Deanonymization (`IDeanonymizer.Deanonymize`, transient per request) | `OperatorResult` (input) | ANO-7, ANO-8, ANO-12, ANO-14 |

**Invariants**

1. **ANO-1.** Input findings MUST NOT be mutated (`anonymizer_engine.py:87-89, 308-320`).
2. **ANO-2.** Intersecting findings of the **same** entity type MUST be merged into one: union of spans and maximum score (`anonymizer_engine.py:185-219`).
3. **ANO-3.** A finding contained in another MUST be discarded. Among findings with equal indices the highest score survives; on a tie, the last one (`anonymizer_engine.py:221-271`; `entities/engine/recognizer_result.py:93-125`).
4. **ANO-4 (strategy).** With `MergeSimilarOrContained` (default) only ANO-2 and ANO-3 apply. With `RemoveIntersections`, the lower-score finding is additionally trimmed outside the higher-score one; on a tie, the one that starts first keeps the overlap, and spans left empty are discarded (`anonymizer_engine.py:153-183`; `entities/conflict_resolution_strategy.py:11-22`). The upstream docstring mentions `NONE`, but the enum defines only two values. Redacta ports those two and MUST NOT add a `None` strategy (D12).
5. **ANO-5.** By default, consecutive findings of the same entity type separated only by one or more ASCII space characters (U+0020), optionally followed by one trailing newline, MUST be merged, as upstream does: `re.search(r"^( )+$", gap)` also matches before a final `\n` (`anonymizer_engine.py:273-290`, test at `:285`). .NET `$` without `Multiline` has the same end rule, so the pattern ports as is; tabs never merge (decision 90).
6. **ANO-6.** An entity type with no `OperatorConfig` MUST use `DEFAULT`, and if there is no `DEFAULT`, `replace` (`anonymizer_engine.py:16, 297-306`; `core/engine_base.py:110-122`).
7. **ANO-7.** Operators MUST be applied from end to start. `OperatorResult` offsets MUST be expressed against the **output** text (`core/engine_base.py:43-82`; `entities/engine/result/engine_result.py:35-40`).
8. **ANO-8.** Each operator's parameters MUST be validated before operating, on a copy (`core/engine_base.py:99-106`).
9. **ANO-9.** Input spans: `Start >= 0`, `End >= 0` and `Start <= End`; otherwise a parameter error (`entities/engine/pii_entity.py:53-61`). Upstream allows `Start == End` here, unlike DET-2.
10. **ANO-10 (mask).** `masking_char` MUST be exactly one character (stricter than upstream, which rejects only longer values at `operators/mask.py:48`), `chars_to_mask` an integer and `from_end` a boolean. `min(len, chars_to_mask)` characters are masked, or 0 if `chars_to_mask <= 0` (`operators/mask.py:46-74`).
11. **ANO-11 (hash).** `sha256` (default) or `sha512`. If a salt is given, it MUST be at least 16 bytes. Without a salt, a random 32-byte salt is generated per entity, so the same value produces different hashes (`operators/hash.py:32-63`).
12. **ANO-12 (encrypt/decrypt).**
    1. `encrypt` and `decrypt` MUST use AES-GCM (authenticated encryption); AES-CBC MUST NOT be used (S2, ADR-0017). This deliberately departs from upstream, which uses AES-CBC with PKCS7 and no MAC (`aes_cipher.py:11-30`). Python compatibility is not required (decision 13).
    2. The key MUST be 128, 192 or 256 bits (`operators/encrypt.py:38-50`; `operators/aes_cipher.py:49-57`).
    3. `decrypt` MUST throw when authentication of the ciphertext fails.
    4. The encrypted value MUST be `Base64Url(nonce[12] ‖ ciphertext ‖ tag[16])`, padded with `=` as Presidio\'s `urlsafe_b64encode` output is, and decrypt MUST accept padded and unpadded input (decision 110), with a fresh random nonce per encryption (ADR-0017, F4).
    5. AES is not available in Blazor WASM (`System.Security.Cryptography` throws `PlatformNotSupportedException`), so `encrypt` and `decrypt` called from WASM MUST run on the server (see REM-10).
    6. Keys MUST be raw 128-, 192- or 256-bit byte values, stored Base64-encoded in configuration. There MUST NOT be a string-to-key conversion or KDF; upstream's string key as raw UTF-8 bytes (`operators/encrypt.py:24-25`) is not ported (F4).
13. **ANO-13 (catalog).** v1 operators: `replace`, `mask`, `hash`, `encrypt`, `redact`, `keep` (anonymize) and `decrypt` (deanonymize) (decision 27, S1). Custom behavior MUST be added by implementing a user `Operator` class; there is no lambda-based `custom` operator. `surrogate_ahds` is out of v1 (S1).
14. **ANO-14.** Deanonymization only accepts deanonymize-type operators and operates on the `OperatorResult` items returned by anonymization (`deanonymize_engine.py:16-30`; `operators/operators_factory.py:116-137`).

**Entities and value objects**

| Name | Type | Key attributes | Equality by |
|---|---|---|---|
| `Operator` (implementations) | Stateless entity (strategy) | `OperatorName`, `OperatorType` (Anonymize or Deanonymize) | identity (unique name in the catalog) |
| `OperatorConfig` | Value Object | `OperatorName`, `Params` | value |
| `OperatorResult` | Value Object | `Start`, `End`, `EntityType`, `Text`, `Operator`, `Score?` | value |
| `AnonymizerResult` | Value Object | `Text`, `Items` | value (`engine_result.py:54-61`) |
| `ConflictResolutionStrategy` | Value Object (enum) | `MergeSimilarOrContained`, `RemoveIntersections` | value |

**Explicit behavior, not setters**

| Domain method | In which aggregate | Invariant it applies |
|---|---|---|
| `IAnonymizer.Anonymize(text, results, operators, strategy)` | Anonymization | ANO-1 to ANO-13 |
| `Operator.Validate(params)` / `Operate(text, params)` | Operator | ANO-8, ANO-10 to ANO-12 |
| `IDeanonymizer.Deanonymize(text, items, operators)` | Deanonymization | ANO-7, ANO-12, ANO-14 |

**Repositories:** not applicable. Redacta does not manage keys. In-process callers supply keys and salts in `OperatorConfig` per request; over HTTP the encryption key comes only from server configuration (REM-10).

**Domain services**

| Service | Operation | Aggregates/contexts involved |
|---|---|---|
| Conflict resolver | ANO-2 to ANO-5 | `RecognizerResult` (shared kernel with BC1) |
| Replacement text builder | ANO-7 (`core/text_replace_builder.py`) | `OperatorResult` |
| Operator catalog | Resolve a name to an operator by type (`operators/operators_factory.py`) | `Operator` |

**Application services**

| Use case | Application service | Transaction boundary |
|---|---|---|
| Anonymize text | `IAnonymizer` | One pure invocation |
| Deanonymize | `IDeanonymizer` | One pure invocation |

### 3.3. Context: NER providers (BC3, `Redacta.Azure`, `Redacta.AI`)

**Aggregates**

| Aggregate (root) | Internal entities | Invariants it protects |
|---|---|---|
| `AzureLanguageRecognizer` | Chunk plan (transient) | PRV-1, PRV-2, PRV-3, PRV-5 |
| `LlmRecognizer` | (none) | PRV-1, PRV-4, PRV-5 |

**Invariants**

1. **PRV-1 (mapping).** Every Azure category or LLM label MUST be translated to the canonical Presidio entity type before leaving the context (decision 11). Upstream uppercases the category (`predefined_recognizers/third_party/azure_ai_language.py:139`) and drops categories outside the SDK enum (`:140-145`), so `USSocialSecurityNumber` yields `USSOCIALSECURITYNUMBER` rather than `US_SSN`. Redacta deliberately departs from upstream here.
   1. Confirmed rows: `Address` to `LOCATION`, `Organization` to `ORGANIZATION`, `USUKPassportNumber` to `US_PASSPORT` (D6).
   2. An Azure category with no mapping MUST pass through uppercased, so no PII is lost (D6).
   3. The full Azure category table is the one in the PRD Technical Considerations (TC-24), which is canonical; this model does not repeat it.
   4. An LLM label with no mapping MUST pass through uppercased, as for Azure (F5). Redacta does not consolidate unknown labels into `GENERIC_PII_ENTITY` as upstream `LMRecognizer` does (`lm_recognizer.py:136-146`).
2. **PRV-2 (chunking, decision 18).**
   1. Each chunk MUST be at most 5,120 text elements (`StringInfo.LengthInTextElements`).
   2. Each call MUST carry at most 5 documents (the Azure PII limit).
   3. Cuts MUST fall on sentence boundaries, then whitespace, with about 200 characters of overlap; only when 5,120 text elements contain neither MAY a cut fall on any text-element boundary (TC-28, decision 105). A cut MUST NOT split a grapheme cluster or a surrogate pair.
   4. Each returned offset MUST be shifted by the UTF-16 start offset of its chunk within the original text.
   5. Overlapping findings of the same entity type from adjacent chunks MUST be merged into the union span, keeping the higher score (D7). An entity cut at a chunk edge is therefore merged with its complete match from the overlapping chunk.
   6. After remapping, each finding MUST satisfy DET-2 against the original text.
   7. The limits are constants, not configuration.
   8. Calls use the synchronous Azure AI Language API through `Azure.AI.TextAnalytics` 5.3.0; the asynchronous API was rejected on polling latency and complexity (A6).
   9. Azure offsets are already UTF-16 code units: the SDK defaults `StringIndexType` to `Utf16CodeUnit` (`Constants.cs:10`), so remapping needs no unit conversion.
3. **PRV-3 (errors).** Upstream silently drops documents that return an error (`azure_ai_language.py:135`), which would leave PII undetected. In Redacta, any chunk or document error MUST make the whole analyze call throw (D8).
4. **PRV-4 (LLM, F5).**
   1. The model MUST be asked for structured JSON, one object per finding: `{entity_type, text, start, end, score}`.
   2. Offsets returned by the model are untrusted. A finding MUST be kept at `[start, end)` only if `text[start..end]` equals its `text`; otherwise it MUST be placed at the first exact occurrence of `text` in the input; otherwise it MUST be dropped.
   3. Findings MUST be filtered by the requested entities and by a minimum score of 0.5 (`lm_recognizer.py:38, 128-157`).
   4. A reply that cannot be parsed MUST throw; it MUST NOT yield an empty result.
   5. Empty text returns an empty list (`lm_recognizer.py:98-100`). At least one supported entity is required (`:49-52`).
5. **PRV-5 (credentials).** `TokenCredential` (recommended) or an API key are accepted (ADR-0002). Credentials MUST NOT reach a client package (decision 16).

**Entities and value objects**

| Name | Type | Key attributes | Equality by |
|---|---|---|---|
| `AzureLanguageRecognizer` | Entity (`IRecognizer`) | endpoint, credential, language, supported entities | identity |
| `LlmRecognizer` | Entity (`IRecognizer`) | `IChatClient`, entities, minimum score | identity |
| Chunk | Value Object | `Text`, `OriginalStart` (UTF-16) | value |
| Entity mapping | Value Object (constant table) | external category and canonical entity type | value |

**Explicit behavior, not setters**

| Domain method | In which aggregate | Invariant it applies |
|---|---|---|
| `AzureLanguageRecognizer.Analyze(text, entities)` | `AzureLanguageRecognizer` | PRV-1 to PRV-3, DET-2 |
| `LlmRecognizer.Analyze(text, entities)` | `LlmRecognizer` | PRV-1, PRV-4, DET-2 |

**Repositories:** not applicable.

**Domain services**

| Service | Operation | Aggregates/contexts involved |
|---|---|---|
| Chunker | Split, batch, remap and merge (PRV-2) | BC3, BC1 `RecognizerResult` |
| Category translator | PRV-1 | BC3 and BC1 |

**Application services:** none of its own. The recognizers are invoked from `IPiiAnalyzer` (BC1).

### 3.4. Context: Image redaction (BC4, `Redacta.Image`, `Redacta.Image.Dicom`)

OCR pre-processing (upstream OpenCV filters) and PDF redaction are out of v1 (S8, S9).

**Aggregates**

| Aggregate (root) | Internal entities | Invariants it protects |
|---|---|---|
| Image redaction (`IImageRedactor`, transient per request) | OCR words, `ImageRecognizerResult` | IMG-1 to IMG-6, IMG-8, IMG-9 |
| DICOM redaction (`IDicomRedactor`, transient per request) | Copied DICOM dataset, bounding boxes | IMG-1, IMG-4, IMG-7, IMG-9 |

**Invariants**

1. **IMG-1.** The input image or dataset MUST NOT be mutated: work happens on a copy (`presidio-image-redactor/presidio_image_redactor/image_redactor_engine.py:52`; `dicom_image_redactor_engine.py:69`).
2. **IMG-2.** Empty or whitespace-only OCR words MUST be discarded before analysis (`image_analyzer_engine.py:111-130`). The upstream OCR threshold is on the Tesseract scale, -1 to 100 (`:86-109`). In Redacta the OCR confidence threshold MUST be on a 0 to 1 scale for both `IOcrEngine` implementations, and there is no default confidence filter.
3. **IMG-3.** The analyzed text MUST be the OCR words joined by a single space (`ocr.py:18-30`). Each finding is assigned to words by position: upstream boxes the first word whose character range intersects the span and whose text contains, or is contained in, the finding's text (`image_analyzer_engine.py:167-169`), then every following word up to the span's end by position only (`:194-216`). Azure Vision Read and Document Intelligence return a polygon per word; it MUST be converted to an axis-aligned bounding box from the minimum and maximum of its points.
4. **IMG-4.** Bounding boxes MUST be in the original image's coordinates. If the image was resized before OCR, boxes MUST be scaled back with width and height at least 1; upstream does this in `_scale_bbox_results` (`image_analyzer_engine.py:226-250`) only when a preprocessor reports a `scale_factor` (`:61-64`), and v1 has no preprocessor (decision 34). If padding was added before OCR (DICOM, IMG-7), it MUST be removed without going below 0 (`bbox.py:61-100`, called at `dicom_image_redactor_engine.py:96`). Upstream's `ImageAnalyzerEngine._remove_bbox_padding` (`:253`) is never called.
5. **IMG-5.** Allow-list words MUST NOT receive a bounding box (`image_analyzer_engine.py:174, 201`).
6. **IMG-6 (language).** Image redaction MUST require a language, as DET-9 does for text: a missing or unsupported language MUST throw (F7). This departs from upstream, which defaults to `en` when no language is given (`image_analyzer_engine.py:73-75`).
7. **IMG-7 (DICOM).** Ports upstream behavior (S11): redacts burned-in text on the pixel data. A language MUST be given, with no default, as for text and image redaction (decisions 48, 74 and 116). This deviates from upstream, which falls back to `"en"` when no language is passed (`presidio-image-redactor/presidio_image_redactor/image_analyzer_engine.py:73-75`) (corrected 2026-12-02). Input MUST have pixel data. Fill is `contrast` or `background`, with padding 25 and crop ratio 0.75 by default. Optionally, text that also appears in the metadata is used to assist detection (`dicom_image_redactor_engine.py:26-99`). Input and output are streams or `DicomFile` objects only; there are no file-path or directory helpers (S11).
8. **IMG-8 (formats).** Input MUST be PNG or JPEG; output MUST be in the same format as the input. Fill is a solid color (S10).
9. **IMG-9 (OCR engine).** Both OCR engines sit behind `IOcrEngine` (S9).
   1. Azure Document Intelligence Read (`Azure.AI.DocumentIntelligence` 1.0.0) MUST be the default: asynchronous with polling, for photos, screenshots, DICOM burned-in text, scanned forms and IDs (decision 81, ADR-0018).
   2. Azure AI Vision Read (`Azure.AI.Vision.ImageAnalysis` 1.0.0) is opt-in, e.g. `.UseVisionReadOcr(...)`; it is synchronous and retires on 2028-09-25.

**Entities and value objects**

| Name | Type | Key attributes | Equality by |
|---|---|---|---|
| `IOcrEngine` (Vision Read, Document Intelligence Read) | Entity (adapter) | endpoint, credential | identity |
| OCR word | Value Object | `Text`, bounding box, `Confidence` | value |
| Bounding box | Value Object | `Left`, `Top`, `Width`, `Height` | value |
| `ImageRecognizerResult` | Value Object | `RecognizerResult` + bounding box | value (`entities/image_recognizer_result.py:35-48`) |
| Fill | Value Object | solid color (RGB or gray) or DICOM mode | value |

**Explicit behavior, not setters**

| Domain method | In which aggregate | Invariant it applies |
|---|---|---|
| `Analyze(image, options)` returns the PII bounding boxes | Image redaction | IMG-2 to IMG-6, IMG-9 |
| `Redact(image, fill, options)` / `RedactAndReturnBoxes(...)` | Image redaction | IMG-1, IMG-4, IMG-8 |
| `RedactDicom(dataset, fill, padding, cropRatio, useMetadata)` | DICOM redaction | IMG-1, IMG-7 |

**Repositories:** not applicable. Upstream file I/O (`redact_from_file`/`redact_from_directory`) is not ported (IMG-7).

**Domain services**

| Service | Operation | Aggregates/contexts involved |
|---|---|---|
| Span to bounding box aligner | IMG-3 | BC4 with BC1 `RecognizerResult` |
| Painter (SkiaSharp) | Fill rectangles | BC4 |

**Application services**

| Use case | Application service | Transaction boundary |
|---|---|---|
| Redact image | `IImageRedactor` | One invocation: OCR, `IPiiAnalyzer`, alignment and painting |
| Redact DICOM | `IDicomRedactor` | One invocation |

### 3.5. Context: Remote access (BC5, `Redacta.AspNetCore`, `Redacta.Client`)

**Aggregates:** no model of its own. This context exposes BC1, BC2 and BC4 as an Open Host Service and defines DTOs (Published Language).

**Invariants**

1. **REM-1.** `MapRedacta()` MUST call `RequireAuthorization()` by default. Anonymous access is only possible with an explicit `AllowAnonymous()` from the host (decision 76, ADR-0010). Reason: the endpoints receive raw PII and, without authentication, become an open proxy billed to the host's Azure.
2. **REM-2.** The client MUST NOT contain or receive Azure keys (decision 16).
3. **REM-3 (hybrid).** The client MUST run the regex recognizers locally and call the server only for NER entities (decision 55, ADR-0009). For client calls, the server MUST run only the remote recognizers. The client MUST merge local and remote findings, apply the threshold (DET-6), then deduplicate them (DET-5) and apply the allow list (DET-8), the same order as in-process analysis (decision 111) (D9). The NER entity list the client routes to the server is a static list shipped in the client per contract version (D11).
4. **REM-4.** Serialization MUST use `System.Text.Json` with source generation (ADR-0003 rule 3, ADR-0009 rule 5) and be AOT and trimming safe (decision 17).
5. **REM-5.** Contract offsets MUST be UTF-16 (DET-2), so a .NET client and server agree without conversion.
6. **REM-6 (versioning).** Routes MUST be versioned under `/redacta/v1/...`. Changes within a version MUST be additive only. From contract v2 onward, the server MUST serve the current and the previous contract version (D11); deferred while only v1 exists (PRD decision 80). Version 1 has exactly four routes: `POST /redacta/v1/analyze`, `POST /redacta/v1/anonymize`, `POST /redacta/v1/deanonymize` (F1) and `POST /redacta/v1/image/redact` (F8). There MUST NOT be a DICOM endpoint (F8).
7. **REM-7 (images).** Image requests MUST use `multipart/form-data` (D11) and follow IMG-8.
8. **REM-8 (limits).** Default request limits MUST be 1 MB for text and 10 MB for images, configurable by the host (D11). Rate limiting is left to the host.
9. **REM-9 (no user regex).** HTTP endpoints MUST NOT accept user-supplied regex, to prevent ReDoS (D11). This covers ad-hoc pattern recognizers and the `regex` allow-list mode on the wire.
10. **REM-10 (encryption key).** The encryption key for `/anonymize` MUST come only from server configuration; the endpoint MUST NOT accept a key from the request (S3). Because AES is unavailable in WASM (ANO-12), the client MUST delegate `encrypt` and `decrypt` to the server. `Redacta.Client` MUST implement `IDeanonymizer` by calling `POST /redacta/v1/deanonymize`, and the server MUST decrypt with its configured key; the deanonymize request MUST NOT accept a key either (F1).
11. **REM-11 (unreachable server).** If the client cannot reach the server, the call MUST throw; the client MUST NOT return partial local-only results (D10).

**Entities and value objects:** request and response DTOs per endpoint only (Value Objects).

**Behavior, repositories and domain services:** not applicable.

**Application services**

| Use case | Application service | Transaction boundary |
|---|---|---|
| `POST /redacta/v1/analyze` | Endpoint delegating to `IPiiAnalyzer` | One HTTP request |
| `POST /redacta/v1/anonymize` | Endpoint delegating to `IAnonymizer` | One HTTP request |
| `POST /redacta/v1/deanonymize` | Endpoint delegating to `IDeanonymizer` | One HTTP request |
| `POST /redacta/v1/image/redact` | Endpoint delegating to `IImageRedactor` | One HTTP request |
| Analyze, anonymize, deanonymize or redact an image from WASM/MAUI | `Redacta.Client` (implements `IPiiAnalyzer`, `IAnonymizer` and `IDeanonymizer`, plus an image method) | Local execution plus at most one request per call |

### 3.6. Context: Hosting (BC6, `Redacta.Hosting`)

Generic context, with no aggregates, entities, repositories or domain services.

1. **HST-1.** `services.AddRedacta(...)` is the single DI entry point (decision 9).
2. **HST-2.** Options binding MUST be AOT and trimming safe (decision 17), using the `Microsoft.Extensions.Configuration.Binder` source generator.
3. **HST-3 (builder extensions).** Each optional provider package (`Redacta.Azure`, `Redacta.AI`, `Redacta.Image`, `Redacta.Image.Dicom`) MUST ship its own extension method on the builder returned by `AddRedacta()`, e.g. `services.AddRedacta().AddAzureLanguage(...)`. `Redacta.Hosting` MUST NOT reference any provider package (D14).

---

## 4. Domain events

**None.** Redacta is a stateless library. Each operation is a pure function over its input: text, findings and images go in; findings, anonymized text and images come out. No business state is persisted or changed between calls. Upstream has no events either: `AppTracer` is diagnostic tracing (`analyzer_engine.py:292-295, 330-334`), not domain facts. Inventing events would add infrastructure with no consumer.

| Event | Raised by | Consumed by | Payload |
|---|---|---|---|
| Not applicable | | | |

**Telemetry rule (D13).** Diagnostics are emitted through `ILogger` and `ActivitySource`, not as domain events.

1. **TEL-1.** Logs, activity tags and activity events MUST NOT contain the analyzed text or any detected value. Log redaction of host data is delegated to `Microsoft.Extensions.Compliance.Redaction` (decision 26).

---

## 5. Layered architecture

| Layer | Responsibility | Packages | Depends on |
|---|---|---|---|
| Domain | `RecognizerResult`, `Pattern`, regex and checksum recognizers, registry, deduplication, context enhancer, operators, conflict resolution | `Redacta` | The BCL (`System.Text.RegularExpressions`, `System.Security.Cryptography`, `System.Globalization`, `System.Diagnostics`), `Microsoft.Extensions.Logging.Abstractions` (D13) and libphonenumber-csharp 9.0.44, Apache-2.0 (subject to the S4 spike) |
| Application | `IPiiAnalyzer`, `IAnonymizer`, `IDeanonymizer` (per-request orchestration) | `Redacta` | Domain |
| Infrastructure | Adapters: Azure AI Language (`Azure.AI.TextAnalytics` 5.3.0), `IChatClient`, Azure AI Vision and Azure Document Intelligence (`IOcrEngine`), SkiaSharp, fo-dicom (MS-PL) | `Redacta.Azure`, `Redacta.AI`, `Redacta.Image`, `Redacta.Image.Dicom` | Domain and Application (implement `IRecognizer` and `IOcrEngine`); Composition for builder extensions (decision 78) |
| Client/Presentation | HTTP endpoints and typed client | `Redacta.AspNetCore`, `Redacta.Client` | Application (`Redacta.Client` also includes the Domain for local regex) |
| Composition | `AddRedacta` and options | `Redacta.Hosting` | Application |

Rule: dependencies point toward `Redacta`, never the other way. `Redacta` does not know Azure, SkiaSharp, ASP.NET Core or DI.

Package graph derived from decisions 14, 17 and 78 and answers S12 and D14:

- `Redacta.Hosting` and `Redacta.Client` depend on `Redacta`.
- `Redacta.Azure`, `Redacta.AI` and `Redacta.Image` depend on `Redacta.Hosting`, because their builder extensions need the builder type returned by `AddRedacta()` and `Redacta` holds no DI abstractions (decision 78). `Redacta.Hosting` MUST NOT reference any provider package.
- `Redacta.Image.Dicom` depends on `Redacta.Image`.
- `Redacta.AspNetCore` depends on `Redacta.Hosting` and, from its 1.0.0 with the image endpoint, `Redacta.Image` (decision 96, ADR-0025), so SkiaSharp ships in every host from 1.0.0; the Linux native-assets package for SkiaSharp MUST be documented (S12). There is no ninth package.
- Both `IOcrEngine` implementations live in `Redacta.Image` (S9, S12).
- Provider packages register themselves through builder extensions; `Redacta.Hosting` does not reference them (HST-3).
- Strictly AOT and trim safe: `Redacta`, `Redacta.Hosting`, `Redacta.Client`. The rest are best-effort (decision 17).

---

## 6. Context integration

**Synchronous**

| Source | Target | Mechanism | Adapter/ACL |
|---|---|---|---|
| BC1 Detection | BC3 Providers | In-process call to `IRecognizer.Analyze` | BC3 conforms to the `IRecognizer` contract |
| BC3 `AzureLanguageRecognizer` | Azure AI Language PII | HTTPS via `Azure.AI.TextAnalytics` (synchronous API) | ACL: category mapping (PRV-1), chunking and remapping (PRV-2), errors (PRV-3) |
| BC3 `LlmRecognizer` | Any `IChatClient` | `Microsoft.Extensions.AI` | ACL: offset parsing and validation (PRV-4), label mapping (PRV-1) |
| BC4 Images | BC1 Detection | In-process call to `IPiiAnalyzer` | None (client of BC1's published API) |
| BC4 Images | Azure AI Vision Read (opt-in) | HTTPS via `IOcrEngine`, synchronous | ACL: words and polygons to OCR word and bounding box (IMG-3) |
| BC4 Images | Azure Document Intelligence Read (default) | HTTPS via `IOcrEngine`, asynchronous with polling | ACL: words and polygons to OCR word and bounding box (IMG-3) |
| BC4 Dicom | fo-dicom | In-process | ACL: dataset to bitmap and back |
| BC2 Anonymization | BC1 Detection | Shared kernel `RecognizerResult` | None |
| BC5 Client | BC5 AspNetCore | HTTPS, JSON with STJ source generation, images as `multipart/form-data` | Published Language (versioned DTOs, REM-6). The client conforms. |
| BC5 AspNetCore | BC1, BC2, BC4 | In-process | DTO to domain mapping in the endpoint |

**Asynchronous**

| Event | Publisher | Subscriber(s) | Delivery guarantee |
|---|---|---|---|
| Not applicable (no domain events, see §4) | | | |

---

## 7. Query models (CQRS, if applicable)

**Not applicable.** There is no persisted state and no view combining aggregates. Catalog queries (`GetSupportedEntities`, `GetRecognizers`, operator list) are read directly from the in-memory registry and catalog (`analyzer_engine.py:168-201`; `anonymizer_engine.py:292-295`).

| Query view | Aggregates/contexts combined | Events that update it | Consistency |
|---|---|---|---|
| Not applicable | | | |

---

## Appendix: physical schema

**Not applicable.** Redacta has no database, tables or DDL. It does not persist PII or results. The only external resources (Azure AI Language, Azure AI Vision and Azure Document Intelligence) belong to the user, who creates them (decision 15).
