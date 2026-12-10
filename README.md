# gpui-snafui: GPUI for Snafu

This fork of [standalone GPUI](https://github.com/zed-industries/gpui) exists only to supply
GPUI to [Snafu](https://github.com/stuible/image-snafu-rust). Its branches:

- **`snafu`** (default): a stable GPUI tag plus Snafu's patches. Snafu pins one commit of it
  in `Cargo.toml`, and every pinned commit is also tagged `snafu-v<GPUI version>`, with `-2`, `-3` and so on
  for later pins on the same GPUI release.
- **`main`**: an untouched mirror of upstream `main`. Never commit to it; update it with
  `gh repo sync stuible/gpui-snafui --branch main`.

Current base: GPUI `v0.3.0`. Snafu's changes are one commit per area (GPUI core, macOS,
Windows, web), each saying what it changes and why:
`git log --first-parent --oneline v0.3.0..snafu` lists them, and `git diff v0.3.0 snafu`
shows them together. Snafu's `third_party/gpui/SNAFU_GPUI.md` records the pin.

The same changes were first published as one squashed commit, `ac293078b9` (tag
`snafu-v0.3.0`). The per-area series replaced it without a force-push: `snafu` merges that
commit with `-s ours`, so its tree is unchanged and earlier pins stay reachable. Read the
history with `--first-parent` to skip it. The
[previous fork](https://github.com/stuible/snafu-gpui), built on the Zed repository, is
archived and serves only pins from before December 10, 2026.

## Upgrading to a newer GPUI release

Snafu aims to ship the latest stable GPUI in every production store release. Upgrade at the
start of a release cycle, so a beta round can catch behaviour changes; small, frequent jumps
keep this routine.

1. **Pick the release.** Use the newest version tag in `zed-industries/gpui`
   (`git ls-remote --tags https://github.com/zed-industries/gpui`), never `main`.
2. **Merge in an isolated worktree.** With `upstream` pointing at zed-industries/gpui,
   branch from `origin/snafu` and merge the exact tag:

   ```sh
   git fetch upstream tag vX.Y.Z
   git switch -c upgrade/vX.Y.Z origin/snafu
   git merge --no-ff vX.Y.Z
   ```

   Keep Snafu's hooks. Where upstream now covers a patch, resolve to upstream's behaviour
   and note the retired patch in the merge message. Put a fix to a patch in a commit
   named for its area, so each area's history stays readable.
3. **Build Snafu against the checkout.** Add a temporary
   `[patch."https://github.com/stuible/gpui-snafui"]` section to Snafu's `Cargo.toml` that
   points each GPUI crate at this checkout, then run `cargo check --all-targets` on macOS,
   `cargo xwin check --target x86_64-pc-windows-msvc --all-targets` for Windows, and
   `cargo check --target wasm32-unknown-unknown --bin image-snafu` for the web.
4. **Adapt Snafu** to API changes, and look for behaviour changes that still compile. Earlier
   jumps changed the test scheduler, closed-window handling, key bindings, asynchronous
   window creation, and how quads are split for painting.
5. **Publish and pin after validation.** Fast-forward `snafu` to the reviewed branch, tag
   the commit, and push both. Never force-push: Snafu's earlier builds pin old commits.

   ```sh
   git push origin HEAD:snafu
   git tag snafu-vX.Y.Z HEAD && git push origin snafu-vX.Y.Z
   ```

6. **Refresh Snafu's records.** Re-pin every GPUI crate in Snafu's `Cargo.toml` to the tagged
   commit, update `third_party/gpui/SNAFU_GPUI.md` (base, pin and the patch list), and run
   `python3 scripts/rust_notices.py`.
7. **Verify in Snafu** with `python3 scripts/verify.py`, then launch the app on macOS and
   install a Windows QA package. Check the native caption, its buttons and dragging, menus,
   the brush and eyedropper cursors, opening files and drops, Help, rendering, and the web
   demo's scrolling and text.

## Notes

- Snafu enables `gpui_platform`'s `font-kit` (macOS draws no text without it) and
  `runtime_shaders` (no Metal toolchain or fxc needed at build time, so Windows releases
  cross-build on macOS), and turns off the default `windows-manifest` because Snafu embeds
  its own.
- GitHub Actions are disabled on this fork; Snafu's checks validate it.

The rest of this README is upstream's.

[![License](https://img.shields.io/badge/license-Apache--2.0-blue.svg)](https://github.com/zed-industries/gpui/blob/main/LICENSE-APACHE)
[![Crates.io](https://img.shields.io/crates/v/gpui.svg)](https://crates.io/crates/gpui)
[![Downloads](https://img.shields.io/crates/d/gpui.svg)](https://crates.io/crates/gpui)
[![Docs](https://docs.rs/gpui/badge.svg)](https://docs.rs/gpui)
[![Discord](https://img.shields.io/badge/discord-%23gpui-7389D8.svg?logo=discord&logoColor=ffffff)](https://discord.com/invite/zedindustries)

## What is GPUI?

GPUI is a GPU-accelerated UI framework for Rust from the creators of [Zed](https://zed.dev) and [Delta](https://delta.dev). It runs natively on macOS, Windows, Linux, and in the browser via WebAssembly (with experimental iOS support), and is free and open source under Apache-2.0.

## Pre-1.0 Status

GPUI is pre-1.0 and evolves actively alongside Zed and Delta, so releases can include breaking API changes.

**Rust version:** GPUI makes no guarantees about a minimum supported Rust version (MSRV) and tracks the latest stable release (`rustup update stable`).

## Design Goals

* **Fast:** Draws directly on each platform's graphics API (`Metal`, `DirectX 11`, `wgpu`, WebAssembly) at 120fps.
* **Familiar layout & styling:** Flexbox layout alongside spacing, colors, borders, and hover states written as Rust method calls that read like Tailwind classes.
* **Declarative views, explicit state:** Views build element trees from state like React, without a Virtual DOM or hooks: update a plain Rust struct, call `cx.notify()`, and GPUI draws the next frame.
* **Proven in production:** Powers [Zed](https://zed.dev) and [Delta](https://delta.dev) every millisecond across desktop and the web.

## Docs

* **[Get Started Guide](https://gpui.rs/get-started):** Set up your platform toolchain and open your first interactive window.
* **[Documentation](https://gpui.rs/docs/):** Guides on entities, contexts, views and elements, actions, async, accessibility, and testing.
* **[GPUI Rust API Docs (`docs.rs`)](https://docs.rs/gpui):** Searchable reference for every GPUI type, trait, and styling method.
* **[Official Examples](https://github.com/zed-industries/gpui/tree/main/crates/gpui/examples):** Runnable examples covering layout, text input, virtualized lists, custom shaders, menus, and AccessKit (`cargo run -p gpui --example hello_world`).

## Optional Dependency Patches

Some of GPUI's transitive dependencies have bugs that are fixed in forks but not in any release GPUI can use yet. GPUI doesn't apply these fixes itself, because Cargo ignores `[patch]` sections from dependencies. If you need a fix, add the matching entry to your application's root `Cargo.toml`:

```toml
[patch.crates-io]
# Linux: limits idle callbacks to about 10 ms per event-loop dispatch, so a flood
# of them can't starve input and display events. Not in any calloop release.
calloop = { git = "https://github.com/zed-industries/calloop", rev = "3759371fee14c40066d64777e2a36b6ffcc22590" }

# Linux and other EGL users: returns an error instead of panicking when an EGL call
# fails but eglGetError reports EGL_SUCCESS, which some drivers do. Not upstream.
khronos-egl = { git = "https://github.com/zed-industries/khronos-egl", rev = "42214b36347b108fd9630ca6254b96dde59e04fe" }

# Windows with the `screen-capture` feature: fixes monitor names in the screen
# capture source list. Upstream fixed this in windows-capture 2.x
# (NiiightmareXD/windows-capture#148), but scap still depends on 1.x.
windows-capture = { git = "https://github.com/zed-industries/windows-capture.git", rev = "f0d6c1b6691db75461b732f6d5ff56eed002eeb9" }

# Web with the `multithreaded` feature: silences wasm-bindgen's "using deprecated
# parameters for the initialization function" warning that each worker thread
# logs at startup. Threads work the same without it. Not upstream.
wasm_thread = { git = "https://github.com/zed-industries/wasm_thread", rev = "0cf96c7708dfb97ccf3da50347e25edcf75d6937" }
```

## Community

Before contributing or participating in community spaces, please read the **[Zed Code of Conduct](https://zed.dev/code-of-conduct)**.

* **[Discord (`#gpui`)](https://discord.com/invite/zedindustries):** Chat with other builders and the Zed team, ask questions, and share screenshots.
* **[GitHub Discussions](https://github.com/zed-industries/gpui/discussions):** Suggest ideas, ask architectural questions, and share projects.
* **[Showcase & Ecosystem (`gpui.rs`)](https://gpui.rs/community):** Browse apps and community crates built with GPUI, or [add your own to awesome-gpui](https://github.com/zed-industries/awesome-gpui/blob/main/CONTRIBUTING.md).

### Contributing

If you'd like to help improve GPUI, read the **[Contributing Guide](https://github.com/zed-industries/gpui/blob/main/CONTRIBUTING.md)**:

* For bug fixes, docs, and examples, [open an issue](https://github.com/zed-industries/gpui/issues) and link your pull request to it.
* For new core features or architectural changes, start a [GitHub Discussion](https://github.com/zed-industries/gpui/discussions) first to align with maintainers.

## Thanks

GPUI is the work of the team at Zed alongside everyone in the community who has contributed code, platform fixes, bug reports, docs, and ecosystem crates.

## License

GPUI is free, open source, and licensed under **[Apache-2.0](https://github.com/zed-industries/gpui/blob/main/LICENSE-APACHE)**.

Bundled fonts have their own licenses in [assets/fonts](https://github.com/zed-industries/gpui/tree/main/assets/fonts). The [SVG example artwork](https://github.com/zed-industries/gpui/blob/main/crates/gpui/examples/svg/dragon.svg) is from [Wikimedia Commons](https://commons.wikimedia.org/wiki/File:Dragon_clip_art.svg) and is licensed under [CC BY-SA 3.0](https://creativecommons.org/licenses/by-sa/3.0/). The color-channel fixture is adapted from [Lucide Grip](https://lucide.dev/icons/grip); see its [license notice](https://github.com/zed-industries/gpui/blob/main/crates/gpui/examples/image/color.svg.LICENSE).
