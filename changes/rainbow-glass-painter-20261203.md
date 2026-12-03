# rainbow-glass-painter (0.5.6-20261203)

- New world tool **rainbow-glass-painter**: cut-crystal glass for a group of surfaces, made for The Rainbow Maker. Unity:
  Tools › Unity Unicorn › rainbow-glass-painter › Make selection crystal puts one shared `UnityUnicorn/RainbowGlass`
  material on every renderer under the selection (Undo restores the old ones). Blender: the same crystal as three Glass
  BSDFs, with FBX export and check renders. Code `scripts/unity-editor/rainbow-glass-painter-20261203.cs` and `.shader`,
  `scripts/rainbow-glass-painter/rainbow-glass-painter-20261203.py`; catalog `tools/rainbow-glass-painter-20261203.json`;
  guide `docs/rainbow-glass-painter-20261203.md`.
- Listed on the page as a tool on main (Native tools · 88; #28 had it in the not-merged list), with a tool
  library card (41), in `pet.json` L1 tools and the world side, in the made-by rows (on main) and in the tool categories
  as a **painter** in the "props and pickups" group. Its name already ends in its category word, so it has no rename row.

Made with Claude Fable 5.1 (`claude-fable-5-1`), 2026-10-23, as `rainbow-maker-tool` (findastra/unity-unicorn#28),
after Astra asked for "a tool that creates the glass texture thing for a group of surfaces like the crystal".

Astra's answer to the 2026-12-02 question deck, question 16 (2026-12-03, "All recommended"): the tool is
`rainbow-glass-painter`, category painter. Rebuilt on main under that name with Claude Opus 5.5 (`claude-opus-5-5`),
2026-12-03 (card 511, agent workflow fixes): every file, the Unity menu, class, shader (`UnityUnicorn/RainbowGlass`),
folder (`Assets/UnityUnicorn/RainbowGlassPainter`) and material file take the new name; British spellings in its
comments and guide became American; nothing else in the code changed. The page row's description and the catalog
description were shortened to fit the tool library card (25 to 50 words).

Tests: `node --test test/*.mjs`, 83 tests: 81 pass, 1 skipped, 1 fails, the same one that fails on main (the page's
assets rows). The Blender script parses (Python `ast`). Unity was not opened.
