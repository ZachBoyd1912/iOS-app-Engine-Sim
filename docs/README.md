# Docs index

This folder holds the project docs for Piston Forge. Start at the repo
[`README.md`](../README.md) for what the project is, then read in the order below. The history
itself lives in [`../CHANGELOG.md`](../CHANGELOG.md), newest entry first.

## Reading order

1. [`record.md`](record.md) - identity, stage, decisions. The source of truth for the project.
2. [`roadmap.md`](roadmap.md) - the countable launch checklist (46 items). Its tick count is the
   only source of the "Project completion" percentage in the changelog.
3. [`implementation-status.md`](implementation-status.md) - per-part completion snapshot
   (written 18/11/2026; read it as a snapshot, not a live figure).
4. [`ios-release.md`](ios-release.md) - how the app gets to the App Store, and what only Zach can do.
5. [`ios-device-testing.md`](ios-device-testing.md) - driving a real iPhone from Windows over USB.
6. [`audit-2026-11-15.md`](audit-2026-11-15.md) and [`audits/`](audits/) - read-only audits, findings
   to check against the code before acting.
7. [`plan/phase-e-plan.md`](plan/phase-e-plan.md) - the Phase E plan (superseded 16/11/2026).
8. [`superpowers/specs/`](superpowers/specs/) - the approved native design and the v2 design;
   [`superpowers/plans/`](superpowers/plans/) - the stage 1 plan.
9. [`research/`](research/) - engine, audio, RealityKit, reference-game and competitor research.
10. [`workstreams/`](workstreams/) - vehicle physics notes.
11. [`store/`](store/) - listing copy, App Store Connect answers, privacy policy and screenshots.
12. [`legal/`](legal/) - Manus rights and terms notes.

## Maps

```mermaid
flowchart TB
  Root[README.md<br/>repo orientation] --> Docs[docs/README.md]
  Docs --> Record[record.md<br/>identity + decisions]
  Record --> Roadmap[roadmap.md<br/>countable checklist]
  Roadmap --> Status[implementation-status.md<br/>per-part snapshot]
  Docs --> Release[ios-release.md<br/>App Store path]
  Release --> Device[ios-device-testing.md<br/>real iPhone from Windows]
  Docs --> History[audit / plan / research / workstreams / store / legal]
  Docs --> Web[PistonForge/docs]
  Web --> Design[design-system.md<br/>tokens, components, motion]
  Web --> RefNotes[reference-notes.md<br/>competitor feature notes]
  History --> Changelog[CHANGELOG.md<br/>what changed and why]
  Roadmap --> Changelog
```

## Cross-links to PistonForge/docs

There are two docs trees on purpose: this one is about the project and the native app, and
`PistonForge/docs/` describes the original web build.

- [`PistonForge/docs/design-system.md`](../PistonForge/docs/design-system.md) - the visual design
  system: tokens, type scale, layout, components, motion, copy voice and screen hierarchy.
- [`PistonForge/docs/reference-notes.md`](../PistonForge/docs/reference-notes.md) - public App
  Store feature notes for reference games (no code, assets or trade dress copied).
- [`PistonForge/README.md`](../PistonForge/README.md) - commands and layout for the web build.

When a doc applies to both builds, put the shared copy here and link it; do not duplicate it.
