# QWEN.md — Zuma VR (祖玛 VR)

Instructions and context for agents working in this repository.

## Project Overview

Zuma VR is a Zuma-style marble shooter written in Go with cgo bindings, targeting
**standalone VR on the Steam Frame** (ARM64 / SteamOS, self-contained executable) with
a desktop window for development. The player is the launcher: beads leave the
controller along a 3D ballistic arc, a cyan beam shows the landing point, and runs
of three or more matching beads pop. Clears advance levels; if the chain head
reaches the hole the round is lost.

- **Everything is procedural at startup**: meshes, carved groove, board shapes,
  title-screen poster, HUD font subset, and all sound effects. The shipped game is
  one executable with no runtime asset files.
- **Rendering**: OpenGL 4.1 core via GLFW (`internal/gl` thin cgo bindings,
  `internal/render` shaders and procedural meshes). Desktop is a mirror/dev view.
- **VR**: primary display path is OpenXR (`internal/xr`, alpha-blend passthrough
  supported, `XR_EXT_render_model` glTF controller meshes), falling back to
  SteamVR/OpenVR (`internal/vr`). Head tracking, two-hand aiming, hand
  ownership of the launcher, XR haptics.
- **Game logic** (`internal/game`) is pure Go with no GL/VR dependencies:
  routes/layout generation, chain movement, shots, matches, combos, scoring,
  difficulty curve. Unit-testable headless.
- **Audio** (`internal/audio`): OpenAL via cgo; all clips are synthesised in Go.

### Repository Layout

```
cmd/zuma            entry point, window/input loop, VR presentation, screenshots,
                    HUD/splash coordination, controller model loading, haptics
internal/game       pure rules: board, routes/layouts, path, chain, shots,
                    matches, scoring, difficulty (SpecFor)
internal/render     shaders, procedural meshes, board/table/bead drawing, HUD text
internal/splashart  painted title-screen art generated procedurally
internal/font       embedded Source Han Sans CN subset + rasteriser
internal/audio      OpenAL glue + synthesised sound clips
internal/gl         cgo bindings to the GL 4.1 calls used
internal/gltf       minimal GLB parser for controller render models
internal/vr         cgo wrapper around SteamVR/OpenVR
internal/xr         cgo OpenXR display/input path
scripts/            cross-compile environment and AppImage packaging scripts
tools/pathsheet      dev tool rendering route sheets (design/routes images)
tools/splashart      dev tool for splash art
packaging/          AppImage icon
docs/               screenshots used by README (regenerate via Makefile)
design/             reference route sheets
```

## Building and Running

Dependencies (Arch names): `glfw`, `glew`, `openal`, `openvr`, `go`; headset builds
also need the aarch64 cross toolchain and a user sysroot (`SYS_ARM64`, default
`~/.local/aarch64-sysroot`). OpenXR loader lives in SteamVR on the device.

```sh
make build        # build bin/zuma with size-trimmed flags
make desktop      # windowed development view (mouse aims)
make run          # same binary, uses VR when a headset is attached
make test         # go test ./...
make vet          # go vet ./...

make frame        # cross-compile bin/zuma-frame (ARM64 SteamOS)
make release      # dist/zuma-linux-arm64 + dist/zuma-linux-arm64.AppImage
make deploy       # upload the AppImage to headset (FRAME_HOST=frame, FRAME_DIR=Games/zuma)
                  # and install its icon + ~/.local/share/applications/zuma.desktop
```

Documentation screenshots (deterministic fixed-clock renders):

```sh
make shot         # docs/vr-hero.png
make win          # docs/vr-win.png
make title        # docs/title.png
make lose         # docs/vr-lose.png
```

Release/packaging details:

- `make frame` links against the headset's own `libGLEW.so.2.2` from
  `~/.local/glew22` (`GLEW22_DIR` override) via `scripts/frame-env.sh`, so no GLEW
  `.so` needs to ship next to the plain binary.
