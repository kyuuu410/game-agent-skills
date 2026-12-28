<div align="center">

# 🎮 Game Agent Skills

**내장 MIT 게임 AI 스킬 24종 + 검증된 외부 오픈소스 도구 46종 (한국어 & English)**

[![License: MIT](https://img.shields.io/badge/License-MIT-22c55e.svg?style=flat-square)](LICENSE)
[![내장 스킬](https://img.shields.io/badge/내장%20스킬-24종-3b82f6.svg?style=flat-square)](#-내장-게임-ai-스킬-24종-100-자체-제작--mit)
[![외부 오픈소스](https://img.shields.io/badge/외부%20오픈소스-46종-f59e0b.svg?style=flat-square)](#-외부-오픈소스-링크-46종-메인에서-바로-보기)
[![지원 언어](https://img.shields.io/badge/언어-한국어%20%7C%20EN-8b5cf6.svg?style=flat-square)](README.md)
[![호환 에이전트](https://img.shields.io/badge/Agents-Claude%20Code%20%C2%B7%20Antigravity%20%C2%B7%20Cursor%20%C2%B7%20Codex-111827.svg?style=flat-square)](#-1분-빠른-시작)

[**English**](README.md) · [**한국어 가이드**](README.ko.md) · [**상세 카탈로그 (KO)**](docs/SKILLS_CATALOG.ko.md) · [**Detailed Catalog (EN)**](docs/SKILLS_CATALOG.en.md) · [**기여 가이드**](CONTRIBUTING.md)

</div>

---

> [!TIP]
> **AI 에이전트 스킬(Skill)이란?**  
> `skills/` 아래의 각 폴더는 가벼운 `SKILL.md` 매뉴얼(YAML 머리말 + 작업 절차 + 검수 체크리스트 + 한·영 예시 프롬프트)입니다. 한 번 설치하면 **Claude Code, Antigravity, Cursor, Codex, Gemini CLI**에 평소 말투로 시켜도 전문가 순서대로 작업합니다.

```mermaid
flowchart LR
    A["💬 자연어 요청<br/>(한국어 / English)"] --> B["🧠 맞는 SKILL.md<br/>자동 선택 (24종)"]
    B --> C["🛠️ 설계 · 제작<br/>(기획 · 아트 · 사운드 · 코드)"]
    C --> D["🔍 검수 & 감사<br/>(타격감 · 성능 · 접근성 · 라이선스)"]
    D --> E["🚀 출시 준비<br/>(트레일러 · 빌드 · 스토어 · NOTICE)"]
```

---

## ⚡ 1분 빠른 시작

```bash
# 내장 게임 스킬 24종 한 번에 설치
npx skills add johunsang/game-agent-skills

# 원하는 스킬 1개만 설치
npx skills add johunsang/game-agent-skills --skill game-combat-feel-qa

# 전역 설치 (모든 프로젝트 공용)
npx skills add johunsang/game-agent-skills --global

# 수동 클론 & 복사
git clone https://github.com/johunsang/game-agent-skills.git
cp -r game-agent-skills/skills/* ~/.agents/skills/    # 공용 (Antigravity / Codex / 멀티 에이전트)
# 또는: cp -r game-agent-skills/skills/* ~/.claude/skills/   # Claude Code
# 또는: cp -r game-agent-skills/skills/* ~/.cursor/skills/   # Cursor
```

### Claude Code 플러그인으로 설치 (이 포크)

이 포크에는 `.claude-plugin/` 매니페스트가 들어 있어서 스킬 24종을 플러그인 하나로 설치할 수 있습니다.

```text
/plugin marketplace add kyuuu410/game-agent-skills
/plugin install game-agent-skills@game-agent-skills
```

내 컴퓨터에 설치한 플러그인은 클라우드 세션(claude.ai/code)에 적용되지 않습니다. 클라우드에서 쓰려면 `claude.ai/customize/plugins`에서 이 저장소를 추가한 뒤 새 세션을 시작하세요.

---

## 📦 내장 게임 AI 스킬 24종 (100% 자체 제작 · MIT)

모든 스킬은 외부 유료 서비스에 종속되지 않으며, **한국어·영어 트리거**가 모두 들어 있습니다.

### 1단계. 기획 · 레벨 · 밸런스 · AI (6종)

| 스킬 | 다루는 분야 | 주요 산출물 |
|---|---|---|
| [`game-design-loop`](skills/game-design-loop/SKILL.md) | 핵심 루프·조작감·난이도·플레이테스트 | 루프 요약, 조작 변수, 플레이테스트 시트 |
| [`game-level-design-graybox`](skills/game-level-design-graybox/SKILL.md) | 시선 유도·페이싱·그레이박싱·스케일 | 4비트 배치, 랜드마크·길찾기 QA |
| [`game-narrative-quest-structure`](skills/game-narrative-quest-structure/SKILL.md) | 분기 퀘스트·환경 스토리텔링·대사 | 상태 전이표, 소프트락 방지, 짧은 대사 |
| [`game-economy-balance-sheet`](skills/game-economy-balance-sheet/SKILL.md) | 성장 곡선·재화 획득/소모·드랍 확률 | 밸런스 시트, 천장·악용 점검 |
| [`game-procedural-gen-rules`](skills/game-procedural-gen-rules/SKILL.md) | 시드 RNG·제약조건·클리어 검증 | 결정론적 생성기·BFS 검증 규칙 |
| [`game-ai-npc-behavior`](skills/game-ai-npc-behavior/SKILL.md) | FSM/행동트리·공격 토큰·감지 | 분대 간격 조정·디버그 오버레이 |

### 2단계. 그래픽 · 3D · 2D · 모션 · 사운드 (7종)

| 스킬 | 다루는 분야 | 주요 산출물 |
|---|---|---|
| [`game-visual-critic-loop`](skills/game-visual-critic-loop/SKILL.md) | 목표 시안 대비 스크린샷 반복 개선 | 점수 로그·핵심 결함 3개 수정 루프 |
| [`game-animation-rigging-pipeline`](skills/game-animation-rigging-pipeline/SKILL.md) | 손 포즈·보행·BVH 모캡·헤어 | 리타겟팅 규격·데이터 라이선스 검문 |
| [`game-3d-pbr-asset-pipeline`](skills/game-3d-pbr-asset-pipeline/SKILL.md) | 폴리곤 예산·PBR·LOD·glTF/FBX | 러프니스/텍셀 QA·Meshopt/KTX2 계획 |
| [`game-shader-webgl-effects`](skills/game-shader-webgl-effects/SKILL.md) | Three.js/WebGL/WebGPU 셰이더·FX | 경량 우선 레이어·60fps 예산 점검 |
| [`game-2d-pixel-craft`](skills/game-2d-pixel-craft/SKILL.md) | 가상 해상도·정수 배율·패럴랙스 | 팔레트 잠금·믹셀 제거·루프 QA |
| [`game-ui-motion-polish`](skills/game-ui-motion-polish/SKILL.md) | HUD·메뉴·패드 포커스·이징 | 포커스 지도·곡선·AI 티 제거 검수 |
| [`game-audio-sfx-direction`](skills/game-audio-sfx-direction/SKILL.md) | 오디오 버스·덕킹·효과음 풀·루프 | 우선순위 믹스·변형 풀·클리핑 QA |

### 3단계. 전투 · 카메라 · 물리 · 엔지니어링 (6종)

| 스킬 | 다루는 분야 | 주요 산출물 |
|---|---|---|
| [`game-combat-feel-qa`](skills/game-combat-feel-qa/SKILL.md) | 예고·히트박스·히트스톱·QA | 공격 4단계 타이밍·5항목 점수표 |
| [`game-camera-juice-feel`](skills/game-camera-juice-feel/SKILL.md) | 감쇠 추적·룩어헤드·트라우마 쉐이크 | 벽 끼임 방지·멀미 완화 설정 |
| [`game-physics-collision-tuning`](skills/game-physics-collision-tuning/SKILL.md) | 고정 타임스텝·CCD·레이어 매트릭스 | 터널링 방지·경사면·안정성 QA |
| [`game-multiplayer-netcode-basics`](skills/game-multiplayer-netcode-basics/SKILL.md) | 권한 서버·예측·보간·재접속 | 대역폭 예산·패킷 손실 테스트 |
| [`game-save-state-architecture`](skills/game-save-state-architecture/SKILL.md) | 버전 스키마·원자적 쓰기·복구 | `tmp → bak → live`·마이그레이션 테스트 |
| [`game-mobile-touch-perf`](skills/game-mobile-touch-perf/SKILL.md) | 엄지 영역·노치·지연·발열 최적화 | `pointerdown` UX·3단계 품질 프리셋 |

### 4단계. 성능 · 접근성 · 라이선스 · 출시 (5종)

| 스킬 | 다루는 분야 | 주요 산출물 |
|---|---|---|
| [`game-perf-profiling-budget`](skills/game-perf-profiling-budget/SKILL.md) | `16.6ms`/`8.3ms`·드로우콜·GC·누수 | p95 프레임표·5회 재시작 누수 점검 |
| [`game-accessibility-l10n`](skills/game-accessibility-l10n/SKILL.md) | 색약 큐·키 리매핑·다국어 | 다채널 신호·+35% 문자열 넘침 QA |
| [`game-license-auditor`](skills/game-license-auditor/SKILL.md) | 코드·에셋·AI 모델 라이선스 감사 | 신호등 분류표·`NOTICE` 고지문 초안 |
| [`game-trailer-capture-kit`](skills/game-trailer-capture-kit/SKILL.md) | 0초 실플레이 훅·60fps 클린 촬영 | 구성표·`16:9` / `9:16` 동시 구도 |
| [`game-release-store-kit`](skills/game-release-store-kit/SKILL.md) | 출시 빌드 QA·스토어 소개문 | 하드웨어 검문·캡처 5장·AI 티 제거 문구 |

---

## 🌐 외부 오픈소스 링크 46종 (메인에서 바로 보기)

원본 저장소와 라이선스를 직접 확인한 **46개 공개 프로젝트**입니다(확인일: **2026-12-28**). 자세한 설치법과 별 수는 [`docs/SKILLS_CATALOG.ko.md`](docs/SKILLS_CATALOG.ko.md)에 있습니다.

> **라이선스 신호등**: 🟢 사용 가능 (`MIT`, `Apache-2.0`, `BSD`, `CC0`) · 🟡 조건 확인 (`Commons Clause` / 데이터 주의) · 🔴 참고 전용 (상업 게임에 넣지 말 것)

### A. 공용 AI 에이전트 스킬 (6종)

| 저장소 | 사용권 | 용도 / 설치 |
|---|---|---|
| [emilkowalski/skills](https://github.com/emilkowalski/skills) | 🟢 `MIT` | UI 모션·애니메이션 설계/검수 (`npx skills@latest add emilkowalski/skills`) |
| [pbakaus/impeccable](https://github.com/pbakaus/impeccable) | 🟢 `Apache-2.0` | AI 티 나는 프론트엔드 디자인 감사·개선 (`npx skills add pbakaus/impeccable`) |
| [petergyang/no-ai-slop](https://github.com/petergyang/no-ai-slop) | 🟢 `MIT` | AI 글 버릇 20여 패턴 제거 (`npx skills add petergyang/no-ai-slop --skill no-ai-slop --global --yes`) |
| [achimala/dream-loop](https://github.com/achimala/dream-loop) | 🟢 `MIT` | 목표 시안 → 구현 → 비평 반복 루프 (`npx -y skills add achimala/dream-loop`) |
| [vercel-labs/agent-desktop](https://github.com/vercel-labs/agent-desktop) | 🟢 `Apache-2.0` | 접근성 트리 기반 네이티브 데스크톱 앱 제어 (`npx skills add vercel-labs/agent-desktop`) |
| [morluto/rea](https://github.com/morluto/rea) | 🟢 `MIT` | 배포된 실행 파일·앱·패키지 역분석 (`npx -y rea-agents doctor --client <클라이언트>`) |

### B. 게임 · 엔진 · 영상 · 클라우드 AI 스킬 (6종)

| 저장소 | 사용권 | 용도 / 설치 |
|---|---|---|
| [MengTo/Skills](https://github.com/MengTo/Skills) | 🟢 `MIT` | 전투·실사 실내·랜딩·3D 작업 설명서 대규모 모음 (`npx skills add mengto/skills`) |
| [EpicGames/unreal-engine-skills-for-claude-code-plugin](https://github.com/EpicGames/unreal-engine-skills-for-claude-code-plugin) | 🟢 `MIT` | 에픽게임즈 공식 Claude Code 언리얼 편집기 플러그인 |
| [xikhar/pixelcore](https://github.com/xikhar/pixelcore) | 🟢 `MIT` | 내장 WebGL2 도트 엔진 + AI 스킬 (`npx skills add xikhar/pixelcore -g`) |
| [heygen-com/hyperframes](https://github.com/heygen-com/hyperframes) | 🟢 `Apache-2.0` | HTML을 영상·트레일러·모션 그래픽으로 렌더링하는 프레임워크 |
| [cloudflare/skills](https://github.com/cloudflare/skills) | 🟢 `Apache-2.0` | Cloudflare Workers·DO·D1·R2·Sandbox 공식 에이전트 스킬 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | 🟢 `BSD-3-Clause` | Chrome DevTools MCP(성능·LCP·접근성·메모리 디버깅) |

### C. 3D 에셋 · 동작 · 인물 파이프라인 (6종)

| 저장소 | 사용권 | 활용처 및 주의점 |
|---|---|---|
| [kevintngo/handcraft](https://github.com/kevintngo/handcraft) | 🟢 `MIT` | 양손 동작 64개(언리얼·블렌더·glTF) — 도구·문·밧줄·상자 |
| [na-bey/gait-motion](https://github.com/na-bey/gait-motion) | 🟢 `MIT` | 걷기·뛰기·전환 곡선 생성 파이썬 견본 |
| [phongdaot/MocapAnything](https://github.com/phongdaot/MocapAnything) | 🟡 `MIT` *(데이터 주의)* | 영상 1개 → BVH 모캡. **`RMBG-1.4`·Truebones 제외, 상업 출시 전 재확인** |
| [vibegameengine/mesh-2-hair](https://github.com/vibegameengine/mesh-2-hair) | 🟢 `MIT` | 덩어리 머리 모양을 머리카락 가닥으로 변환 |
| [azakhary/humanoit](https://github.com/azakhary/humanoit) | 🟢 `MIT` | 얼굴·몸·가닥 머리·옷 인물 편집기 |
| [directed-games/charbaby](https://github.com/directed-games/charbaby) | 🟢 `MIT` *(기본 몸 `CC0`)* | 사진 여러 장으로 뼈대 있는 실사 인물 생성(개발 중, 눈 검사 필수) |

### D. 웹 셰이더 · 3D · 물리 · 모션 라이브러리 (14종)

| 저장소 | 사용권 | 내용 |
|---|---|---|
| [MengTo/threeui](https://github.com/MengTo/threeui) | 🟢 `MIT` | 3D 웹 UI 부품과 견본 모음 |
| [DavidHDev/canvas-ui](https://github.com/DavidHDev/canvas-ui) | 🟡 `MIT + Commons Clause` | 버튼·글자 위 유리 깨짐/종이 벗겨짐(완성 게임 사용 가능, 부품 판매 불가) |
| [shader-effects-inc/shaders](https://github.com/shader-effects-inc/shaders) | 🟢 `MIT` | 무늬·유리·금속·빛 셰이더 부품 200여 개 |
| [paper-design/shaders](https://github.com/paper-design/shaders) | 🟢 `Apache-2.0` | 의존성 없는 가벼운 배경 셰이더 |
| [vercel-labs/vgpu](https://github.com/vercel-labs/vgpu) | 🟢 `MIT` | 브라우저·서버 공용 GPU 그래픽 코드 실행 |
| [lucasmarkes/hairline](https://github.com/lucasmarkes/hairline) | 🟢 `MIT` | 마우스 반응형 선 그림 캔버스 |
| [mrdoob/three.js](https://github.com/mrdoob/three.js) | 🟢 `MIT` | 웹 3D / WebGL / WebGPU 대표 표준 라이브러리 |
| [pmndrs/react-three-fiber](https://github.com/pmndrs/react-three-fiber) | 🟢 `MIT` | React용 Three.js 렌더러 |
| [pmndrs/drei](https://github.com/pmndrs/drei) | 🟢 `MIT` | React Three Fiber 실전 헬퍼 모음 |
| [liabru/matter-js](https://github.com/liabru/matter-js) | 🟢 `MIT` | 웹용 2D 강체 물리 엔진 |
| [darkroomengineering/lenis](https://github.com/darkroomengineering/lenis) | 🟢 `MIT` | 인터랙티브 쇼케이스용 부드러운 스크롤 엔진 |
| [shuding/cobe](https://github.com/shuding/cobe) | 🟢 `MIT` | 초경량 WebGL 지구본 시각화 |
| [vasturiano/globe.gl](https://github.com/vasturiano/globe.gl) | 🟢 `MIT` | Three.js 기반 3D 지구본 데이터 레이어 |
| [tengbao/vanta](https://github.com/tengbao/vanta) | 🟢 `MIT` | 애니메이션 WebGL 배경 효과 |

### E. 오픈소스 게임 엔진 & 멀티플레이 서버 (8종)

| 저장소 | 사용권 | 내용 |
|---|---|---|
| [godotengine/godot](https://github.com/godotengine/godot) | 🟢 `MIT` | 대표적인 오픈소스 2D/3D 게임 엔진 |
| [bevyengine/bevy](https://github.com/bevyengine/bevy) | 🟢 `Apache-2.0` / `MIT` | Rust 기반 데이터 지향 ECS 게임 엔진 |
| [phaserjs/phaser](https://github.com/phaserjs/phaser) | 🟢 `MIT` | HTML5 2D 웹게임 프레임워크(Canvas/WebGL) |
| [pixijs/pixijs](https://github.com/pixijs/pixijs) | 🟢 `MIT` | 고성능 2D WebGL/WebGPU 렌더러 |
| [BabylonJS/Babylon.js](https://github.com/BabylonJS/Babylon.js) | 🟢 `Apache-2.0` | 강력한 3D 웹게임·렌더링 엔진 |
| [colyseus/colyseus](https://github.com/colyseus/colyseus) | 🟢 `MIT` | Node.js/TypeScript 권한 서버 멀티플레이 엔진 |
| [excaliburjs/Excalibur](https://github.com/excaliburjs/Excalibur) | 🟢 `BSD-2-Clause` | TypeScript 2D 게임 엔진 |
| [kaplayjs/kaplay](https://github.com/kaplayjs/kaplay) | 🟢 `MIT` | 가볍고 친근한 JS/TS 2D 게임 라이브러리 |

### F. 참고 전용 / 상업 게임 제외 (6종)

| 저장소 | 상태 | 제외 까닭 |
|---|---|---|
| [gokayfem/conceptual-smooth-rigging](https://github.com/gokayfem/conceptual-smooth-rigging) | 🔴 사용권 없음 | 개념 참고만 (코드 복사 금지) |
| [scenario-labs/blender-plugin](https://github.com/scenario-labs/blender-plugin) | 🔴 `GPL-3.0` + 유료 | GPL-3.0 조건 + 계정/유료 크레딧 필요 |
| [MengTo/kage](https://github.com/MengTo/kage) | 🔴 사용권 없음 | 구경·영감 참고용 |
| [MengTo/towers](https://github.com/MengTo/towers) | 🔴 재사용 금지 | 재사용 불가 명시 |
| [MengTo/sublevel-studio](https://github.com/MengTo/sublevel-studio) | 🔴 재사용 금지 | 재사용 불가 명시 |
| [patch.gg/blendi/motion-lab](https://patch.gg/blendi/motion-lab) | 🔴 사용권 미확인 | 라이선스 원문 미확인 |

---

## 🛠 기여 및 검증

PR 전에 [`CONTRIBUTING.md`](CONTRIBUTING.md)를 참고하고 아래 검증을 통과시켜 주세요.

```bash
python3 scripts/validate_skills.py
```

## 라이선스

이 저장소의 자체 제작 스킬·문서·스크립트는 모두 [MIT License](LICENSE)입니다. 위 외부 프로젝트는 각 저장소의 라이선스를 따릅니다.
