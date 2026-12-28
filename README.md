<div align="center">

# 🎮 Game Agent Skills

**24 built-in MIT AI Agent Skills + 46 curated open-source tools for game development (EN / 한국어)**

[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg?style=flat-square)](LICENSE)
[![Built-in Skills](https://img.shields.io/badge/Built--in%20Skills-24-3b82f6.svg?style=flat-square)](#-built-in-game-agent-skills-24-original-mit-skills)
[![Curated OSS](https://img.shields.io/badge/Curated%20OSS-46-f59e0b.svg?style=flat-square)](#-46-curated-open-source-links-directly-on-readme)
[![Languages](https://img.shields.io/badge/Languages-EN%20%7C%20한국어-8b5cf6.svg?style=flat-square)](README.ko.md)
[![Agents](https://img.shields.io/badge/Agents-Claude%20Code%20%C2%B7%20Antigravity%20%C2%B7%20Cursor%20%C2%B7%20Codex-111827.svg?style=flat-square)](#-1-minute-quick-start)

[**English**](README.md) · [**한국어 가이드**](README.ko.md) · [**Detailed Catalog (EN)**](docs/SKILLS_CATALOG.en.md) · [**상세 카탈로그 (KO)**](docs/SKILLS_CATALOG.ko.md) · [**Contributing**](CONTRIBUTING.md)

</div>

---

> [!TIP]
> **What is an AI Agent Skill?**  
> Each folder under `skills/` contains a lightweight `SKILL.md` playbook (YAML frontmatter + workflow + QA checklist + EN/KO prompts). Install once, and **Claude Code, Antigravity, Cursor, Codex, or Gemini CLI** follows the workflow automatically when you ask in plain English or Korean.

```mermaid
flowchart LR
    A["💬 Plain Prompt<br/>(EN / 한국어)"] --> B["🧠 Agent Picks<br/>SKILL.md (1 of 24)"]
    B --> C["🛠️ Design · Build<br/>(Systems · Art · Audio · Code)"]
    C --> D["🔍 QA & Audits<br/>(Feel · Perf · Access · License)"]
    D --> E["🚀 Ready to Ship<br/>(Trailer · Build · Store · NOTICE)"]
```

---

## ⚡ 1-Minute Quick Start

```bash
# Install all 24 built-in game skills
npx skills add johunsang/game-agent-skills

# Or install a single skill
npx skills add johunsang/game-agent-skills --skill game-combat-feel-qa

# Or install globally across projects
npx skills add johunsang/game-agent-skills --global

# Or clone & copy manually
git clone https://github.com/johunsang/game-agent-skills.git
cp -r game-agent-skills/skills/* ~/.agents/skills/    # Shared (Antigravity / Codex / multi-agent)
# or: cp -r game-agent-skills/skills/* ~/.claude/skills/   # Claude Code
# or: cp -r game-agent-skills/skills/* ~/.cursor/skills/   # Cursor
```

### Install as a Claude Code plugin (this fork)

This fork adds a `.claude-plugin/` manifest, so the 24 skills install as one plugin:

```text
/plugin marketplace add kyuuu410/game-agent-skills
/plugin install game-agent-skills@game-agent-skills
```

Plugins installed on your computer do not reach cloud sessions (claude.ai/code). For those, add this repository at `claude.ai/customize/plugins`, then start a new session.

---

## 📦 Built-in Game Agent Skills (24 Original MIT Skills)

All 24 skills are original, MIT-licensed, dependency-free, and include **English + Korean trigger descriptions**.

### Stage 1. Design · Systems · Balance · AI (6)

| Skill | Focus | Key Deliverable |
|---|---|---|
| [`game-design-loop`](skills/game-design-loop/SKILL.md) | Core loop, feel, difficulty, playtesting | Loop summary, feel knobs, playtest sheet |
| [`game-level-design-graybox`](skills/game-level-design-graybox/SKILL.md) | Sightlines, pacing, grayboxing, metrics | 4-beat layout, landmark & wayfinding QA |
| [`game-narrative-quest-structure`](skills/game-narrative-quest-structure/SKILL.md) | Branching quests, env storytelling, barks | State graph, soft-lock guards, crisp lines |
| [`game-economy-balance-sheet`](skills/game-economy-balance-sheet/SKILL.md) | Progression curves, sources/sinks, loot | Balance table, pity & exploit checks |
| [`game-procedural-gen-rules`](skills/game-procedural-gen-rules/SKILL.md) | Seeded RNG, constraints, solvability | Deterministic generator & BFS validator |
| [`game-ai-npc-behavior`](skills/game-ai-npc-behavior/SKILL.md) | FSM/BT, attack tokens, perception | Group coordination & dev debug overlay |

### Stage 2. Graphics · 3D · 2D · Motion · Audio (7)

| Skill | Focus | Key Deliverable |
|---|---|---|
| [`game-visual-critic-loop`](skills/game-visual-critic-loop/SKILL.md) | Target-driven screenshot iteration | Rubric score log & top-3 defect fixes |
| [`game-animation-rigging-pipeline`](skills/game-animation-rigging-pipeline/SKILL.md) | Hand poses, gait, BVH mocap, hair | Retargeting spec & dataset license gate |
| [`game-3d-pbr-asset-pipeline`](skills/game-3d-pbr-asset-pipeline/SKILL.md) | Poly budgets, PBR, LODs, glTF/FBX | Texel/roughness QA & Meshopt/KTX2 plan |
| [`game-shader-webgl-effects`](skills/game-shader-webgl-effects/SKILL.md) | Three.js/WebGL/WebGPU shaders & FX | Lightest-tier FX plan & 60fps budget |
| [`game-2d-pixel-craft`](skills/game-2d-pixel-craft/SKILL.md) | Virtual grid, integer scale, parallax | Palette lock, no-mixels & loop QA |
| [`game-ui-motion-polish`](skills/game-ui-motion-polish/SKILL.md) | HUD, menus, gamepad focus, easing | Focus map, curves & anti-slop UI review |
| [`game-audio-sfx-direction`](skills/game-audio-sfx-direction/SKILL.md) | Buses, ducking, SFX pools, loops | Priority mix, pitch jitter & clipping QA |

### Stage 3. Combat · Camera · Physics · Engineering (6)

| Skill | Focus | Key Deliverable |
|---|---|---|
| [`game-combat-feel-qa`](skills/game-combat-feel-qa/SKILL.md) | Telegraphs, hitboxes, hitstop, QA | 4-phase timing & 5-item scorecard |
| [`game-camera-juice-feel`](skills/game-camera-juice-feel/SKILL.md) | Damping, lookahead, trauma shake | Wall avoidance & motion-sickness toggle |
| [`game-physics-collision-tuning`](skills/game-physics-collision-tuning/SKILL.md) | Fixed timestep, CCD, layer matrix | Tunneling fixes, slopes & stability QA |
| [`game-multiplayer-netcode-basics`](skills/game-multiplayer-netcode-basics/SKILL.md) | Authority, prediction, interpolation | Bandwidth budget & reconnect recovery |
| [`game-save-state-architecture`](skills/game-save-state-architecture/SKILL.md) | Versioned schema, atomic writes | `tmp → bak → live` & migration tests |
| [`game-mobile-touch-perf`](skills/game-mobile-touch-perf/SKILL.md) | Thumb zones, notches, latency, thermals | `pointerdown` UX & 3-tier quality presets |

### Stage 4. Perf · Accessibility · License · Launch (5)

| Skill | Focus | Key Deliverable |
|---|---|---|
| [`game-perf-profiling-budget`](skills/game-perf-profiling-budget/SKILL.md) | `16.6ms`/`8.3ms`, draw calls, GC, leaks | p95 frame table & 5× restart leak test |
| [`game-accessibility-l10n`](skills/game-accessibility-l10n/SKILL.md) | Colorblind cues, remapping, i18n | Multi-channel cues & +35% text check |
| [`game-license-auditor`](skills/game-license-auditor/SKILL.md) | Code, asset & AI model license audit | Traffic-light table & `NOTICE` draft |
| [`game-trailer-capture-kit`](skills/game-trailer-capture-kit/SKILL.md) | 0s gameplay hook, 60fps clean capture | Beat sheet & `16:9` / `9:16` framing |
| [`game-release-store-kit`](skills/game-release-store-kit/SKILL.md) | Release build QA & clean store copy | Hardware gate, 5 shots & anti-slop copy |

---

## 🌐 46 Curated Open-Source Links (Directly on README)

All third-party links below point directly to their original public repositories (checked **2026-12-28**). Full notes, install snippets, and stars are in [`docs/SKILLS_CATALOG.en.md`](docs/SKILLS_CATALOG.en.md).

> **License Signal**: 🟢 Safe (`MIT`, `Apache-2.0`, `BSD`, `CC0`) · 🟡 Check Conditions (`Commons Clause` / dataset caveats) · 🔴 Reference Only (do not ship)

### A. Shared AI Agent Skills (6)

| Repo | License | Purpose / Install |
|---|---|---|
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 🟢 `MIT` | UI motion & animation polish (`npx skills@latest add emilkowalski/skills`) |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 🟢 `Apache-2.0` | Anti-slop frontend design audit (`npx skills add pbakaus/impeccable`) |
| [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) | 🟢 `MIT` | Remove 20+ cliché AI writing patterns (`npx skills add petergyang/no-ai-slop --skill no-ai-slop --global --yes`) |
| [achimala/dream-loop](https://github.com/achimala/dream-loop) | 🟢 `MIT` | Target-image → build → critic loop (`npx -y skills add achimala/dream-loop`) |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 🟢 `Apache-2.0` | Accessibility-tree native desktop automation (`npx skills add vercel-labs/agent-desktop`) |
| [morluto/rea](https://github.com/morluto/rea) | 🟢 `MIT` | Reverse-engineer shipped binaries/apps (`npx -y rea-agents doctor --client <client>`) |

### B. Game · Engine · Video · Cloud AI Skills (6)

| Repo | License | Purpose / Install |
|---|---|---|
| [MengTo/Skills](https://github.com/MengTo/Skills) | 🟢 `MIT` | Large playbook library for combat, interiors, landing & 3D (`npx skills add mengto/skills`) |
| [EpicGames/unreal-engine-skills-for-claude-code-plugin](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) | 🟢 `MIT` | Official Unreal Editor plugin for Claude Code |
| [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | 🟢 `MIT` | Pixel-art WebGL2 engine + AI skill (`npx skills add xikhar/pixelcore -g`) |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 🟢 `Apache-2.0` | HTML-to-video motion graphics & trailers framework |
| [cloudflare/skills](https://github.com/cloudflare/skills) | 🟢 `Apache-2.0` | Official Cloudflare Workers/DO/D1/R2/Sandbox agent skills |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 🟢 `BSD-3-Clause` | Chrome DevTools MCP for perf, LCP, a11y & memory debugging |

### C. 3D Assets · Animation · Character Pipelines (6)

| Repo | License | Purpose / Commercial Notes |
|---|---|---|
| [kevintngo/handcraft](https://github.com/kevintngo/handcraft) | 🟢 `MIT` | 64 dual-hand poses (UE, Blender, glTF) — tools, doors, ropes, crates |
| [na-bey/gait-motion](https://github.com/na-bey/gait-motion) | 🟢 `MIT` | Procedural walk/jog/transition motion math (Python sample) |
| [phongdaot/MocapAnything](https://github.com/phongdaot/MocapAnything) | 🟡 `MIT` *(caveats)* | Single-video → retargeted BVH. **Avoid `RMBG-1.4` & Truebones; verify before shipping** |
| [vibegameengine/mesh-2-hair](https://github.com/vibegameengine/mesh-2-hair) | 🟢 `MIT` | Convert block/volume hair meshes into hair strands |
| [azakhary/humanoit](https://github.com/azakhary/humanoit) | 🟢 `MIT` | Parametric character sculpting, strand hair & outfit editor |
| [directed-games/charbaby](https://github.com/directed-games/charbaby) | 🟢 `MIT` *(base `CC0`)* | Multi-photo rigged photoreal characters (WIP; test carefully) |

### D. Web Shaders · 3D · Physics · Motion Libraries (14)

| Repo | License | Purpose |
|---|---|---|
| [MengTo/threeui](https://github.com/MengTo/threeui) | 🟢 `MIT` | 3D web UI components & demos |
| [DavidHDev/canvas-ui](https://github.com/DavidHDev/canvas-ui) | 🟡 `MIT + Commons Clause` | Shatter/peel DOM shaders (OK in finished games; no standalone resale) |
| [shader-effects-inc/shaders](https://github.com/shader-effects-inc/shaders) | 🟢 `MIT` | 200+ pattern, glass, metal & light shader components |
| [paper-design/shaders](https://github.com/paper-design/shaders) | 🟢 `Apache-2.0` | Zero-dependency lightweight background shaders |
| [vercel-labs/vgpu](https://github.com/vercel-labs/vgpu) | 🟢 `MIT` | Shared GPU graphics code for browser & server |
| [lucasmarkes/hairline](https://github.com/lucasmarkes/hairline) | 🟢 `MIT` | Pointer-reactive line-art canvas visuals |
| [mrdoob/three.js](https://github.com/mrdoob/three.js) | 🟢 `MIT` | Industry-standard JavaScript 3D / WebGL / WebGPU library |
| [pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber) | 🟢 `MIT` | React renderer for Three.js |
| [pmndrs/drei](https://github.com/pmndrs/drei) | 🟢 `MIT` | Helpers & abstractions for React Three Fiber |
| [liabru/matter-js](https://github.com/liabru/matter-js) | 🟢 `MIT` | 2D rigid-body physics engine for the web |
| [darkroomengineering/lenis](https://github.com/darkroomengineering/lenis) | 🟢 `MIT` | Smooth scroll engine for interactive web showcases |
| [shuding/cobe](https://github.com/shuding/cobe) | 🟢 `MIT` | Lightweight WebGL globe visualization |
| [vasturiano/globe.gl](https://github.com/vasturiano/globe.gl) | 🟢 `MIT` | Three.js 3D globe data visualization layers |
| [tengbao/vanta](https://github.com/tengbao/vanta) | 🟢 `MIT` | Animated WebGL background effects |

### E. Open-Source Game Engines & Multiplayer (8)

| Repo | License | Purpose |
|---|---|---|
| [godotengine/godot](https://github.com/godotengine/godot) | 🟢 `MIT` | Full-featured open-source 2D/3D game engine |
| [bevyengine/bevy](https://github.com/bevyengine/bevy) | 🟢 `Apache-2.0` / `MIT` | Data-driven ECS game engine written in Rust |
| [phaserjs/phaser](https://github.com/phaserjs/phaser) | 🟢 `MIT` | Fast HTML5 2D game framework (Canvas & WebGL) |
| [pixijs/pixijs](https://github.com/pixijs/pixijs) | 🟢 `MIT` | High-performance 2D WebGL/WebGPU renderer |
| [BabylonJS/Babylon.js](https://github.com/BabylonJS/Babylon.js) | 🟢 `Apache-2.0` | Powerful 3D web game & rendering engine |
| [colyseus/colyseus](https://github.com/colyseus/colyseus) | 🟢 `MIT` | Authoritative Node.js/TypeScript multiplayer game server |
| [excaliburjs/Excalibur](https://github.com/excaliburjs/Excalibur) | 🟢 `BSD-2-Clause` | TypeScript 2D game engine |
| [kaplayjs/kaplay](https://github.com/kaplayjs/kaplay) | 🟢 `MIT` | Friendly JavaScript/TypeScript 2D game library |

### F. Reference-Only / Do Not Ship in Commercial Games (6)

| Repo | Status | Reason |
|---|---|---|
| [gokayfem/conceptual-smooth-rigging](https://github.com/gokayfem/conceptual-smooth-rigging) | 🔴 No License | Concept reference only — do not copy code |
| [scenario-labs/blender-plugin](https://github.com/scenario-labs/blender-plugin) | 🔴 `GPL-3.0` + Paid | Copyleft plus account & paid credits required |
| [MengTo/kage](https://github.com/MengTo/kage) | 🔴 No License | Viewing/inspiration only |
| [MengTo/towers](https://github.com/MengTo/towers) | 🔴 No Reuse Rights | Explicitly disallows reuse |
| [MengTo/sublevel-studio](https://github.com/MengTo/sublevel-studio) | 🔴 No Reuse Rights | Explicitly disallows reuse |
| [patch.gg/blendi/motion-lab](https://patch.gg/blendi/motion-lab) | 🔴 Unverified License | License text unverified |

---

## 🛠 Contributing & Validation

See [`CONTRIBUTING.md`](CONTRIBUTING.md). Before opening a PR:

```bash
python3 scripts/validate_skills.py
```

## License

All original skills, docs, and scripts in this repository are released under the [MIT License](LICENSE). Third-party projects linked above remain under their respective licenses.
