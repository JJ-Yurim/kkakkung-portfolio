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
- **지도 정보 교환** · 자신과 팀원이 발견한 길과 벽을 미니맵에서 구분해 볼 수 있습니다.

---

## 담당 역할

**정유림 · 프런트엔드**

지도 교환 이후 팀원이 발견한 길과 벽을 미니맵에 표시하는 기능을 구현했습니다. 내가 확인한 구역과 상대에게 받은 탐색 정보가 한 화면에서도 구분되도록 표현했습니다.

| 구분 | 내용 |
| --- | --- |
| 문제 | 두 탐색 결과를 같은 방식으로 표시하면 어떤 길과 벽을 직접 발견했고 어떤 정보를 공유받았는지 알기 어렵습니다. |
| 처리 | 내 탐색 데이터와 공유 데이터를 미니맵에서 구분해 렌더링합니다. |
| 확인할 코드 | [미니맵 UI](apps/web/src/features/game/map/MiniMap.tsx) · [미니맵 렌더링](apps/web/src/features/game/map/minimap-render.ts) |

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
