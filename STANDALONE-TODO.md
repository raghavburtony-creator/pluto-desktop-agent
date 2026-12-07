# STANDALONE-TODO

What is left to replace so this repo builds and ships as a Linux-only standalone app.
The proprietary assets, licenses, upstream files and non-Linux platform dirs were deleted
(`NotchBuddy/ android/ cloud/ Casks/ .github/ docs/media/ design/`, `LICENSE`, `LICENSE-ASSETS.md`,
`CLAUDE.md`, `CONTRIBUTING.md`, `CHANGELOG.md`, `README.md`, `flake.nix`, `flake.lock`,
`windows/src-tauri/icons/`). Nothing below has been changed yet: "Coucou", "Mochi" and the Tauri
identifier are still in place on purpose. Recover anything with `git checkout HEAD -- <path>`.

Paths are relative to the repo root. `windows/` is the Tauri app (despite the name it is the
Linux app too); `linux/` holds the Arch and Nix packaging.

## 0. What the deletions broke (the build or tests fail until fixed)

| Where | Problem |
|---|---|
| `windows/src-tauri/tauri.conf.json` `bundle.icon` | lists 4 deleted icons, so `tauri build` fails (see section 1) |
| `windows/src-tauri/src/phone_link/relay_crypto.rs:456` | `include_str!("../../../../android/relay/test-vectors.json")`: `cargo test` no longer compiles. Comment refs at `:5`. |
| `windows/src-tauri/src/phone_link/{interop.rs:3,131, relay_client.rs:1023,1029, tests.rs:3, mod.rs:1}` | refs to `android/...` (Kotlin tests, `android/relay/tools/e2e.sh`, `android/LICENSE`). Comments and `#[ignore]` text only. |
| `windows/scripts/gen-strings.mjs:2,23,111` | reads `NotchBuddy/Resources/Localizable.xcstrings` to build `windows/src/i18n/strings.json` |
| `windows/tests/i18n.test.mjs:178,327,376,381,387` | reads `NotchBuddy/Resources/Localizable.xcstrings`, `NotchBuddy/project.yml`, `NotchBuddy/Sources/App/SettingsView.swift` |
| `windows/vite.config.ts:9` | `SOUNDS_DIR` = `../NotchBuddy/Resources/sounds` (missing: the build warns "shipping without audio") |
| `windows/vite.config.ts` (the `fs.allow` line, near `:57`) | `server.fs.allow` includes `../NotchBuddy/Assets.xcassets/Room` |
| `windows/tests/pills.test.mjs:19` | pill ID list "copied from NotchBuddy/.../PillCatalog.swift" |
| `windows/src/core/pill-colors.ts:2`, `windows/src/mochi/wardrobe.ts:1`, `windows/src/upload/sequence.ts:2` | comments pointing to deleted Swift/design files |
| `linux/arch/PKGBUILD:71` | `install -Dm644 LICENSE-ASSETS.md ...`: file is gone, `makepkg` fails |
| `linux/nix/package.nix:4,86,198,200` | `flake.nix` comment, `../../NotchBuddy/Resources/sounds` source (build fails), `CHANGELOG.md` URL, `LICENSE-ASSETS.md` note |
| `linux/nix/nixos-module.nix:29` | default package comes "from Coucou's flake", which no longer exists |
| `scripts/test-whats-new.py:6,41,81,119` | reads `NotchBuddy/project.yml`, `NotchBuddy/Resources/whats-new.json`, mentions `CLAUDE.md` |
| `scripts/test-nb-hook.py:23-26`, `scripts/test-session-title.py:24` | read `NotchBuddy/Sources/App/HookServer.swift` |
| `scripts/release.sh`, `dev-install.sh`, `cloud-test-build.sh`, `render-outfits.sh`, `RenderOutfits.swift`, `test-weekly-recap.swift:42` | macOS build/release scripts that use `NotchBuddy/` |

## 1. Missing Icons & Sounds

