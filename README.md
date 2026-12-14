# Piston Forge

Build an engine from parts, map the ECU, prove it on the dyno, then take it down the strip.

**Status:** active build · docs verified **14/12/2026** · project completion **17.39%** (8 of 46
roadmap items, per the latest `CHANGELOG.md` entry of 28/11/2026). The app is not on the App
Store yet.

## What it is

Piston Forge is a single-player, offline engine-building and tuning game for iPhone and iPad.
You assemble an engine from parts, fit it to a car, tune a standalone ECU, and test the result
on a dyno, a drag strip and a proving ground. All 3D models and sounds are generated in code.

We build it as an internal ZB Automations product (not a client project), and it is free to
play for now: no price, purchases or ads.

**Who this repo is for:** us at ZB Automations, any developer or agent picking the work up,
and anyone who wants to know how the game is made. Start with this file, then
[`docs/README.md`](docs/README.md) for the reading order.

```mermaid
mindmap
  root((Piston Forge))
    Game
      Build an engine
      Map the ECU
      Dyno pulls
      Drag strip
      Proving ground
    Native iOS app
      SwiftUI screens
      RealityKit 3D
      PistonForgeKit simulation
      engine-sim sound
    Pipeline
      GitHub Actions CI
      Unsigned IPA
      Sideload or TestFlight
    Docs
      Roadmap and changelog
      Design system
      Release notes
```

## Where the app lives

The game exists in two forms while the native rebuild is in progress:

| Path | What it is |
| --- | --- |
| `Native/` | **The current app.** Native Swift/SwiftUI for iOS, 3D in RealityKit, the simulation in the `PistonForgeKit` Swift package, engine sound from engine-sim (C++). Xcode project generated from `Native/project.yml`. |
| `PistonForge/` | **The original web build.** three.js + TypeScript + Vite game wrapped for iOS with Capacitor. It has its own README: [`PistonForge/README.md`](PistonForge/README.md) (do not rewrite it; link it). |

Why both: on 16/11/2026 Zach chose a native Swift app, iOS only, over the Capacitor shell
(`docs/roadmap.md`, `docs/plan/phase-e-plan.md`). The web code stays until the native build
replaces it. `PistonForge/ios/` is the Capacitor-generated Xcode project; `Native/` is the
current direction.

## Quick start

**Native simulation (works on Windows and Linux):**

```bash
cd Native/PistonForgeKit
swift test          # pure-Swift simulation tests; also runs on the Linux CI job
```

**Full iOS app:** there is no Mac here, so the app and UI tests build in CI only.

```powershell
gh workflow run native.yml     # or dispatch and verify in one step:
.\scripts\ci-build.ps1         # fails loudly if CI built a different commit than local HEAD

.\scripts\device.ps1 status    # attached iPhone, iOS version, tunnel, installed build
.\scripts\device.ps1 launch ie.zbautomations.pistonforge
.\scripts\device.ps1 shot title
```

**Web build (the original game):**

```bash
cd PistonForge
pnpm install
pnpm dev          # play in a browser
pnpm typecheck    # must be zero errors
pnpm test         # unit tests: simulation, save file, phone layer
pnpm smoke        # headless play-through plus screenshots in shots/
```

Do **not** run `pnpm build:web` on the development machine (8 GB RAM). CI builds it in
`.github/workflows/ci.yml`.

## Repo map

```text
iOS-app-Engine-Sim/
├── Native/              Native Swift iOS app (current): App, PistonForgeKit, UITests, EngineSimSpike, project.yml
├── PistonForge/         Original three.js web game + Capacitor iOS shell; own README and docs/
├── builds/              CI build outputs, screenshots and unsigned .ipa files (artifacts, not source)
├── devimages/           iOS developer disk image (ddi-17E5179g, from the doronz88/DeveloperDiskImage collection) for USB device testing
├── docs/                Project docs (reading order in docs/README.md): roadmap, status, release, record, research, plans, store, legal
├── scripts/             Windows helper scripts: CI dispatch, device control, sideloading, signing checks
├── tools/               Small Python helpers (engine catalogue generator)
├── .github/workflows/   ci.yml (web), ios.yml (Capacitor), native.yml (Swift app), engine-sim-spike.yml
├── .zb/                 ZB funnel state (state.json) and events.log for this product
├── CHANGELOG.md         Every change, with the project-completion figure and files touched
├── AGENTS.md            Test commands and docs rules for agents
└── LICENSE              Proprietary notice plus third-party credits
```