- `make release` builds an AppImage containing only the one library SteamOS does
  not ship next to the program (OpenAL); GLEW/GL/X11/libstdc++/glibc come from
  the host. `libopenal.so.1` is taken from `~/.local/frame-libs`
  (`FRAME_LIBDIR` override, copied off the device). The runtime comes from
  [AppImage/type2-runtime](https://github.com/AppImage/type2-runtime), which
  statically bundles squashfuse and FUSE, so the AppImage mounts natively even
  though SteamOS only ships FUSE 3 (the old AppImageKit runtime demanded the
  missing libfuse2 and needed `--appimage-extract-and-run`).
- `make deploy` ships only the AppImage to the headset (the plain binary stays a
  local artifact), stops the running copy first (the AppImage mounts itself from
  the file), installs the icon at
  `~/.local/share/icons/hicolor/512x512/apps/zuma.png` and
  `~/.local/share/applications/zuma.desktop` so the Steam UI lists the game with
  its icon, and prints sha256 sums on both sides.

Useful flags (`cmd/zuma/main.go`):

| Flag | Meaning |
| --- | --- |
| `-desktop` | Force desktop window even with a headset |
| `-vr=false` | Do not touch SteamVR |
| `-xr`, `-passthrough` | OpenXR display path and transparent background toggle |
| `-title=false` | Skip title screen, start at level 1 |
| `-screenshot out.png -frames N` | Fixed-clock render, write PNG, exit |
| `-demo won\|lost` | Put round in finished state for screenshots |
| `-seed N` | Reproduce a layout |
| `-vrcam` | First-person VR framing for documentation shots |
| `-controller-model=false` / `-controller-model-hide` | Skip / hide controller mesh |
| `-vr-debug` | Per-second VR pose/aim diagnostics log |
| `-width`, `-height`, `-msaa`, `-aim-x`, `-aim-y`, `-fire`, `-yaw`, `-pitch`, `-dist`, `-origin`, `-hud-debug` | Window, capture, and debug tuning |

## Architecture Notes

- **Module path** is `zuma`; imports look like `zuma/internal/game`.
- **Dependencies**: `go-gl/glfw`, `go-gl/mathgl`, `golang.org/x/image` (and
  `x/text` indirect). Check `go.mod` before adding anything.
- **Round lifecycle**: `game.New(seed)` → `startLevel` rolls board+route via
  `NewLayoutForLevel` and difficulty via `SpecFor(level)`. `ValidateRoute` enforces
  guard rails: route ≥ 7.2 m, inside felt, non-adjacent sections at least one bead
  apart. Layouts are re-rolled every level; direction/rotation vary.
- **Presentation decoupling**: `Game` emits `Event{Kind, Value}` (`EventShoot`,
  `EventInsert`, `EventMatch`, `EventKnock`, `EventLose`, `EventWin`,
  `EventLevel`). `app.playEvents` maps events to audio and haptics; `hapticFor` in
  `cmd/zuma/haptic.go` defines per-event rumble feel (single-hand for
  shoot/insert/pop, both hands for knock/win; combo scales amplitude/duration/pitch).
- **Coordinate systems**: board space is X across, Z toward the player, felt
  center as origin. The table frame (`placeBoard`) is origin at felt center,
  `tableY` height above floor, whole table (felt+slab) rotated by `tiltDeg` about
  that origin. HUD/win/lose text uses `hudFrame()` — table position without tilt, so
  text stays upright. VR aiming uses the controller mesh's front vertex as ray
  origin, with the loaded bead at the controller.
- **Input/launcher ownership**: one hand owns the launcher (`fireHand`); that hand
  aims/fires, the other hand's trigger transfers ownership. The title screen's
  first trigger decides the owning hand.
- **Controller models** are fetched/parsed/decoded off the render thread on a
  worker goroutine (`parseControllerModel`) and uploaded incrementally over frames
  to avoid hitches; the `status` node is skipped.
- **Embedded assets**: splash PNG and font are embedded with `go:embed`
  (`internal/render/splash_embed.go`, `internal/font/embed.go`). Keep the
  single-binary/no-asset-files property; embed anything new.
- **HUD font**: `internal/font/SourceHanSansCN-Signs.otf` is a glyph subset. After
  changing any on-screen string, update `HUD_CHARS` in the `Makefile` and run
  `make font` (requires `pyftsubset` and the Source Han Sans CN Bold font). Missing
  glyphs render blank.
- **Screenshot determinism**: screenshot mode runs on a fixed frame clock
  (`dt=1/60`, `now=frames/60`) with deterministic seeds. Preserve this when changing
  simulation/rendering, and refresh docs images via `make shot/win/title/lose` if
  visuals intentionally change.
- **Desktop vs VR**: screenshot mode is desktop-only; VR input/render paths are
  bypassed when `-screenshot` or `-desktop` is used. The desktop window mirrors the
  left eye in VR.

## Development Conventions

- **Language**: Code comments and identifiers are English; commit messages are
  Conventional Commits with Chinese summaries, e.g.
  `feat(vr): 手柄震动，射击/插球/消球/击退/庆祝各一种手感`,
  `fix(game): 待发球的颜色范围包含仍在洞里的队列球`. Scopes seen: `vr`, `game`,
  `render`, `splash`, `build`, `release`, `gltf`, `win`, `docs`.
- **README** is bilingual (English then `中文说明`). Update both sections for
  user-facing or behavioral changes (rules, difficulty curve, flags, build steps).
- **Tests** (`make test`): use focused regression tests that pin invariants, often
  with descriptive test names and comments explaining what is being protected
  (e.g. deterministic layout, route guard rails, combo ripple/burst, haptic
  scheduling, aiming round-trip). Keep `internal/game` pure and testable without GL.
  Run `make test` and `make vet` before reporting completion of code changes.
- **Go style**: match surrounding code; concise comments where the *why* is not
  obvious (e.g. device quirks, deterministic behavior, glibc constraints). Avoid
  speculative abstractions.
- **cgo/platform**: Linux-only assumptions (GLX/X11, OpenGL 4.1 core, OpenAL,
  OpenVR/OpenXR). Constructors and helpers in `internal/gl`, `internal/vr`,
  `internal/xr`, `internal/audio` isolate C/C++ shims (`.c`/`.cc`/`.h`). Cross
  compilation must go through `scripts/frame-env.sh` with the sysroot.
- **Math**: use `mgl32` (`go-gl/mathgl`) column-major matrices; cgo shims convert
  row-major runtime poses via `mat34`/`transpose4` helpers. Beware coordinate
  conversions between OpenVR/OpenXR, GL, and board space.
- **Gameplay invariants** (see README rules):
  - Insert on the side struck; 3+ matching adjacent beads pop; score
    `10 × beads × combo`.
  - Combo is per shot; chain recoils away from the hole from x2 onward, with the
    impulse applied only when the split halves rejoin; caps at 9 m/s.
  - Gaps close from the front (hole-side) section; chain reactions come from there.
  - Launcher only deals colors still present on the chain (including queued beads
    still in the hole).
  - Difficulty scales via `SpecFor`: beads `45 + 8×(level−1)` cap 90, colors
    `4 + (level−1)/2` cap 6, speed `0.20 + 0.022×(level−1)` cap 0.52; aiming and
    geometry do not scale.
  - Win screen waits for trigger; the press fires a 30-bead ordinary dry volley in
    a 20° cone and loads the next level ~1.2 s later. A loss retries the level
    that was lost on (`RetryLevel`, score intact) — never back to level 1; only
    mid-round `R`/`Restart` starts the whole run over.
- **Deploy caution**: `make deploy` overwrites files on the headset and kills running
  processes. Only run when deploy is requested; the same applies to `make release`
  consuming local device libraries and `scripts/build-appimage.sh` downloading the
  AppImage runtime on first use.
