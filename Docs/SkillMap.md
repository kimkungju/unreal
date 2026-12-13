# 단계별 스킬 지도

2026-12-13. 제작 단계(`Docs/Production.md`)마다 필요한 스킬과 있으면 좋은 스킬을 정리했다.
후보는 세 저장소에서 찾았다: gamedev-skills/awesome-gamedev-agent-skills(A), ehartye/agent-unreal(U), ThiagoFdaSLopes/game-dev-skills(G).
"내장"은 Claude Code 세션에 기본으로 있는 스킬이다.

표시: ● 이미 넣음 / ○ 그 단계가 되면 넣음 / △ 필요할 때만 참고(넣지 않음)
한 단계에 새로 넣는 것은 3개 이하로 지킨다 (`Docs/Workflow.md` 5번).

## 상시 (매주)

| 스킬 | 출처 | 상태 | 쓰는 곳 |
|---|---|---|---|
| production-checkin | 직접 작성 | ● | 주간 점검, 진척 계산, 다음 주 할 일 |
| game-test | G | ● | 완료 기준 확인. 확인한 것과 추정을 나눈다 |
| code-review | 내장 | ● | Claude가 올린 코드를 경주 확인 전에 한 번 더 점검 |
| game-debug | G | ○ M1 | 버그가 처음 나오면 넣는다. 원인 찾기와 최소 수정 |

## M1 프로토타입 — 핵심 규칙이 재미있는가

| 스킬 | 출처 | 상태 | 쓰는 곳 |
|---|---|---|---|
| prototype-fast | A | ● | 한 질문짜리 시제품의 범위와 판단 |
| platformer | A | ● | 점프 느낌, 체크포인트(마지막 화로로 돌아가기) |
| camera-systems | A | ● | 횡스크롤 카메라 따라가기와 앞쪽 비추기 |
| level-design | A | ● | 플레이어 수치로 화로 간격과 갈림길 잡기 |
| unreal-cpp-gameplay | A | ● | Unreal C++ 코드 규칙 |
| unreal-enhanced-input | A | ● | 키보드·게임패드 입력 |
| playtest-session | 직접 작성 | ● | M1 관문 판정 |
| unreal-native | U | △ | 경주 PC에서 Remote Control을 쓰기 시작하면 검토. 빌드·실행·화면 캡처를 Claude가 직접 돌리는 흐름. PowerShell 스크립트가 들어 있어 함께 읽고 들인다 |

## M2 버티컬 슬라이스 — 구역 하나를 출시 품질로

| 스킬 | 출처 | 상태 | 쓰는 곳 |
|---|---|---|---|
| unreal-rendering | U | ○ | 손그림 그림체의 핵심. 툰 재질(Substrate), 루멘, 그림자 설정 |
| unreal-niagara | A | ○ | 불꽃, 불티, 울림, 색 번짐 효과 |
| shader-programming | A | ○ | 붓 터치 질감, 단순 명암, 채도 전환 후처리의 원리 |
| game-feel | A | ● | 점화와 색 되돌리기 순간의 손맛 |
| asset-review | 직접 작성 | ● | 경주 어셋 검수 |
| create-game-assets | A | △ | 그림체 기준표와 라이선스 기록 양식만 참고 (스프라이트 위주라 넣지 않음) |
| meshy-3d-generation | 내장 | △ | 덩어리 형태나 참고용 모델만. 최종 화면에는 쓰지 않는다 (Workflow.md 원칙) |

## M3 알파·베타 — 모든 기능, 모든 구역

| 스킬 | 출처 | 상태 | 쓰는 곳 |
|---|---|---|---|
| save-systems | A | ○ | 자동 저장, 이어하기 |
| game-review | G | ○ | 기능 동결 전 전체 코드 점검 |
| unreal-architecture | U | △ | 코드가 커져 구조가 꼬이면 그때 참고 |
| physics-tuning | A | △ | 캐릭터가 떨리거나 벽을 뚫으면 |

## M4 다듬기 — 남에게 보여 줄 수 있는가

| 스킬 | 출처 | 상태 | 쓰는 곳 |
|---|---|---|---|
| audio-design | A | ○ | 음량 단계, 음악 전환, 효과음 변화 |
| unreal-umg | U | ○ | 타이틀, 일시정지, 설정 화면 |
| performance-optimization | A | ○ | 1080p 60fps 맞추기 |
| game-ui-ux | A | △ | 게임패드 메뉴 이동, 안전 여백, 접근성 점검표만 참고 |

## M5 출시

| 스킬 | 출처 | 상태 | 쓰는 곳 |
|---|---|---|---|
| unreal-packaging | A | ○ | 출시용 빌드, 검은 화면 같은 패키징 문제 |
| itch-publish | A | ○ | itch.io 올리기와 갱신 |
| steam-publish | A | △ | itch.io 반응을 본 뒤 Steam을 검토할 때 |

## 기획을 크게 다시 볼 때

| 스킬 | 출처 | 상태 | 쓰는 곳 |
|---|---|---|---|
| idea-refine | 내장 | △ | 아이디어를 넓혔다 좁히며 다듬기 |
| interview-me | 내장 | △ | 경주가 원하는 것을 질문으로 끌어내기 |
| game-plan | G | △ | 큰 기능을 결정 순서대로 설계할 때 |

## 쓰지 않는 것

적 AI(game-ai, behavior trees), 대화 시스템, 절차 생성, 멀티플레이, MetaHuman, Mutable, UEFN, 게임 잼, 블루프린트 위주 스킬.
기획서 15번 "범위 밖"에 해당하거나 이 게임에 필요 없다.
