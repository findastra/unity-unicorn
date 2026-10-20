# world-spawn-tool 0.2.0: a fresh skeleton from VCC's World template, gh from Python (2026-10-19, merged 2026-12-02)

Astra's rule since 2026-10-18: a new world starts fresh from VRChat Creator Companion's World template and never
copies another world. world-spawn-tool's step 3 still copied a reference world, so 0.2.0 changed it before the next
world (Mommy's World).

The line #24 added to AGENTS.md, word for word (AGENTS.md takes no change notes since 2026-11-12):

world-spawn-tool 0.2.0: step 3 builds from VCC's World template and the cached SDK (no `--reference`; a new world never copies another), and gh from Python falls back to the public API or prints the shell command, with Claude Opus 5.5 (`claude-opus-5-5`), 2026-10-19. Never add a token workaround.

- The rule in that line stays in AGENTS.md as a bullet under "Tools, tricks and tool panels".
- `scripts/world-spawn-tool/`: step 3 from the template and the SDK zips in VCC's `Repos` cache, `--reference` gone,
  `--apply` into a fresh clone with no Unity project yet, a warning when `--dest-root` is too deep, and the gh
  fallbacks. Tests: 24, offline.
- `docs/world-spawn-tool-20261018.md`, `tools/world-spawn-tool-20261018.json`, the page's catalog copy, README and
  `docs/publications-20261008.md` say the same.

Made with Claude Opus 5.5 (`claude-opus-5-5`), 2026-10-19, in findastra/unity-unicorn#24. Rebuilt on main with Claude
Opus 5.5 (`claude-opus-5-5`), 2026-12-02 (card 511 P1, agent workflow fixes): only AGENTS.md conflicted.