Icons (deleted; Tauri needs them to build, and `PKGBUILD` and `package.nix` install them):
- `windows/src-tauri/icons/32x32.png`, `128x128.png`, `128x128@2x.png` (256 px), `icon.png` (512 px), `icon.ico`.
- Referenced from `windows/src-tauri/tauri.conf.json` `bundle.icon` (4 entries, `icon.png` not listed),
  `linux/arch/PKGBUILD:67-69` (32, 128, 256 hicolor sizes) and `linux/nix/package.nix:164-165` (hicolor `256x256@2`).
- Quickest placeholder: `windows/scripts/gen-icons.mjs` (`npm run icons`) draws the 5 files in code
  (`:188-199`). It draws the Coucou/Mochi mark, so give it a neutral drawing before shipping.
- For a Linux-only build, drop `icon.ico` and the `.ico` entry from `bundle.icon`.

Sounds:
- 28 WAVs lived in `NotchBuddy/Resources/sounds/`, and no copy is left in the repo. They are served in dev and copied
  to `dist/sounds` by `windows/vite.config.ts:9-40`. Names come from `windows/src/core/sound.ts`; the user override
  folder is `~/.config/coucou/sounds` (`windows/src-tauri/src/sounds.rs:1-17`).
- Needed: a new sounds folder (any WAVs with the same 28 names, or placeholders) and `SOUNDS_DIR` pointed at it
  (`vite.config.ts:9`), plus `linux/nix/package.nix:86`.

Other image files that are not icons or sounds (not deleted):
- `windows/screenshots/*.png` (9: approval, chat, compact, drop, greeting, overview, pill-hover-after, pill-hover-before, settings). They show Coucou and Mochi.
- `docs/*.html` and `docs/site.css` pages use images and branding of the old site.

## 2. App Name & Package Metadata

- `windows/package.json:2` `name` `coucou-windows`; `:4` `version` 0.7.0; `:13-14` `predev`/`prebuild` build `-p coucou-hook`; `:15` `pack`.
- `windows/Cargo.toml:2` workspace members; `:6` `version` 0.7.0; `:8` `license = "MIT"`.
- `windows/src-tauri/Cargo.toml:2` `name = "coucou"`; `:3` `description` ("Coucou for Windows and Linux — Mochi lives at the top of your screen"); `:4` `authors = ["Louis Raille"]`; `[lib] name = "coucou_lib"` (also used in `windows/src-tauri/src/main.rs`).
- `windows/hook/Cargo.toml:2,3,9` `name`/`[[bin]]` `coucou-hook`, `description`.
- `windows/src-tauri/tauri.conf.json`: `:3` `productName` "Coucou"; `:4` `version`; `:21` window `title`; `:44` `targets` `["nsis","msi"]` (Windows only: Linux uses `tauri.linux.conf.json`); `:45-50` `icon`; `:51` `resources` `coucou-hook.exe`; `:52` `copyright` "© Louis Raille"; `:53` `category`; `:54` `shortDescription` ("Mochi lives at the top of your screen"); `:55` `longDescription`; `:56-62` `windows.nsis` block.
- `windows/src-tauri/tauri.linux.conf.json`: window `title` "Coucou"; `bundle.resources` (`coucou-hook.exe` entry should go; `coucou-hook` stays); `bundle.targets` appimage/deb/rpm; `deb.depends` / `rpm.depends`.
- `windows/src-tauri/nsis/hooks.nsh` — Windows installer hooks, not needed on Linux (delete with `tauri.conf.json` `nsis`).
- `windows/scripts/pack.mjs:12-13` (reads version from `tauri.conf.json`), `:18-35` output names `Coucou-Windows-*` and `Coucou-Linux-*` (`win32` block can go), `:80+` final message.
- `windows/index.html:6`, `settings.html:6`, `pill.html:6` `<title>Coucou</title>`; `windows/mochi.html:6` `<title>Mochi</title>`.
- `windows/README.md`: whole file (Windows install, `Louis-CFM` URLs, branding).
- `linux/arch/PKGBUILD`: `_pkgname`, `pkgdesc`, `url:11`, `license`, `source:36`, `:57-71` install lines (`/usr/bin/coucou-hook`, `.desktop`, hicolor icons, LICENSE files).
- `linux/arch/coucou.desktop`: `Name=Coucou`, `Comment=Mochi lives at the top of your screen...`, `Exec=coucou`, `Icon=coucou`.
- `linux/nix/package.nix:91` `pname = "coucou"`; `:185-186,192` description; `:197-215` `meta` (homepage, changelog, license, `mainProgram = "coucou"`).
- `linux/nix/nixos-module.nix:5-6,18-22,51` option name `programs.coucou`, service `coucou-desktop-shortcut`.
- `relay/package.json:2` `coucou-relay`; `relay/wrangler.toml:1,3` (see section 4).
- `brain/package.json` (name/homepage/repository/bugs) and `brain/README.md` (Mac app description).

