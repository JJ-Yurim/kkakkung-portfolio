<div align="center">

<img src="apps/web/public/brand/kkakkung-logo.png" alt="까꿍 로고" width="130" />

# 까꿍 — 몸으로 플레이하는 3D 멀티플레이 숨바꼭질

<strong>몸을 움직여 숨고, 발견한 길을 공유한다</strong><br/>웹캠 동작 인식과 실시간 지도를 결합한 브라우저 멀티플레이 게임

![React](https://img.shields.io/static/v1?label=React&message=19&color=087EA4&style=flat-square&logo=react&logoColor=white)
![Three.js](https://img.shields.io/static/v1?label=Three.js&message=3D&color=202124&style=flat-square&logo=threedotjs&logoColor=white)
![MediaPipe](https://img.shields.io/static/v1?label=MediaPipe&message=Vision&color=0097A7&style=flat-square&logo=mediapipe&logoColor=white)
![Node.js](https://img.shields.io/static/v1?label=Node.js&message=24&color=339933&style=flat-square&logo=nodedotjs&logoColor=white)
![Colyseus](https://img.shields.io/static/v1?label=Colyseus&message=Realtime&color=5B40A4&style=flat-square)
![LiveKit](https://img.shields.io/static/v1?label=LiveKit&message=Media&color=6B36FF&style=flat-square&logo=livekit&logoColor=white)

[개인 포트폴리오에서 프로젝트 보기](https://jj-yurim.github.io/Portfolio/#projects)

</div>

---

## 왜 만들었나

브라우저에서 즐기는 숨바꼭질에 몸을 움직이는 재미를 더하고자 했습니다. 웹캠 동작을 입력으로 활용하고, 미로를 돌아다니며 얻은 탐색 정보를 팀원과 교환해 함께 길을 찾도록 설계했습니다.

| 구분 | 내용 |
| --- | --- |
| 서비스 유형 | 웹캠 제스처 기반 실시간 3D 게임 |
| 사용자 흐름 | 방 입장 → 조작 확인 → 숨바꼭질 및 미로 탐색 → 지도 정보 교환 |
| 구성 | React·Three.js 클라이언트 · Colyseus 게임 서버 · 공유 프로토콜 |

---

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Frontend | React 19, Vite, Three.js, React Three Fiber |
| 실시간 게임 | Node.js 24, Colyseus, TypeScript |
| 입력 및 미디어 | MediaPipe Tasks Vision, LiveKit |
| 워크스페이스 | pnpm, 공유 게임 로직 및 메시지 타입 |

---

## 핵심 기능

- **동작 인식 조작** · 웹캠에서 인식한 자세와 제스처를 게임 입력으로 처리합니다.
- **실시간 3D 멀티플레이** · 같은 방의 플레이어가 미로를 탐색하며 게임 상태를 공유합니다.
- **지도 정보 교환** · 교환을 수락하면 팀원이 발견한 길과 벽이 내 탐색 정보에 반영됩니다.

### 이용 흐름

1. 웹에서 방에 들어가 키보드 또는 카메라 조작을 확인하고 경기를 시작합니다.
2. 미로를 이동하면서 눈앞의 통로와 벽을 관찰합니다. 내 미니맵에는 지금까지 알게 된 지형과 확인한 출구가 반영됩니다.
3. 다른 플레이어에게 지도 교환을 요청하고 상대가 수락하면, 교환한 지형이 반영된 미니맵으로 이어서 탐색합니다.

| 영역 | 확인할 코드 |
| --- | --- |
| 입력 전환 | [키보드 전환 로직](apps/web/src/features/input/input-fallback.ts) |
| 방과 멀티플레이 메시지 | [게임 룸](server/src/rooms/KkakkungRoom.ts) · [이벤트 스키마](packages/protocol/src/game-messages/events.ts) |
| 지도 교환 UI | [교환 패널](apps/web/src/features/game/map/ExchangePanel.tsx) · [교환 화면 모델](apps/web/src/features/game/map/exchange-presenter.ts) |
| 플레이어별 지도 | [개인 뷰를 지도 데이터로 변환](apps/web/src/features/game/map/map-draw-model.ts) · [Canvas 렌더링](apps/web/src/features/game/map/minimap-render.ts) |

---

## 담당 역할

**정유림 · 프런트엔드**

지도 교환 이후 팀원이 발견한 길과 벽을 미니맵에 반영하는 프런트엔드 기능을 구현했습니다. 교환 전에 보이지 않았던 지형이 수락 이후 지도에 갱신되는 흐름을 다뤘습니다.

| 구분 | 내용 |
| --- | --- |
| 문제 | 지도 교환을 마쳐도 미니맵이 갱신되지 않으면 팀원이 알려 준 통로나 벽을 탐색에 활용할 수 없습니다. |
| 처리 | 교환 전후의 플레이어별 지도 상태를 받아, 새로 알게 된 통로와 벽을 기존 미니맵에 반영합니다. |
| 확인할 코드 | [미니맵 UI](apps/web/src/features/game/map/MiniMap.tsx) · [미니맵 렌더링](apps/web/src/features/game/map/minimap-render.ts) |

### 대표 구현 · 지도 교환과 미니맵 갱신

1. [게임 엔진](packages/game-core/src/match/engine.ts)이 교환 요청을 검사하고, 교환 제안 이벤트를 상대 플레이어에게 보냅니다. 요청 단계에서는 지형 정보를 합치지 않습니다.
2. 수락 요청이 들어오면 교환 세션을 검증합니다. 공유할 새 정보가 있는 경우 두 플레이어의 탐색 정보를 합치고 각 플레이어에게 새 지도 버전을 담은 완료 이벤트를 전달합니다.
3. 웹은 서버가 보낸 플레이어별 `PrivateView`의 `knownTerrain`으로 미니맵을 그립니다. 받기 전에는 미탐색으로 보이던 통로와 벽이 교환 후 표시됩니다.
4. 미니맵은 바닥과 벽을 다른 도형으로 그립니다. 확대 화면에서는 플레이어 주변에 표시할 범위만 사용합니다. [렌더링 테스트](apps/web/src/features/game/map/minimap-render.test.ts)에서 교환 전후 미탐색 칸의 변화와 표시 규칙을 확인할 수 있습니다.

| 이벤트 | 의미 |
| --- | --- |
| `EXCHANGE_REQUEST` | 교환 제안 요청 |
| `EXCHANGE_OFFER` | 수신자에게 교환 제안과 유효 시각 전달 |
| `EXCHANGE_ACCEPT` | 교환 수락 요청 |
| `EXCHANGE_COMPLETED` | 교환 완료와 플레이어별 지도 버전 전달 |

---

## 시스템 흐름

```mermaid
flowchart LR
  A["웹캠 또는 키보드 입력"] --> B["웹 클라이언트"]
  B <-->|"공유 프로토콜"| C["Colyseus 게임 서버"]
  C --> D["팀원 탐색 정보"]
  B --> E["내 탐색 정보"]
  D --> F["미니맵"]
  E --> F
```

### 폴더 구조

```
apps/web/   3D 화면·동작 인식·미니맵
server/     실시간 룸과 게임 상태
packages/   게임 로직과 공유 프로토콜
tests/      계약·통합 테스트
```

---

## 실행 방법

Node.js 24.19.0과 pnpm 11.19.0을 사용합니다. 저장소 루트에서 실행합니다.

```bash
pnpm install --frozen-lockfile
pnpm setup:env
pnpm dev
```

기본 주소는 웹 `http://localhost:5173`, 게임 서버 `http://localhost:2567`입니다. 키보드로 조작을 확인할 수 있습니다. 카메라 입력은 [모델 및 SDK 안내](apps/web/public/models/README.md)에 따라 로컬 자산을 준비해야 합니다.

[제3자 자산과 라이선스 고지](docs/third-party-assets.md)

### 로컬에서 확인할 순서

- 키보드로 미로를 이동하며 새 통로와 벽이 미니맵에 들어오는지 확인합니다. 지도 교환은 두 플레이어로 접속해서 요청, 수락, 미니맵 갱신 순으로 봅니다.
- `pnpm test:maps`는 맵 생성과 경로 연결성 테스트를 실행합니다. 카메라 조작까지 검증하려면 위 모델 안내에 따라 별도 자산을 준비해야 합니다.