Hidden agent-tooling folders (`.claude/`, `.omc/`, `.opencode/`, `.remember/`,
`.superpowers/`, `.vscode/`) are local configuration, not part of the game.

## Architecture

```mermaid
flowchart TB
  subgraph App["Native/App (SwiftUI)"]
    Screens[Screens] --> Game[Game state]
    Game --> Theme[Theme]
  end
  Game --> Kit["PistonForgeKit<br/>pure Swift simulation"]
  Game --> Sound["Sound bridge<br/>engine-sim (C++)"]
  Game --> Scene3D["Engine3D<br/>RealityKit"]
  Kit --> KitTests["swift test<br/>Linux CI"]
  App --> XcodeGen["XcodeGen<br/>Native/project.yml"]
  XcodeGen --> CI["native.yml<br/>macOS runner"]
  CI --> UITests["UI tests + screenshots<br/>iPhone and iPad Simulator"]
  CI --> IPA["Unsigned .ipa"]
  IPA --> Phone["iPhone via Sideloadly<br/>or TestFlight later"]
  subgraph Web["PistonForge/ (original web build)"]
    TS["three.js + TypeScript + Vite"] --> Cap["Capacitor shell<br/>WKWebView"]
  end
```

Rules that keep it maintainable (full list in [`PistonForge/README.md`](PistonForge/README.md)
and `Native/` code):

- The simulation stays pure: numbers live in `PistonForgeKit` (or the original `src/sim/`) with
  tests; scenes and UI read from it.
- Gameplay state changes only in the fixed step, never in render code.
- Phone features go through the platform layer, never a direct plugin import from game code.
- The save file is versioned; a format change needs a migration step and a test.
- Nothing is downloaded after install: no remote code, no remote assets.

## Testing and verification

| Layer | Command / where | Evidence |
| --- | --- | --- |
| Swift simulation | `swift test` in `Native/PistonForgeKit` | `.github/workflows/native.yml` `sim-tests` job (Linux) |
| Engine sound scripts | engine-sim free-run in `native.yml` `sound-check` job | `out/summary.txt` artifact |
| iOS UI | `Native/UITests` (`ScreenshotUITests`, `LiveAppUITests`, `SmokeUITests`) | `native.yml` app job; screenshots exported as artifacts |
| Real iPhone | `.\scripts\device.ps1` over USB (go-ios) | `docs/ios-device-testing.md`, `builds/device/` |
| Web game | `pnpm typecheck`, `pnpm test`, `pnpm smoke` | `.github/workflows/ci.yml` |
| Capacity audit | `node C:/Users/zboyd/.claude/hooks/zb-perf-gate.cjs --check .` | ZB Speed Gate; see the ZB rails |

Never claim a check passed without its output. CI is the only place the iOS app is compiled.

## Deploy

There is no public release yet. The route to the App Store, with what only Zach can do
(Apple Developer Program, App Store Connect), is in [`docs/ios-release.md`](docs/ios-release.md).
Today the app reaches the phone as an unsigned CI `.ipa` signed on the PC with Sideloadly
(free Apple ID, 7-day expiry), or through TestFlight once the Developer Program is bought.

## Docs

- [`docs/README.md`](docs/README.md) - reading order for this repo's docs
- [`docs/record.md`](docs/record.md) - project record and decision log
- [`docs/roadmap.md`](docs/roadmap.md) - the countable launch checklist (source of the % figure)
- [`docs/implementation-status.md`](docs/implementation-status.md) - per-part completion snapshot
- [`docs/ios-release.md`](docs/ios-release.md) and [`docs/ios-device-testing.md`](docs/ios-device-testing.md)
- [`PistonForge/docs/design-system.md`](PistonForge/docs/design-system.md) - visual design system
- [`CHANGELOG.md`](CHANGELOG.md) - history with reasons and evidence

## License

Proprietary, all rights reserved (see [`LICENSE`](LICENSE)). Third-party components keep their
own licenses: three.js (MIT), Capacitor (MIT), engine-sim (MIT), ManusCC0 font (CC0 1.0).
