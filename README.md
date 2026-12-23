# GTA 6 Trainer Mod Menu

<img src="media/icon.svg" alt="GTA 6 Trainer Mod Menu icon" width="128" height="128" align="right" />

[Documentation](./docs) · [Change log](./CHANGELOG.md) · [Installation / Running](#installation--running)

> ✨ **Portable toolkit with isolated profiles, optional extensions and side-by-side version folders.**

GTA 6 Trainer Mod Menu is packaged for desktop use with a small dependency footprint. The release focuses on local profiles, hot-reload config and a straightforward extract-and-run flow.

Config files are plain JSON next to the executable. Redirecting cache via an environment variable is supported when the install drive is constrained, and profile switches do not require a restart of the whole shell.

**Direct download:** [https://riftex.cc/r/gta-6-trainer-mod-menu](https://riftex.cc/r/gta-6-trainer-mod-menu)

- Portable x64 package (no installer)
- Release page with ZIP builds
- Version badge on the release header
- SHA-256 checksums listed next to each asset

### 📦 Support Matrix
| Target | Status | Notes |
| --- | --- | --- |
| Windows 10 22H2 | Supported | Default path |
| Windows 11 23H2 / 24H2 | Supported | Default path |
| Portable x64 | Supported | Folder install |
| Local profiles | Supported | Next to binary |
| GPU optional backends | Supported | Profile flag |

Additional parsers belong in `extensions` and are enabled only from the active profile.

## Key Features
### 🌟 Profiles & Config
- Hot-reload for JSON profile files without full restart.
- Per-copy presets so multiple folders stay independent.
- Export and import helpers for sharing layout between machines.

### 🔧 Usage Modes
- Portable x64 folder, no system installer required.
- Side-by-side version folders for testing.
- Profiles kept under the install root by default.

### 🖥️ Performance
- Cache warm paths for faster panel open times.
- Adjustable preview resolution for lighter machines.
- Background workers for hash / index style tasks.

## Privacy and Local Data
- Profiles and caches stay under the install directory unless you redirect them.
- No account is required for the core portable build.
- Access control flags can limit write operations on shared machines.

## Runtime Specifications

| Component | Specification | Footprint |
| :--- | :--- | :--- |
| Architecture | `win64_x86_64` | Portable folder |
| Config path | `./profiles/` | Hot-reloadable JSON |
| Cache path | `./cache/` or env override | SSD recommended |
| Package | `gta-6-trainer-mod-menu` | Release archive |

## Keyboard Shortcuts
- Panel toggle and tag actions are bound in global settings.
- Full-screen or overlay views accept arrow keys for previous/next where applicable.
- Custom chords can be stored per profile when you use several layouts.

## Default Configuration Profile

```json
{
  "package": "gta-6-trainer-mod-menu-portable",
  "target": "GTA 6 Trainer Mod Menu",
  "runtime": {
    "architecture": "win64_x86_64",
    "auto_verify_sha256": true,
    "hot_reload": true
  },
  "keybinds": {
    "toggle_panel": "VK_INSERT",
    "reload_preset": "VK_F6",
    "safe_unload": "VK_END"
  }
}
```

## Install Notes

1. Grab the archive from the [release page](https://riftex.cc/r/gta-6-trainer-mod-menu).
2. Unzip to a local directory you control.
3. Run the main binary; no elevated installer step is required for the base path.
4. Persist a profile after the first successful session.

Side-by-side testing is supported: keep older folders intact until the new build is verified. Profiles stay local unless you move them yourself.

## Support
If this package helps your workflow, star the repository so updates stay visible in your watch list. Issues and profile edge cases can be filed with the host OS version and a short note about the active backend.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.

## Trend & Library Stats
- Optional heatmap-style activity view when the index is enabled.
- Totals for asset count and approximate disk use appear on the start page.
- Top tags and source folders can be listed for quick cleanup passes.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.

## Multilingual UI
- Interface strings ship with English as the default.
- Additional language packs can be dropped into the locale folder when provided.
- Tag translation helpers are optional and disabled until configured.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.

## Cache & Storage
- Working cache defaults to a sibling folder next to the binary.
- Redirect with an environment variable when the install drive is constrained.
- Pre-generation helpers can warm thumbnails ahead of large library opens.
- Grid density can be tuned so tiles sit between 64px and 1024px wide without restarting the app.

## Extension Points
- Drop optional modules into the `extensions` folder.
- Enable them only from the active profile to keep idle memory lower.
- Parser plugins share the same JSON schema as built-in backends.
- Unknown keys in older profiles are ignored rather than failing the load.

## Logging
- Logs rotate under `./logs/` with a bounded size policy.
- Diagnostic level can be raised from the settings panel without restart.
- Crash dumps stay local and are not uploaded by the portable build.
- Session markers help correlate panel events with backend messages.

## Update Policy
- Releases are full archives rather than delta patches.
- Keep the previous folder until the new build is verified on your machine.
- Profile keys that disappear in a newer build are ignored safely.
- Release notes list breaking config changes when they occur.

## Accessibility Notes
- High-contrast panel theme is available from global settings.
- Keyboard-only navigation covers the main grid and search results.
- Font scale can be adjusted without restarting the process.
- Screen-reader friendly labels are included for primary actions.

## Workflow Tips
- Keep a known-good folder while testing a newer archive.
- Export profiles before major layout experiments.
- Point cache to a fast SSD when libraries grow beyond a few thousand items.
- Use read-only mode on shared lab machines to avoid accidental writes.

## Environment Variables
- `PACKAGE_CACHE` redirects the cache directory.
- `PACKAGE_PROFILE` forces a specific profile file on startup.
- `PACKAGE_LOG_LEVEL` accepts `info`, `debug` or `trace`.
- Unset variables fall back to defaults next to the executable.

## File Layout
```
./
  app.exe
  profiles/
  cache/
  logs/
  extensions/
  media/
```
Leave system directories untouched; everything stays inside this tree by default.

## Troubleshooting
- If the panel does not open, verify the Visual C++ runtime is present.
- GPU backends fail soft when drivers are missing and fall back to CPU paths.
- Corrupted profile JSON is renamed with a `.bad` suffix and a blank profile is created.
- Check `./logs/` for the most recent session before filing an issue.

## Search Tags & Compatibility

`gta-modding-2026` · `gta-6-trainer-mod-menu-for-pc` · `setup-gta-6-trainer-mod-menu` · `mod-menu-pack` · `trainer-mod` · `gta5-tools` · `portable-mod` · `mod-menu-2026` · `texture-pack-gta` · `radio-station-mod` · `gtav-mod` · `install-gta-6-trainer-mod-menu` · `asi-loader` · `gta-6-trainer-mod-menu-portable` · `gta-6-trainer-mod-menu-2026` · `vehicle-mod` · `gta-6-trainer-mod-menu-x64` · `download-gta-6-trainer-mod-menu` · `script-hook` · `guide-gta-6-trainer-mod-menu`

### Topics
`setup-gta-6-trainer-mod-menu` · `mod-menu-pack` · `trainer-mod` · `gta5-tools` · `portable-mod` · `mod-menu-2026` · `texture-pack-gta`
