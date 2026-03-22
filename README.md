<div align="center">

# SymmetryBuild

### Build one side, mirror the rest — in real time.

A lightweight **Paper 1.21+** plugin that enables real-time mirror symmetry building. Place a block on one side and the mirrored block appears instantly on the other side. Stairs, doors, and fences auto-rotate correctly.
**No dependencies. No WorldEdit required. Just install and build symmetrically.**

[![GitHub Release](https://img.shields.io/github/v/release/wjddusrb03/SymmetryBuild?style=for-the-badge&label=Download&color=brightgreen)](https://github.com/wjddusrb03/SymmetryBuild/releases/latest)
![Paper](https://img.shields.io/badge/Paper-1.21+-blue?style=for-the-badge)
![Java](https://img.shields.io/badge/Java-17+-orange?style=for-the-badge)

**[English](#features)** · **[한국어](#기능)**

</div>

---

## Features

| Feature | Description |
|---------|-------------|
| **Real-time mirroring** | Blocks are mirrored the instant you place them — no copy-paste workflow needed |
| **3 symmetry modes** | **X-axis** (East-West), **Z-axis** (North-South), **XZ** (4-way quadrant symmetry) |
| **Directional block mirroring** | Stairs, doors, fences, and other directional blocks are automatically rotated to face the correct direction |
| **Mirror block breaking** | Break a block on one side and the mirrored block breaks too, dropping its items naturally |
| **Survival-friendly material cost** | Mirrored blocks consume materials from your inventory in Survival mode |
| **Creative mode free mirroring** | Creative mode players get unlimited free mirroring |
| **Partial mirroring** | If you don't have enough blocks, the plugin mirrors as many as possible and warns you |
| **Axis visualization** | Colored particle lines show your symmetry axis (Red = X axis, Blue = Z axis) |
| **Max distance safety** | Configurable max distance (default: 100 blocks) prevents accidental mirroring far away |
| **Per-player sessions** | Each player has their own independent symmetry axis and mode |
| **Lightweight** | No dependencies, no WorldEdit, no ProtocolLib — just a single JAR |

## SymmetryBuild vs WorldEdit

| | SymmetryBuild | WorldEdit |
|---|:---:|:---:|
| **Workflow** | Real-time — place one block, mirror appears instantly | Copy-paste — build first, then flip/mirror |
| **Learning curve** | One command: `/sym x` | Multiple commands: `//copy`, `//flip`, `//paste` |
| **Safe for players** | Designed for regular players with survival material costs | Powerful but risky for non-admins |
| **Server weight** | Ultra-lightweight (~20KB) | Full world-editing suite |
| **Dependencies** | None | None (but very large) |
| **Use case** | Building symmetric structures as you go | Large-scale editing and terraforming |

> SymmetryBuild is not a replacement for WorldEdit. It fills a different niche: **real-time symmetric building** during normal gameplay.

## Requirements

| Requirement | Version | Notes |
|-------------|---------|-------|
| **Server** | Paper 1.21+ | Tested on Paper 1.21.4 |
| **Java** | 17+ | Required by Paper 1.21 |
| **Dependencies** | None | Fully standalone |

> **Spigot:** This plugin uses Paper API. It may not work on Spigot. Folia compatibility has not been tested.

## Installation

1. Download **`SymmetryBuild-1.0.0.jar`** from the [Releases](../../releases/latest) page
2. Place the JAR in your server's `plugins/` folder
3. Start or restart the server
4. Stand at the center of your build and run `/sym x`, `/sym z`, or `/sym xz` to start mirroring!

## Commands & Permissions

| Command | Description | Permission | Default |
|---------|-------------|------------|---------|
| `/sym x` | Enable X-axis symmetry (East-West mirror) | `symmetrybuild.use` | Everyone |
| `/sym z` | Enable Z-axis symmetry (North-South mirror) | `symmetrybuild.use` | Everyone |
| `/sym xz` | Enable XZ symmetry (4-way mirror) | `symmetrybuild.use` | Everyone |
| `/sym off` | Disable symmetry | `symmetrybuild.use` | Everyone |
| `/sym status` | Show current symmetry mode and axis position | `symmetrybuild.use` | Everyone |
| `/sym reload` | Reload configuration | `symmetrybuild.admin` | OP only |

**Aliases:** `/symmetry`, `/mirror`

## Configuration

The plugin generates `plugins/SymmetryBuild/config.yml` on first run:

```yaml
# Maximum distance from symmetry axis (prevents accidental mirroring far away)
max-distance: 100

# Show particle line on symmetry axis
show-axis-particles: true

# Particle update interval (ticks, 20 = 1 second)
particle-interval: 10

# Particle view distance (blocks)
particle-view-distance: 30

# Require materials from inventory for mirrored blocks (survival mode)
# true = mirrored blocks consume materials from player's inventory
# false = mirrored blocks are free (creative-like)
# Note: Creative mode players always get free mirroring regardless
require-materials: true

# Mirror block breaking too (not just placement)
mirror-breaking: true

# Sound effect when mirrored block is placed
play-sound: true
```

## How It Works

```
Player runs /sym x          →  Symmetry axis set at player's current X position
                                         ↓
Player places a block       →  Plugin calculates mirrored position(s)
                                         ↓
Directional blocks?         →  Auto-rotated (stairs, doors, fences, etc.)
                                         ↓
Survival mode?              →  Check inventory for materials, consume them
                                         ↓
Mirrored block placed       →  Sound effect plays at mirrored position
```

## Supported Directional Blocks

The following block types are automatically rotated when mirrored:

- **Stairs** — facing direction and inner/outer corner shapes
- **Doors** — facing direction
- **Fences/Walls** — connection sides (MultipleFacing)
- **Directional blocks** — furnaces, chests, dispensers, observers, etc.
- **All other blocks** — placed as-is (no rotation needed)

## Bug Reports & Suggestions

Found a bug? Have a suggestion? Please [open an issue](https://github.com/wjddusrb03/SymmetryBuild/issues)!

## License

This project is licensed under the [MIT License](LICENSE).

---

<div align="center">

# 한국어

</div>

## 기능

| 기능 | 설명 |
|------|------|
| **실시간 대칭 건축** | 블록을 설치하는 즉시 반대편에 대칭 블록이 자동으로 설치됩니다 |
| **3가지 대칭 모드** | **X축** (동-서 대칭), **Z축** (남-북 대칭), **XZ** (4방향 대칭) |
| **방향 블록 자동 회전** | 계단, 문, 울타리 등 방향이 있는 블록이 자동으로 올바른 방향으로 회전됩니다 |
| **대칭 블록 파괴** | 한쪽 블록을 부수면 대칭 블록도 함께 파괴되며 아이템이 자연스럽게 드롭됩니다 |
| **서바이벌 재료 소모** | 서바이벌 모드에서 대칭 블록 설치 시 인벤토리에서 재료가 소모됩니다 |
| **크리에이티브 무료 대칭** | 크리에이티브 모드에서는 재료 소모 없이 자유롭게 대칭 건축이 가능합니다 |
| **부분 대칭** | 재료가 부족하면 가능한 만큼만 대칭 설치하고 부족한 수량을 알려줍니다 |
| **축 시각화** | 색상 파티클 라인으로 대칭축을 표시합니다 (빨간색 = X축, 파란색 = Z축) |
| **최대 거리 제한** | 설정 가능한 최대 거리 (기본: 100블록)로 먼 곳에서의 실수를 방지합니다 |
| **플레이어별 세션** | 각 플레이어가 독립적인 대칭축과 모드를 가집니다 |
| **경량 플러그인** | 의존성 없음, WorldEdit 불필요, ProtocolLib 불필요 — JAR 하나로 완성 |

## SymmetryBuild vs WorldEdit

| | SymmetryBuild | WorldEdit |
|---|:---:|:---:|
| **작업 방식** | 실시간 — 블록 하나 놓으면 즉시 대칭 | 복사-붙여넣기 — 먼저 짓고 나서 뒤집기 |
| **난이도** | 명령어 하나: `/sym x` | 여러 명령어: `//copy`, `//flip`, `//paste` |
| **일반 플레이어** | 서바이벌 재료 소모로 안전하게 사용 가능 | 강력하지만 비관리자에게는 위험 |
| **서버 부하** | 초경량 (~20KB) | 대규모 월드 편집 도구 |
| **의존성** | 없음 | 없음 (하지만 매우 큼) |
| **용도** | 건축하면서 실시간 대칭 | 대규모 편집 및 지형 변경 |

## 요구 사항

| 요구 사항 | 버전 | 비고 |
|-----------|------|------|
| **서버** | Paper 1.21+ | Paper 1.21.4에서 테스트됨 |
| **Java** | 17+ | Paper 1.21 필수 |
| **의존성** | 없음 | 완전 독립 실행 |

## 설치 방법

1. [Releases](../../releases/latest) 페이지에서 **`SymmetryBuild-1.0.0.jar`** 다운로드
2. 서버의 `plugins/` 폴더에 JAR 파일을 넣기
3. 서버를 시작하거나 재시작
4. 건축할 곳의 중심에 서서 `/sym x`, `/sym z`, 또는 `/sym xz`를 입력하면 대칭 건축 시작!

## 명령어 및 권한

| 명령어 | 설명 | 권한 | 기본값 |
|--------|------|------|--------|
| `/sym x` | X축 대칭 활성화 (동-서 대칭) | `symmetrybuild.use` | 모든 플레이어 |
| `/sym z` | Z축 대칭 활성화 (남-북 대칭) | `symmetrybuild.use` | 모든 플레이어 |
| `/sym xz` | XZ 대칭 활성화 (4방향 대칭) | `symmetrybuild.use` | 모든 플레이어 |
| `/sym off` | 대칭 비활성화 | `symmetrybuild.use` | 모든 플레이어 |
| `/sym status` | 현재 대칭 모드 및 축 위치 표시 | `symmetrybuild.use` | 모든 플레이어 |
| `/sym reload` | 설정 파일 다시 불러오기 | `symmetrybuild.admin` | OP만 |

**별칭:** `/symmetry`, `/mirror`

## 설정

플러그인 첫 실행 시 `plugins/SymmetryBuild/config.yml`이 생성됩니다:

```yaml
# 대칭축으로부터의 최대 거리 (먼 곳에서의 실수 방지)
max-distance: 100

# 대칭축에 파티클 라인 표시
show-axis-particles: true

# 파티클 업데이트 간격 (틱, 20 = 1초)
particle-interval: 10

# 파티클 표시 거리 (블록)
particle-view-distance: 30

# 서바이벌 모드에서 대칭 블록에 재료 소모 여부
# true = 인벤토리에서 재료를 소모합니다
# false = 재료 소모 없이 무료로 설치됩니다 (크리에이티브처럼)
# 참고: 크리에이티브 모드 플레이어는 이 설정과 관계없이 항상 무료입니다
require-materials: true

# 블록 파괴도 대칭으로 적용 (설치뿐만 아니라)
mirror-breaking: true

# 대칭 블록 설치 시 효과음 재생
play-sound: true
```

## 버그 제보 및 제안

버그를 발견했거나 제안할 사항이 있으신가요? [이슈를 등록](https://github.com/wjddusrb03/SymmetryBuild/issues)해 주세요!

## 라이선스

이 프로젝트는 [MIT 라이선스](LICENSE)를 따릅니다.
