# hairline

The two [Hairline](https://hairline.lucasmarkes.com/skills) skills by Lucas Marques, packaged as a Claude Code plugin. Both draw isometric line figures that answer the pointer, on Hairline's engine and to its ten rules, and hand each one over as a single HTML file with no dependencies.

| Skill | Command | What it does |
| --- | --- | --- |
| `hairline-create` | `/hairline:hairline-create <idea>` | Offers two or three concepts for the idea, builds the one you pick, checks it, and writes `hairline-<name>.html` |
| `hairline-adopt` | `/hairline:hairline-adopt <file.svg> [gesture]` | Reads an SVG (icon, logo, illustration), then hands it to `hairline-create` to rebuild as a figure |

Both skills also trigger on their own when you ask for a Hairline figure.

## Install

```shell
/plugin install hairline --marketplace freightCognition/linehaulai-claude-marketplace
```

Or, with the marketplace already added:

```shell
/plugin install hairline@linehaulai-claude-marketplace
```

## Requirements

- **Node** runs `build.mjs`, `validate.mjs`, `look.mjs` and `read.mjs`. Without Node the skill assembles the page by hand and checks it by reading.
- **A browser check.** The first time `look.mjs` (or `read.mjs`, for an SVG) runs, it installs `playwright-core@1` with `npm` into a cache folder outside the plugin: `~/Library/Caches/hairline-look` on macOS, `$XDG_CACHE_HOME/hairline-look` or `~/.cache/hairline-look` on Linux, `%LOCALAPPDATA%\hairline-look` on Windows. Set `HAIRLINE_LOOK_CACHE` to use another folder. It uses your installed Chrome, or Playwright's Chromium when there is none.

Figures, pages and screenshots are written to your working directory, never into the plugin.

## Source

Copied from [`lucasmarkes/hairline`](https://github.com/lucasmarkes/hairline) `skills/` at commit `034f4bf` (2026-11-13), package version 0.5.1. The only change is in the two `SKILL.md` files: slash commands are spelled with the plugin namespace (`/hairline:hairline-create`, `/hairline:hairline-adopt`), since plugin skills are namespaced. Everything else, including `kernel.js` and `bench.html`, is byte-for-byte upstream. `hairline-create` checks the kernel's sha256, so do not edit it.

To update, copy the upstream `skills/` folder over `skills/`, apply the namespace edit again, and bump `version` in `.claude-plugin/plugin.json` and the marketplace entry.

## License

MIT, © 2026 Lucas Marques. See [LICENSE](LICENSE).
