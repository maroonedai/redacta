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

* No license terms are passed on to Redacta users.

### Negative Consequences

* Native Skia binaries per platform. Linux hosts may need the matching native-assets package, which needs to be documented.
* AOT safety is best-effort (see ADR-0003).

## Pros and Cons of the Options

### SkiaSharp

* Good, because it is MIT, cross-platform and widely used in MAUI.
* Bad, because it relies on native assets.

### ImageSharp

* Good, because it is fully managed with no native assets.
* Bad, because the Six Labors Split License can require a commercial license for some users, which would pass a cost on to Redacta's users.

### System.Drawing.Common

* Bad, because Microsoft supports it only on Windows since .NET 6, so it is unusable on Linux servers.

## Links

* Related: ADR-0012
