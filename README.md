# 까꿍

## 프로젝트 소개

웹캠으로 몸의 움직임을 인식해 플레이하는 3D 멀티플레이 숨바꼭질 게임입니다.

## 담당 역할

정유림 · 프런트엔드

- 지도 교환 이후 상대가 발견한 길과 벽을 내 탐색 결과와 구분해 미니맵에 표시하는 기능을 구현했습니다.

[포트폴리오에서 프로젝트 보기](https://jj-yurim.github.io/Portfolio/#projects)

## 코드 구성과 로컬 실행

- [apps/web](apps/web), [server](server), [packages](packages)에 웹 앱, 게임 서버, 공유 게임 로직과 프로토콜이 있습니다.
- Node 및 pnpm 버전은 저장소 설정에 맞춥니다. 루트에서 pnpm install --frozen-lockfile, pnpm setup:env, pnpm dev를 실행합니다.
- 재배포 권리를 추가 확인해야 하는 MediaPipe 손동작 모델과 고정 SDK 번들은 제외했습니다. 카메라 입력을 사용하려면 [모델 안내](apps/web/public/models/README.md)에 따라 로컬 자산을 준비하세요. 키보드 입력과 게임 서버 코드는 포함합니다.
- [제3자 자산 고지](docs/third-party-assets.md)