## 3. Tauri App ID & `.desktop` Portal Match

The ID `fr.louisraille.coucou` must be identical in: the Tauri identifier, `portal.rs` (`APP_ID`), and the `.desktop` file basename.
Wayland/GNOME/KDE portals match on the `.desktop` name, so they have to change together.
- `windows/src-tauri/tauri.conf.json:5` `"identifier": "fr.louisraille.coucou"`.
- `windows/src-tauri/src/portal.rs:45` `const APP_ID`.
- `linux/arch/PKGBUILD:66` installs `linux/arch/coucou.desktop` as `fr.louisraille.coucou.desktop`.
- `linux/arch/coucou.desktop`: no `StartupWMClass` line; add one matching the final ID if the compositor needs it.
- Autostart file `~/.config/autostart/Coucou.desktop` is named in `linux/nix/package.nix:124` (find where Rust writes it with `grep -rn "autostart" windows/src-tauri/src`).
- `.deb`/`.rpm` `.desktop` file is generated by Tauri from `productName` and `identifier`; check it after renaming.
- `windows/src-tauri/src/secrets.rs:9` keyring `SERVICE = "fr.louisraille.coucou"`; `:189` test service `fr.louisraille.coucou.test` (changing this orphans stored secrets).
- `windows/src-tauri/src/platform/linux_focus.rs:377` `REPLY_INTERFACE = "fr.louisraille.Coucou.Focus"`; tests `:535,538`.
- `windows/README.md:827` documents the match.
- Mac/iPhone IDs to drop: `relay/wrangler.toml:10,12` (`fr.louisraille.Coucou.push-type.liveactivity`, `fr.louisraille.Botan`), `brain/launchd/fr.louisraille.brain-ingest.plist:8`, `brain/src/cli.ts:2406-2412`, `brain/src/mochis.ts:1341` (`LAUNCHD_LABEL`), `scripts/dev-install.sh:17`, `scripts/cloud-test-build.sh:2,19-20,47,56`, `scripts/release.sh:84,111`, `scripts/test-nb-hook.py:26`, `scripts/test-session-title.py:24`, `docs/REMOTE.md:81`, `docs/AGENTS.md:70`, `docs/INTEGRATIONS.md:20`, `docs/IPHONE.md:92`.

## 4. Local Linux Paths & Hook Relay

Paths (`windows/src-tauri/src/platform/linux.rs`):
- `:26` `HOOK_EXE = "coucou-hook"`.
- `:42-44` `~/.config/coucou` (preferences, `sounds/`).
- `:47-51` `~/.local/share/coucou` (relay copy in `bin/`, inbox, log, Flow).
- `:101` `~/.cache/coucou` (GStreamer registry; test value `:1056`).
- `:204-214` `$XDG_RUNTIME_DIR/coucou.sock`.
- `:550,843,1101` gtk-layer-shell namespaces `coucou`, `coucou-mochi`, `coucou-pill`.
- `:977,1027` temp dir prefixes `coucou-rt-`, `coucou-priv-`.
- Other users of the same dirs: `log.rs:2` (`coucou.log`), `flow/store.rs:4`, `recap.rs:9`, `sounds.rs:4`, `speech/audio.rs:550` (`coucou-wav-*.wav`), `nix/package.nix:124-130,185-186`.
- Config temp suffix `.coucou-<pid>`: `settings.rs:445,1069`, `config_file.rs:346`, `whatsapp/prefs.rs:78`, `recap.rs:439`, `update.rs:381`.

