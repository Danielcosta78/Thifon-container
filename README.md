# Typhoon Container Port: Photoreal Chest Cam

https://danielcosta78.github.io/Thifon-container/template/typhoon-container-terminal/index.html

Version 1.1.0 · web output · three.js, webgl, glsl, canvas2d, css, web-audio

A first-person three.js scene built to pass for real night footage: a container port in a typhoon through a chest-strapped action cam, with the lookdev loop that got it there.

## Preview

Double-click `preview/index.html` to open the sample in your browser. It works offline and needs nothing installed: the sample's code, three.js and fonts are built into that one page.

`preview/` comes with the ZIP download from https://skillbay.dev/skills/typhoon-container-terminal. The SkillBay CLI installs the skill without it; the live demo on that page is the same sample.

## Use it with your agent

1. Copy this folder into your agent's skills directory, keeping its structure: `~/.claude/skills/typhoon-container-terminal/` for Claude Code, or see https://skillbay.dev/install for other agents. The SkillBay CLI does this for you.
2. Ask your agent to use the skill with your brief. It reads `SKILL.md` first and adapts the template to your project.

## Make it yours

- `template/typhoon-container-terminal/` is the source of the sample and what your agent edits. Change its config and copy, not its safety rules.
- The template's scripts are ES modules and it loads three.js from `/vendor/three/` through an import map and fonts from `/vendor/fonts/`, so it runs from a web server in your project, not from disk. Install those dependencies (for example `npm install three@0.186.1`, any open-licensed fonts) or update the paths.
- Nothing in this package runs during installation. Review scripts before running them.

## Contents

- `SKILL.md`: the agent instructions. Start here.
- `references/`: design and implementation notes the instructions point to.
- `preview/` (ZIP download only): `index.html`, the sample as one page that opens offline, and `THIRD-PARTY-NOTICES.txt` with the licenses of what it embeds.
- `template/typhoon-container-terminal/`: the reference implementation that produced the public sample.
- `template/_shared/stage.js`: the shared clock (interactive loop, reduced motion, frame-exact capture hook).
- `template/_shared/xr.js` and `xr-runtime.js` (minified): the VR button and runtime.
- `scripts/capture.mjs`: optional export helper. It drives `window.__SKILLBAY__.seek(t)` in a page you serve and writes a poster, an MP4 or a PNG.

## License

Code and instructions: MIT (see LICENSE.txt). The sample copy, brands and figures in the template are fictional placeholders. The fonts and three.js built into `preview/` keep their own licenses (see `preview/THIRD-PARTY-NOTICES.txt`).

---

[Typhoon Container Port: Photoreal Chest Cam](https://skillbay.dev/skills/typhoon-container-terminal) is an Agent Skill for Claude Code, Codex, Cursor and other coding agents, from [SkillBay](https://skillbay.dev). The live demo and install steps are on its page.
