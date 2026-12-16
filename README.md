# Dead Zone

물건을 모아 돌아와 장비를 개조하고 다시 떠나는 탐사 게임입니다. AI 코딩 도구로 만들고 고친 1인칭 생존 탐사 예시입니다.

- 바로 하기: https://vibe-game-gallery.yoon2566.workers.dev/game-12
- 조작: WASD 이동 / ←→·마우스 시야 / Space 발사 / E 유지 상호작용
- 살펴볼 점: 수색·회수·개조로 이어지는 반복 구조

## 내 컴퓨터에서 실행하기

```powershell
git clone https://github.com/yoon2566/vibe-game-12-dead-zone.git
cd vibe-game-12-dead-zone
```

`index.html`을 크롬이나 엣지로 열면 바로 실행됩니다. 별도 서버는 필요 없습니다.

## 고치기

폴더에서 Codex나 Claude Code를 열고 한 번에 한 가지씩 요청합니다. 고칠 파일은 `game.js`(게임 규칙)와 `source.template.html`(화면)입니다.

```text
README.md를 읽고 이 게임의 구조와 조작 방법을 쉽게 설명해 줘.
그다음 내가 말하는 기능 하나만 고치고, build.ps1로 index.html을 다시 만들어 줘.
vendor 폴더는 건드리지 말고, 내가 직접 확인할 방법을 알려 줘.
```

실행 파일을 직접 다시 만들 때:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

Three.js 라이선스는 `vendor/THREE_LICENSE.txt`에 있습니다.
