# Image manipulation with SkiaSharp

* Status: accepted
* Deciders: maroonedai maintainers
* Date: 2026-11-26

## Context and Problem Statement

`Redacta.Image` has to decode images, draw filled rectangles over PII boxes and encode the result. Upstream uses Pillow and OpenCV. Which .NET imaging library should we use?

## Decision Drivers

* The license must be compatible with an MIT library used by anyone, commercial users included.
* Cross-platform, including Linux servers and MAUI.

## Considered Options

* SkiaSharp (MIT)
* SixLabors ImageSharp
* System.Drawing.Common

## Decision Outcome

Chosen option: "SkiaSharp", because it is MIT-licensed and cross-platform.

### Positive Consequences

* SkiaSharp's own MIT license asks Redacta users only to keep its notice; its native-asset packages carry their own notices (corrected 2026-12-02).

### Negative Consequences

* Native Skia binaries per platform. Linux hosts may need the matching native-assets package, which needs to be documented.
* AOT safety is best-effort (see ADR-0003).

## Pros and Cons of the Options

### SkiaSharp

* Good, because it is MIT, cross-platform and widely used in MAUI.
* Bad, because it relies on native assets.

### ImageSharp

* Good, because it is fully managed with no native assets.
* Bad, because it has already changed license once: 2.x was Apache-2.0, and 3.0.0 (2023-03-01) moved to the Six Labors Split License. That license grants Apache-2.0 to open-source projects and transitive consumers, so Redacta and its users owe no fee today, but the terms are revenue-gated and the vendor can tighten them again (corrected 2026-12-02).

### System.Drawing.Common

* Bad, because Microsoft supports it only on Windows since .NET 6, so it is unusable on Linux servers.

## Links

* Related: ADR-0018
