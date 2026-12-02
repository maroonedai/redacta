# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

Redacta: an open-source family of eight .NET 10 NuGet packages that port Presidio's analyzer, anonymizer and image redactor to C#, under MIT. **The repo currently holds product docs and the backlog manifest only. There is no C# code and no solution file yet.** The first code step is PRD Phase 1 (Sprint 1 of the backlog).

## Sources of truth

| What | Where |
|---|---|
| Scope, requirements (R*, US-*, NFR-*, TC-*), phasing, Decision Log, Change Log, Open Issues | `docs/PRD.md` |
| Domain model: glossary, bounded contexts BC1 to BC6, aggregates, invariants (DET-*, ANO-*, PRV-*, IMG-*, REM-*, HST-*, TEL-*), events | `docs/DDD.md` |
| Technical decisions (MADR) | `docs/adr/` (0001–0027) |
| One-line log of every owner decision | `docs/DECISIONS.md` |
| Diagrams (D2 sources and SVG) | `docs/assets/diagrams/` |
| Backlog: epics, stories, tasks, sprints | `backlog/manifest.json`, created on GitHub Projects with the `product-backlog-github` skill |

## Doc workflow

- When the owner decides something, write it everywhere it applies right away: `docs/DECISIONS.md`, the PRD Decision Log or Change Log, and the body of the DDD or ADR where it belongs. A doc that disagrees with another doc is a bug. Decisions come only from the owner.
- Rebuild a doc's PDF after editing its `.md`: `~/.claude/templates/pdfbuild/build-pdf.sh docs/PRD.md` (the same command works for `docs/DDD.md` and each ADR).
- After the PRD, DDD or ADRs change, bring the backlog in line with the `product-backlog-sync` skill.
- Done means `/product-ready` prints `READY: yes`, or lists every ASK for the owner. Run it before calling docs work finished, a phase complete, or anything ready for final review.

## GitHub and commits

- Repo `maroonedai/redacta` is public. All GitHub work (commits, issues, project, PRs) runs as `ruben-maroonedai`: prefix `gh` and `git push` with `GH_TOKEN=$(gh auth token --user ruben-maroonedai)`. The repo's git config pins the `ruben-maroonedai` noreply author address; never commit with a personal email.
- Commit only when asked. Push only when asked.
