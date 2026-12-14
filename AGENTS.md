# AGENTS.md - Piston Forge

Instructions for any agent working in this repo. Extends the global ZB rails.

## Facts

- Internal ZB Automations product, iOS game, free to play for now.
- No Mac on site. The iOS app is built and UI-tested only in GitHub Actions macOS runners.
- The native app is in `Native/` (current). The original web game is in `PistonForge/`.
- The dev machine is low-spec (8 GB RAM class). Never run a production build or dev server here.

## Test commands

```bash
# Native simulation (works on Windows/Linux)
cd Native/PistonForgeKit && swift test

# Web game
cd PistonForge
pnpm typecheck      # must be zero errors
pnpm test
pnpm smoke
```

- Do not run `pnpm build:web` or `pnpm dev` on the development machine; CI (`.github/workflows/ci.yml`) builds the web bundle.
- The iOS app is verified by CI: `gh workflow run native.yml` or `.\scripts\ci-build.ps1` (which checks CI built the local HEAD). UI tests live in `Native/UITests/`.
- Real-device checks: `.\scripts\device.ps1 status|launch|shot|logs` (go-ios over USB).
- Never claim a check passed without its output. See `docs/ios-device-testing.md` and the ZB Speed Gate.

## Docs rules

- Docs are the only thing you change in a docs task. Do not touch source, the Xcode project, configs or git history.
- `CHANGELOG.md`: every entry has `**Project completion: xx.xx%**` with its basis, a fresh IST timestamp, Goal, what changed and why, Verification, and Files Touched. New entries go at line 2, right after `# Changelog`; never overwrite old entries.
- The completion percentage comes only from the ticked items in `docs/roadmap.md` (currently 8/46 = 17.39%). Do not invent a number. Only Zach ticks roadmap items.
- `docs/record.md` is the project source of truth. `docs/implementation-status.md` is a dated snapshot, not a live figure.
- `PistonForge/README.md` is good: link it, do not rewrite it.
- Design system: `PistonForge/docs/design-system.md`.
- Public copy (README, store listing, privacy policy) follows the ZB voice rule: ZB Automations speaks as "we/us/our"; never third person about Zach, never "I/me" for the business. Legal identity lines are the only exception.
- No secrets in docs. No invented proof or results, ever.
