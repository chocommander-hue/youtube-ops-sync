# 🎮 조영인이 만든 게임 전부 (11개)

피클(유직1)이 2026-12-07 ~ 2026-12-19 사이에 만든 게임 11개를 코드와 함께 그대로 옮겨 둔 폴더입니다.
게임마다 `games/<폴더>/README.md`에 **게임 이름·한 줄 소개·게임 규칙·조작법·화면 구성·사용한 이미지/소리·파일 목록**이 있고, 같은 폴더에 실제 코드 파일이 들어 있습니다.

- 모든 게임은 **WebGL 없이** 캔버스(2D)와 자바스크립트로만 만들었습니다. (아이패드 WebView에서 WebGL이 막혀 있어서)
- 모든 게임은 **단일 HTML 파일**(대통령 시뮬레이터만 지도 데이터 `world.js`가 따로 있음)이라, `index.html`을 열기만 하면 바로 실행됩니다. 외부 라이브러리·외부 이미지 파일·외부 서버는 없습니다.
- 소리는 오디오 파일 없이 **WebAudio로 만든 효과음**이거나, 2차 한국전쟁 시뮬레이터처럼 **base64로 페이지 안에 심은 WAV/MP4**입니다. (아래 표의 '소리')

## 전체 게임 목록

| # | 게임 이름 | 폴더 | 한 줄 소개 | 소리 |
|---|---|---|---|---|
| 1 | 3학년 2반 황금별 대작전 | [games/class-3-2-game](./class-3-2-game/README.md) | 30초 안에 노란별·왕별을 눌러 콤보 점수를 쌓는 아케이드 | 🔊 효과음 (WebAudio) |
| 2 | 황금별 시티 | [games/goldstar-city](./goldstar-city/README.md) | 차를 몰고 미션·별·경찰 추격을 즐기는 오픈월드 도시 게임 | 없음 |
| 3 | 좀비 서바이벌 (3D) | [games/zombie-survival](./zombie-survival/README.md) | 3D로 몰려오는 좀비를 총으로 막고 웨이브를 버티는 서바이벌 | 없음 |
| 4 | 대통령 시뮬레이터 세계대전 | [games/president-sim](./president-sim/README.md) | 실제 국경선 178개국 지도에서 전쟁·동맹·무역으로 세계를 통일하는 전략 게임 | 없음 |
| 5 | 3D 우주 전투기 슈팅 | [games/space-fighter](./space-fighter/README.md) | 우주 전투기를 몰고 무한 웨이브와 거대 보스 우주선을 물리치는 슈팅 | 🔊 효과음 (WebAudio) |
| 6 | 마이크로프트 | [games/microft](./microft/README.md) | 블록을 캐고 짓고 조합하는 3D 복셀 샌드박스 (서바이벌·크리에이티브·제작자 + 모드 5종) | 🔊 효과음 (WebAudio) |
| 7 | 모던 오퍼레이션 4 | [games/modern-ops-4](./modern-ops-4/README.md) | 사막 기지·시가전에서 싸우는 오리지널 전술 FPS (작전 미션·팀 데스매치·총기 6종) | 🔊 효과음 (WebAudio) |
| 8 | 💡 아이디어 서바이벌 | [games/idea-survival](./idea-survival/README.md) | 칸에 쓴 아이디어(핵폭탄, 드래곤, 탱크 5대…)가 게임 안에 진짜로 나타나는 서바이벌 | 🔊 효과음 (WebAudio) |
| 9 | ⌨️ 키보드 탈출 오비 | [games/keyboard-escape-obby](./keyboard-escape-obby/README.md) | 러닝머신에서 달려 속도를 키우고 키보드 발판 30단계를 뚫어 ESC 포탈로 탈출하는 오비 | 🔊 효과음 (WebAudio) |
| 10 | 🎖️ 2차 한국전쟁 시뮬레이터 | [games/korea-war-sim](./korea-war-sim/README.md) | 한반도 25개 거점 지도에서 부대 생산·이동·작전 카드로 평양까지 밀고 가는 전술 지휘 게임 | 🔊 효과음 + 상륙 영상(MP4, base64) |
| 11 | 🧱 로블록스 스튜디오 | [games/roblox-studio](./roblox-studio/README.md) | 회색 스터드 Baseplate 위에 Part를 쌓아 3D 오비를 직접 만들고 플레이하는 스튜디오 | 🔊 효과음 (WebAudio) |

