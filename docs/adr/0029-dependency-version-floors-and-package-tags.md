# Dependency version floors and per-package tag format

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-12-02

## Context and Problem Statement

ADR-0014 versions each package from its own git tags through MinVer and requires each Redacta dependency to declare a minimum version that is actually compatible (rule 2). When a project reference is packed, NuGet writes the referenced project's computed version as the minimum. Between that package's tags, MinVer computes a prerelease such as `1.0.1-alpha.0.7`, which was never published, so the packed package cannot be restored. ADR-0014 also does not fix the tag format. What should a package declare as the minimum version of a Redacta dependency, and what should its tags look like?

## Decision Drivers

* Every published package must restore from nuget.org.
* A package should be releasable without re-releasing the packages it depends on.
* Each package's tag prefix must match only its own tags.

## Considered Options

* An explicit minimum-version property per dependency
* Always tag a package and its dependents on the same commit

## Decision Outcome

Chosen option: "An explicit minimum-version property per dependency", because it keeps releases independent and always points at a published version.

Rules:

1. Each project that references another Redacta project MUST set the packed minimum version of that dependency from an explicit MSBuild property (for example `RedactaHostingMinVersion`), not from the referenced project's computed version.
2. That property MUST name a version already published on nuget.org. The release checklist MUST raise it only when the package needs a newer dependency.
3. A packaging test MUST fail when a packed `.nuspec` lists a Redacta dependency with a prerelease or unpublished minimum version.
4. Each package's tag MUST be `<PackageId>-v<SemVer>`, for example `Redacta.Hosting-v0.1.0`, and its `MinVerTagPrefix` MUST be `<PackageId>-v`. The prefix `Redacta-v` does not match `Redacta.Hosting-v`, so each package reads only its own tags.

### Positive Consequences

* Packages restore between dependency releases, and a package can ship alone.
* Tags are readable in the GitHub releases list.

### Negative Consequences

* One property per dependency edge to keep current.

## Pros and Cons of the Options

### Explicit floor property

* Good, because the minimum is always a published version.
* Bad, because someone must raise the property when a newer dependency is needed.

### Tag dependents together

* Good, because no extra properties.
* Bad, because releasing `Redacta.Hosting` forces new releases of every package that depends on it.

## Links

* Refines ADR-0014 (rules 2 and 3)
* Related: ADR-0015
* PRD decisions 107 and 108
