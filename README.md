# RG DS Plus / BananaOS Dev Skills

A portable **Agent Skill** for developing, porting, debugging, and packaging native
applications on the **Anbernic RG DS Plus** running **BananaOS**.

The notes are distilled from three real applications built for this handheld:

- **Manganana** — dual-panel manga reader (DRM/EGL, RTL pages, source adapters)
- **Bilinana** — Bilibili client (SDL2/KMSDRM, libmpv, GPU compositor)
- **Qmunana** — QQ Music client (dual SDL windows, ALSA, lid guard, QR login)

**Languages:** English | [简体中文](README.zh-CN.md)

> The README is bilingual. The skill body itself is written in Chinese, with English
> technical terms kept as-is. It is intentionally concrete: paths, ioctls, environment
> variables, keycodes, failure modes, and commands.

---

## Why this exists

Most Linux handheld advice assumes a desktop: X11/Wayland, PulseAudio, a single display,
plenty of RAM, and hardware video decode. The RG DS Plus breaks all of those assumptions:

- two independent 1024×768 DSI panels, with `banana-ui` owning DRM master until launch;
- no Wayland/X, no PulseAudio, ALSA `hw:1` is exclusive;
- 1 GB RAM and no working hardware video decoder;
- panel power, backlight, lid behavior, and volume keys managed by BananaOS daemons;
- a 90°-rotated input/touch coordinate space on some apps.

This skill collects the non-obvious parts so the next agent does not rediscover them by
crashing on the device.

## What the skill covers

| Area | Highlights |
| --- | --- |
| Hardware / OS baseline | RK3568, 2×1024×768, 1 GB RAM, BananaOS 0.6.0, kernel `7.2.7-banana` |
| Launch & DRM | Ports/Store launch, `banana-ui` master handoff, `SDL_KMSDRM_FIRST=DSI-2`, EGL-before-`SET_MASTER` |
| Dual panels | DSI-1 bottom / DSI-2 top, flip batching, `drm_event.length`, backlight `bl_power` |
| Rendering | SDL2 KMSDRM and DRM/EGL/GBM paths, 4096 / 24 MiB texture guards, windowed list caches |
| Audio / video | libmpv `vo=null`, ALSA exclusivity, DASH `audio-add` after `FILE_LOADED`, STOP vs EOF |
| Input | `retrogame_joypad` keycodes (A/B reversed), Goodix touch, stale ABS coordinates |
| Build | Zig 0.17.1, `aarch64-linux-gnu.2.41`, `-Isrc` not `-I.`, static libwebp, `$ORIGIN` rpath |
| Memory | paging, by-value capture in workers, LRU limits, deep-resume behavior |
| Packaging | `VERSION` single source, Store layout, `launch.sh`, `YourApp-X.Y.Z-aarch64.zip` |
| Debugging | log locations, headless screenshots, `BILIRGDS_*` switches, power measurement |
| Failure table | 24 symptom → cause → fix rows (black panel, EGL_BAD_MATCH, OOM, QR cache, …) |
| Libraries | SDL2, libdrm, Mesa/EGL/GBM, libmpv, FFmpeg, libass, FreeType, libwebp, OpenSSL, … |

## Compatibility

- **DeepSeek Harness (DSH):** authored and verified against `0.3.0-rc.1`. The skill is
  plain Markdown + YAML frontmatter, so later 0.3.x releases should load it unchanged.
- **Other Agent Skills hosts:** copy the folder into the host's skills directory
  (for example `.claude/skills/`) or point the agent at `SKILL.md`.
- **No runtime dependencies, no build step, no network access.** It is documentation,
  not a plugin.

## Installation

### DSH — global (recommended)

```sh
git clone https://github.com/Majirefy/RG-DS-Plus-BananaOS-Dev-Skills.git
mkdir -p ~/.dsh/skills
cp -R RG-DS-Plus-BananaOS-Dev-Skills/skills/rgds-bananaos-dev ~/.dsh/skills/
```

DSH discovers user skills in `~/.dsh/skills`. Start a new session and the skill appears
as `rgds-bananaos-dev`.

### DSH — project-local

```sh
mkdir -p .dsh/skills
cp -R RG-DS-Plus-BananaOS-Dev-Skills/skills/rgds-bananaos-dev .dsh/skills/
```

Project-local skills take precedence over global ones for that repository.

### Claude Code / other hosts

```sh
mkdir -p .claude/skills
cp -R RG-DS-Plus-BananaOS-Dev-Skills/skills/rgds-bananaos-dev .claude/skills/
```

For any other agent, the contract is simple: a directory containing `SKILL.md` with
`name` and `description` frontmatter.

### Verify

```sh
head -5 ~/.dsh/skills/rgds-bananaos-dev/SKILL.md
```

In DSH, open a session and check that `rgds-bananaos-dev` is listed in the skill catalog.
The skill has no executable code, so there is nothing else to enable.

## When it triggers

The description is written for automatic routing. Typical prompts:

- “The bottom screen is black but the top one works — debug it.”
- “Port this SDL2 app to the RG DS Plus / BananaOS.”
- “Why does playback pause when I switch tracks?”
- “Cross-compile this C++ project for `aarch64-linux-gnu.2.41` with Zig.”
- “Package the app for the BananaOS Store.”
- “The app runs but the touch coordinates are rotated.”

## Repository layout

```text
.
├── README.md
├── README.zh-CN.md
├── LICENSE
└── skills/
    └── rgds-bananaos-dev/
        └── SKILL.md
```

## Maintaining this skill

- Keep facts **reproducible**: include the command, path, ioctl, or log line that proves
  the claim. Avoid “it works on my device” without the OS/kernel version.
- Update the baseline when BananaOS, the kernel, the Store layout, or the panel wiring
  changes. The current baseline is BananaOS 0.6.0 / kernel `7.2.7-banana`.
- Distinguish **hardware facts** from **application-specific workarounds**. A workaround
  for one app is not automatically a platform rule.
- Never add cookies, tokens, QR payloads, or user data. Logs in examples must be redacted.
- Re-test on the device before changing a “known limitation” into a guarantee.

## Scope and limitations

- Unofficial and community-maintained; not affiliated with Anbernic or BananaOS.
- Targets native C/C++ applications (SDL2, DRM/EGL, libmpv). Android apps, Godot/Unity
  packaging, and PortMaster-specific metadata are out of scope.
- Some behavior is app-specific (for example Qmunana's lid guard or Bilinana's compositor)
  and is marked as such in the skill.
- Hardware revisions and future BananaOS releases may invalidate specific paths. Prefer
  the failure table's diagnostic method over memorizing a single fix.

## Credits

Built from the engineering notes of
[Manganana](https://github.com/Majirefy/Manganana),
[Bilinana](https://github.com/Majirefy/Bilinana), and
[Qmunana](https://github.com/Majirefy/Qmunana). Those projects remain the reference
implementations; this repository is the reusable, platform-level summary.

## License

MIT — see [LICENSE](LICENSE).
