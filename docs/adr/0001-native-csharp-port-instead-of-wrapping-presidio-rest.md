# Native C# port of Presidio instead of wrapping the Presidio Docker REST services

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

.NET applications that need PII detection and anonymization today have two choices: call Presidio's Python services, or build something themselves. Upstream Presidio ships each component as a Python service with its own `Dockerfile` and `app.py` (presidio-analyzer, presidio-anonymizer, presidio-image-redactor). Redacta has to work in ASP.NET Core backends, console/worker apps, Blazor WASM and MAUI apps through one API. How should Redacta provide Presidio's capabilities to .NET?

## Decision Drivers

* Must run client-side (Blazor WASM, MAUI), where neither a container nor a Python runtime is available.
* One in-process .NET API for every host type.
* C# only: no Python at build, test or run time (no Python interop or compatibility at all).
* Community .NET library with no infrastructure run by the project.
* One developer, side project, v1.0 in about 16–18 weeks.

## Considered Options

* Native C# port of analyzer, anonymizer and image-redactor
* Typed .NET client that wraps the Presidio Docker REST services
* In-process Python interop (embed CPython and call the Presidio packages)

## Decision Outcome

Chosen option: "Native C# port", because it is the only option that runs inside Blazor WASM and MAUI and meets the C#-only constraint.

### Positive Consequences

* One API in-process for every target. Regex and checksum detection work offline and with no added latency.
* Packages can be made trim- and AOT-safe (see ADR-0003).
* No Python or container runtime for users to install or patch.

### Negative Consequences

* Large port. Upstream size: analyzer about 22k source lines and 28k test lines, anonymizer about 2.6k/4.2k, image-redactor about 3.2k/4.6k, counting each module's `app.py` (corrected 2026-12-01).
* Upstream changes have to be ported by hand (see ADR-0006 for upstream tracking).
* Bus factor 1. Parity depends on one maintainer's time.
* Outputs need not match Python Presidio (decision: no Python compatibility). For example, encrypted output from Redacta does not decrypt in Python Presidio, which uses AES-CBC; Redacta uses AES-GCM (see ADR-0017).

## Pros and Cons of the Options

### Native C# port

* Good, because it runs everywhere .NET runs, including WASM and MAUI.
* Good, because it uses .NET primitives directly (`System.Text.RegularExpressions`, `System.Security.Cryptography`).
* Bad, because it is a large up-front port with ongoing manual sync.
* Bad, because spaCy-based NLP features have no direct .NET equivalent and must be replaced (see ADR-0002, ADR-0005).

### Typed .NET client over Presidio Docker REST

* Good, because detection behavior matches upstream exactly, with no port to maintain.
* Good, because it is the smallest amount of code to write.
* Bad, because every user must deploy and operate Python containers. That runs against "no infrastructure" and adds a network hop for regex-only detection.
* Bad, because client apps cannot detect anything offline or without a server.
* Bad, because it is a thin wrapper rather than a .NET library, which misses the stated driver.

### In-process Python interop

* Good, because it reuses upstream code unchanged.
* Bad, because it needs a CPython runtime and pip packages at deploy time, which is not possible in WASM or MAUI.
* Bad, because it breaks the C#-only constraint.

## Links

* Upstream: https://github.com/data-privacy-stack/presidio (MIT)
* Refined by ADR-0002, ADR-0003, ADR-0006, ADR-0017