Hook relay (`coucou-hook`, built from `windows/hook/`):
- `windows/hook/Cargo.toml:2,9`, `windows/hook/src/main.rs:1,25-27` (usage text), `windows/hook/src/statusline.rs:1`, `windows/hook/src/win.rs` (Windows pipe code, delete for Linux-only).
- `windows/src-tauri/src/agents.rs:21` `MARKER = "coucou-hook"` (used to find and remove our hook entries in other agents' configs: changing it orphans old installs); script bodies `:764,921,957`; tests `:1037,1081,1139-1140,1224,1323`.
- `windows/src-tauri/src/agent_hooks.rs:4,21,83,87`; `agy_approvals.rs:82,160`; `pipe.rs:1,13,23,43,79,298,507` (named-pipe path `\\.\pipe\coucou-<sid>` is Windows only); `session_window.rs:212-334` (process-tree names `coucou-hook`, `coucou-hook.exe`); `phone_link/mod.rs:14`, `phone_link/hub.rs:76`.
- Windows-only code to cut for Linux-only: `platform/windows.rs` (`HOOK_EXE`, `%LOCALAPPDATA%\Coucou`), `pipe.rs` Windows branch, `session_window.rs` Windows trees, `windows/dev/`.
- The Mac relay path `~/.claude/coucou/nb-hook` is mentioned in `agent_hooks.rs:21`.
- Relay (iPhone Live Activity Worker, not the hook relay): `relay/` entire dir (`wrangler.toml:3` `name = "coucou-relay"`, `src/`, `README.md`). It only serves the deleted iPhone app. Decide: delete the dir. Related Rust: `windows/src-tauri/src/phone_link/` (the Android link server and relay client).
- `docs/RELAY_DEPLOY.md`, `docs/RELAY_LINK.md` describe that relay.

## 5. Character ("Mochi") UI & Strings

About 2,100 lines mention "mochi" (case-insensitive) in 54 files under `windows/src` and `windows/*.html`. By weight:
- Strings: `windows/src/i18n/strings.json` (1,590; generated from the Mac xcstrings by `scripts/gen-strings.mjs`, which is now broken), `windows/src/i18n/extra.json` (80), `windows/src/whats-new/whats-new.json` (41).
- Character code: `windows/src/mochi/` — `engine.ts`, `outfits.ts`, `skins.ts`, `skin-outfits.ts`, `wardrobe.ts`, `minibots.ts`, `greeting.ts`, `desktop-logic.ts`; `windows/mochi.html`; `windows/src/desktop/main.ts`; `windows/src/upload/{canvas,sequence}.ts`.
- UI: `island/island.ts` (59), `pill/main.ts` (25), `hub/pages/room.ts` (23), `hub/hero.ts` (22), `island/desktop.ts` (19), `core/state.ts` (16), `core/bridge.ts` (16), `core/room.ts` (12), `settings/main.ts` (11), `recap/share.ts` (10), `views/wardrobe.ts` (8), `hub/shell.ts` (7), `core/closed.ts` (7), `views/whatsnew.ts` (6), `island/shortcuts.ts` (6), then 1-5 hits in `island/{update,phone-link,room,whatsapp,integrations}.ts`, `views/{views,update,launch,usage,spotify,yandex-music}.ts`, `core/{spotify,yandex-music,layout,shortcuts,pill-colors}.ts`, `hub/{search.ts,hub.css}`, `pill/pill.css`, `style.css`, `main.ts`, `i18n/i18n.ts`, `whats-new/whats-new.ts`.
- Rust: `windows/src-tauri/src/sounds.rs:1` ("Mochi's sounds"), `portal.rs`, `phone_link/hub.rs:1975` (reads `src/mochi/wardrobe.ts`) and `:2401` (`src/core/pills.ts`).
- Also see `community/mochis/` (shareable "Mochi" agent presets) and `brain/src/mochis.ts` (the "mochis" feature).
- Regenerate this list before the rename: `grep -rIic mochi windows/src windows/*.html | grep -v ':0$'`.

## 6. Upstream URLs & Update Checker

Update checker (`windows/src-tauri/src/update.rs`):
- `:8` comment, `:32` `RELEASES_URL = "https://api.github.com/repos/Louis-CFM/coucou/releases?per_page=30"`, `:34` `RELEASES_PAGE`.
- Allow-list: `allowed_url` (tests `:918-919`); fixtures `:813-851`; assert `:884`.
- Release tag scheme `windows-v*` / `linux-v*` / `android-v*` / `v*`: `update.rs` fixtures, `windows/src/whats-new/whats-new.ts:189` (`releasePage`), `windows/tests/whats-new.test.mjs:117,157-158`, `windows/tests/update.test.mjs:55`.
- Asset names `Coucou-Windows*.msi/.exe`, `Coucou-Linux-*.AppImage`: `update.rs:820-840`, `windows/scripts/pack.mjs`.
- Decide whether to keep a checker (needs a new repo/URL) or drop `update.rs`, `views/update.ts`, `island/update.ts`, `whats-new/*`.

Other upstream URLs:
- `windows/src/whats-new/whats-new.ts:196` `BOTAN_URL = "https://louisraille.fr/botan"`; `windows/src/views/whatsnew.ts:22`; `windows/src/core/layout.ts:221-222` (color map for `louisraille.fr`); `windows/src/recap/share.ts:33` footer "Coucou · github.com/Louis-CFM/coucou".
- `windows/README.md:24,25,421,777,827`.
- `linux/arch/PKGBUILD:11,36`; `linux/nix/package.nix:197-198`.
- `brain/package.json:14,17,20`, `brain/README.md:3`, `brain/tests/cloud.test.ts`, `brain/tests/cloud-client.test.ts`, `brain/tests/agents.test.ts`, `brain/brain.config.json:17` (`apps/coucou-cloud`).
- `docs/` (Mac, iPhone and Android site): `index.html`, `legal.html`, `privacy.html`, `terms.html`, `support.html`, `android.html`, `iphone.html`, `IPHONE.md:11,56,82`, `SPEC.md:150`. `louis-cfm.github.io` appears in `docs/IPHONE.md:56,82`, `docs/*.html`.
- `scripts/release.sh:154,171,176`.
- `tests/WhatsNewTests.swift:72`, `tests/MacUpdateTests.swift:16,19,52,105,107` (Mac-only).
- Copyright and credits: `docs/legal.html`, `docs/terms.html`, `docs/privacy.html` ("© 2026 Louis Raillé"), `windows/src-tauri/Cargo.toml:4` authors, `tauri.conf.json:52` copyright, `phone_link/mod.rs:1` ("Copyright (c) 2026 Rhytam Biswas ... see android/LICENSE"), and the `MIT` license field in `windows/Cargo.toml:8`, `linux/nix/package.nix:203`. There is no `LICENSE` file left, so add your own.

## 7. Leftovers outside the six groups (macOS, iPhone, Android only)

- `tests/*.swift` (about 60 Swift tests), `tests/fake_local_llm.py`.
- `scripts/test-*.sh` (Mac), `scripts/{release.sh,dev-install.sh,cloud-test-build.sh,render-outfits.sh,RenderOutfits.swift,test-weekly-recap.swift,community-mochis.py,measure-flow-subscription.py}`, `scripts/test-localization.py`.
- `brain/launchd/`, `brain/HANDOFF.md`, `brain/BACKLOG.md` (macOS LaunchAgent; the rest of `brain/` is Node and may be portable).
- `community/` (Mochi presets), `.gitattributes`, `.gitignore`.
- `docs/*.md` (`SPEC.md`, `INTEGRATIONS.md`, `ANDROID_*`, `BOTAN_LINK.md`, `IPHONE.md`, `REMOTE.md`, `VOICE.md`, `AGENTS.md`), written for the Mac app.

## Done: license removed

The repo has no `LICENSE` and no license fields: removed from `windows/Cargo.toml`, the two member `Cargo.toml` files, `brain/package.json`, `brain/README.md`, `linux/nix/package.nix`; `linux/arch/PKGBUILD` uses `license=("custom")` (makepkg requires the array). Still to do: the legal/credit text in `docs/*.html`, `docs/IPHONE.md:102`, and the `maintainers` block in `linux/nix/package.nix`.
