# Independent SemVer per package

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

Redacta ships eight packages (see ADR-0003). Should they share one version number, or be versioned on their own, and how are versions produced?

## Decision Drivers

* A change in one package (for example an Azure SDK update) shouldn't force releases of packages that didn't change.
* Version numbers should mean something to users.
* One developer: release tooling must stay simple.

## Considered Options

* Independent SemVer per package
* Lockstep: all packages share one version

## Decision Outcome

Chosen option: "Independent SemVer", because version bumps then reflect real changes in each package.

Rules:

1. Each package MUST follow SemVer 2.0.0 on its own.
2. Dependencies between Redacta packages MUST declare a minimum version that is actually compatible. (Refined: through an explicit, already-published minimum-version property, see ADR-0029.)
3. Versions MUST come from git tags through MinVer (8.0.0). Each project MUST set its own `MinVerTagPrefix`, so each package reads only its own tags. (Refined: the tag format is `<PackageId>-v<SemVer>`, see ADR-0029.)
4. Each package MUST release 0.x previews as its phase lands, then 1.0.0 on its own schedule.
5. A package MUST NOT reach 1.0.0 before its Redacta dependencies have reached 1.0.0. Consequently `Redacta.AspNetCore` and `Redacta.Client` ship their text endpoints as 0.x in Phase 3, and add the image endpoint and reach 1.0.0 only after Phase 5, when `Redacta.Image` lands. (Refined: the image endpoint also needs `Redacta` 1.1.0 for its DTOs, see ADR-0020.)

### Positive Consequences

* No empty releases. A breaking change in `Redacta.Image.Dicom` doesn't bump core.
* No version numbers to edit by hand in project files. A release is a tag.

### Negative Consequences

* Users can't tell compatible combinations from the numbers alone. The README needs a compatibility note.
* Tagging and release automation have to handle eight separate version streams and eight tag prefixes.
* MinVer becomes a build-time dependency of every package.

## Pros and Cons of the Options

### Independent

* Good, because versions are meaningful and there are fewer releases.
* Bad, because the compatibility matrix and release tooling are more complex.

### Lockstep

* Good, because it is easy to reason about ("use 1.4.0 of everything") and simple to tag.
* Bad, because it produces version bumps with no changes, and a major bump anywhere bumps everything.

## Links

* Refines ADR-0003
* Refined by ADR-0020, ADR-0029
