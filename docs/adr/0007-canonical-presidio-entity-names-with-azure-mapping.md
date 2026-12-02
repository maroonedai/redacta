# Presidio entity names are canonical; Azure categories are mapped onto them

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

Regex recognizers emit Presidio's entity names (`PERSON`, `CREDIT_CARD`, `US_SSN`, `EMAIL_ADDRESS`, …). Azure AI Language returns its own categories. Upstream's `AzureAILanguageRecognizer` uppercases the Azure category (`entity.category.upper()`) and drops categories outside the SDK enum, so Azure's "Email" comes out as `EMAIL` while upstream's regex says `EMAIL_ADDRESS` (corrected 2026-12-01). Which names should Redacta expose?

## Decision Drivers

* Anonymizer operator configs and deduplication key on entity type. Mixed names break both.
* Familiar to people coming from Presidio.
* NER providers can be swapped (Azure now, others later).
* No detected PII may be lost because its category is unknown.

## Considered Options

* Presidio names as canonical, with an explicit Azure-to-Presidio mapping table
* Pass Azure category names through uppercased (upstream behavior)
* A new Redacta-specific naming scheme

## Decision Outcome

Chosen option: "Presidio names as canonical with an explicit mapping", because one vocabulary across recognizers is what makes deduplication and per-entity operators work.

Rules:

1. Every `RecognizerResult.EntityType` from built-in recognizers MUST be a Presidio entity name when a corresponding one exists.
2. `Redacta.Azure` MUST hold the Azure-to-Presidio mapping as a single table that is unit tested.
3. The table MUST include at least: `Address` to `LOCATION`, `Organization` to `ORGANIZATION`, `USUKPassportNumber` to `US_PASSPORT`.
4. Azure categories with no entry in the table MUST pass through uppercased, so no detected PII is dropped. (Upstream also uppercases, but drops categories outside the SDK enum; corrected 2026-12-01.)
5. Azure confidence scores MUST pass through unchanged. Calibrating scores across recognizers is out of scope for v1.

### Positive Consequences

* The same operator config works whether regex or Azure found the entity.
* A new Azure category is still detected and anonymized before the table learns about it.

### Negative Consequences

* The mapping must be kept up to date as Azure adds categories.
* Mapping can lose detail where Azure is more specific than Presidio (for example `USUKPassportNumber` becomes `US_PASSPORT`).
* Unmapped categories appear under Azure-derived names, so an operator config keyed on Presidio names misses them until the table is updated.

## Pros and Cons of the Options

### Presidio names with mapping

* Good, because it gives one vocabulary and matches Presidio documentation.
* Bad, because the mapping table needs ongoing upkeep.

### Uppercased pass-through

* Good, because there is no table to maintain and it matches upstream code.
* Bad, because the same PII appears under two names (`EMAIL` vs `EMAIL_ADDRESS`), so deduplication and operators silently miss it.

### New naming scheme

* Bad, because it costs familiarity and means mapping every provider, including our own regex ports.

## Links

* Refines ADR-0002