## 게임 폴더 구성

```
games/
├── README.md                 ← 이 파일 (전체 목록)
├── class-3-2-game/           index.html, README.md
├── goldstar-city/            index.html, README.md
├── zombie-survival/          index.html, README.md
├── president-sim/            index.html, world.js, README.md
├── space-fighter/            index.html, README.md
├── microft/                  index.html, README.md
├── modern-ops-4/             index.html, README.md
├── idea-survival/            index.html, README.md
├── keyboard-escape-obby/     index.html, README.md
├── korea-war-sim/            index.html, README.md
└── roblox-studio/            index.html, README.md
```

## 게임별 코드 파일 수

| 폴더 | 코드 파일 | 크기 |
|---|---|---|
| class-3-2-game | index.html | 20,472 B |
| goldstar-city | index.html | 44,225 B |
| zombie-survival | index.html | 77,380 B |
| president-sim | index.html, world.js | 22,062 B + 131,638 B |
| space-fighter | index.html | 104,574 B |
| microft | index.html | 155,616 B |
| modern-ops-4 | index.html | 203,572 B |
| idea-survival | index.html | 119,548 B |
| keyboard-escape-obby | index.html | 66,120 B |
| korea-war-sim | index.html (base64 상륙 영상·효과음 6종 포함) | 1,691,684 B |
| roblox-studio | index.html | 165,672 B |

## `games/`에 올리지 않은 것

`mini-apps/`에는 있지만 게임이 아닌 웹·학습 앱이라 코드를 올리지 않았습니다.

- `operation-english` — 🎖️ 영어 작전 본부 (영어 말하기 학습 웹)
- `military-power-lab` — 🎖️ 세계 군사력 · 무기 백과 & 비교 웹
- `youtube-live-top-views` — 실시간 유튜버 검색 웹 (Flask 백엔드 `app.py` 포함)
- `_build`, `_idea3d` — 작업용 임시 폴더

## 공통 조작 관례 (아이패드 기준)

- 화면 왼쪽을 손가락으로 끌면 **이동 조이스틱**, 오른쪽 화면을 끌면 **시점 회전**인 게임이 많습니다. (게임마다 조금씩 다르니 각 README의 "조작법"을 보세요.)
- 3D 게임에는 화면 구석에 **👁 1인칭↔3인칭** 전환 버튼, 상단에 **⛶ 전체 화면** 버튼, **나가기** 버튼이 있습니다.
- **🔊** 버튼으로 효과음을 켜고 끕니다. (소리가 있는 게임만)
- 버튼은 `pointerdown`에서 바로 반응하고, 아이폰·아이패드에서 터치가 씹히지 않도록 **iOS 탭 안전망**(260ms 뒤 같은 버튼을 대신 눌러 주는 코드)이 들어 있는 게임이 많습니다.
- 최고 기록은 브라우저 `localStorage`에 저장됩니다.

## 공개 저장소 점검

이 폴더의 모든 파일은 공개 저장소에 올라가므로, 전화번호·이메일·API 키/토큰·집 주소 같은 개인정보가 없는지 확인했습니다.
(결과: 전화번호·이메일·키·주소 없음. 이름 "조영인"이 기본 도전자 이름 등으로 3개 게임에 남아 있음 — 유튜브 채널 공개명과 같은 이름이라 그대로 두었습니다. 자세한 내용은 작업 보고 참고.)
