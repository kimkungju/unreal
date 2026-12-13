# 작업 방식 (AI 활용 워크플로)

2026-12-13 작성. 공개된 AI 활용 개발 사례를 조사해, 이 프로젝트(1인, 주 5시간, 6개월, Unreal 2.5D)에 맞는 것만 골랐다.
조사 출처는 맨 아래에 있다. 대부분 개발자 본인 주장이나 2차 기사라 숫자는 검증되지 않았다.

## 1. 조사한 사례

| 사례 | 무엇을 했나 | 이 프로젝트에 주는 교훈 |
|---|---|---|
| Theo (t3.gg) — Slopwater | GPT-6.3 Astra로 브라우저 잠수정 탐험 게임을 만들어 공개. 소나로 유적을 찾는 단순한 규칙 | 규칙 하나를 깊게 판다. 이 게임의 "울림"이 여기서 왔다 |
| BigDevSoon — Void Balls | 10일 만에 출시. Claude Code 여러 개를 분야별로 나눠 병렬로 돌리고, Unity 에디터를 MCP로 연결 | 에이전트가 에디터를 직접 만질 수 있어야 속도가 난다. 병렬 운영은 우리 규모에는 과하다 |
| Codex Mortis | "100% AI로 만든 게임"을 내걸고 Steam에 출시. 첫 평가는 "복합적", 반년 동안 패치를 거듭한 뒤 평가가 올랐다는 보도 | **"돌아간다"와 "출시할 만하다" 사이가 길다.** 다듬기 단계를 일정에 박아 둔다 |
| 에이전트 제작 게임 모음 (11종 정리 글) | 대부분 "해 볼 수 있는" 수준에서 멈췄고 출시까지 간 것은 소수 | 범위를 작게 잡고 출시 자체를 목표 단계로 둔다 |
| 개발 사례 공통 | 에이전트는 에디터 화면을 클릭하거나 끌어다 놓지 못한다. 그래서 웹 기반 게임이 에이전트에게 더 쉽다 | 레벨을 코드로 짜는 지금 방식이 맞다. Unreal에서는 MCP 연결로 보완한다 |

### Steam의 AI 사용 게임 평가
- 2026년 10월 Steam 신작의 약 절반이 AI 사용을 공개했다. 리뷰 50개 이상인 게임 기준으로 AI 사용을 공개한 게임의 평균 긍정 비율은 약 77%, 공개하지 않은 게임은 약 83%로 보고됐다(분석마다 수치는 조금 다르다).
- 리뷰가 1,000개 넘는 인기작에서는 AI 공개 비율이 14%로 낮다.
- Valve의 공개 의무는 **플레이어가 보고 듣는 콘텐츠**에 걸린다. 코드 작성 도구는 대상이 아니라는 해석이 일반적이다.
- 평가가 좋은 AI 활용 게임을 이름으로 특정한 자료는 찾지 못했다. 반대로 "AI가 다 만들었다"를 앞세운 게임은 평가가 갈렸다.

**이 프로젝트의 원칙**: AI는 코드, 회색 박스, 임시 소리, 참고 그림에 쓴다. **플레이어가 보는 최종 그래픽은 경주가 손으로 만든다.**
이것이 경주의 강점이고, "AI 게임" 이미지로 묶이지 않는 가장 확실한 방법이다.
Tripo나 이미지 생성으로 만든 것이 최종 화면에 남으면 Steam 출시 시 공개 의무가 생기므로, 그때는 숨기지 않고 공개한다.

## 2. 적용한 것

| 무엇 | 어떻게 |
|---|---|
| 한 질문짜리 시제품 | M1을 "어둠 속 길찾기가 재미있는가" 하나만 묻는 시제품으로 만든다 (`prototype-fast` 스킬) |
| 단계마다 직접 플레이로 확인 | 기획서 13번. 확인 전에 다음 단계를 쌓지 않는다 |
| 레벨을 코드로 | 회색 박스는 코드로 만들고, 경주는 그 위에 어셋을 얹는다 |
| 수치는 한곳에 | 불씨, 울림, 이동 수치를 설정 표 하나로 모아 플레이하며 고친다 |
| 게임 개발 스킬 | 아래 3번의 7개를 프로젝트에 넣었다. Claude가 해당 작업을 할 때 자동으로 참고한다 |

## 3. 프로젝트에 넣은 스킬

위치: `.claude/skills/`. 출처와 검토 기록: `.claude/skills/SOURCES.md`.
단계마다 무엇을 언제 넣을지는 `Docs/SkillMap.md`.
이 저장소에서 여는 Claude Code 세션(클라우드든 경주 PC든)은 이 스킬들을 자동으로 불러 쓴다.

| 스킬 | 쓰는 곳 |
|---|---|
| prototype-fast | M1 시제품의 범위와 판단 기준 |
| platformer | 점프 느낌(착지 직전 입력 기억, 낭떠러지 끝 유예, 낙하 중력), 체크포인트 |
| camera-systems | 횡스크롤 카메라의 따라가기, 앞쪽 비추기, 흔들림 방지 |
| game-feel | 점화와 색 되돌리기 순간의 손맛 (흔들림, 잠깐 멈춤, 완급) |
| level-design | 플레이어 수치를 기준으로 한 화로 간격, 갈림길, 막힘 없는지 점검 |
| unreal-cpp-gameplay | Unreal C++ 코드 규칙 |
| unreal-enhanced-input | 키보드와 게임패드 입력 |
| game-test | 기능과 단계 완료 기준 확인. 확인한 것과 추정을 섞지 않는다 |
| production-checkin (직접 작성) | 주간 점검 |
| asset-review (직접 작성) | 그래픽 어셋 검수 |
| playtest-session (직접 작성) | 플레이 테스트 준비와 정리 |

## 4. 넣지 않은 것 (방법만)

| 무엇 | 넣지 않은 이유 | 쓰는 방법 |
|---|---|---|
| ehartye/agent-unreal (Unreal 스킬 15종) | 경주 PC에서 명령을 실행하는 PowerShell 스크립트가 들어 있다. 지금 단계에는 과하다 | M3 이후 빌드 자동 검증이 필요해지면 경주 PC 세션에서 내용을 함께 읽고 들인다 |
| ThiagoFdaSLopes/game-dev-skills (기획, 구현, 검증 7종) | 기획 흐름이 이미 기획서로 정해져 있어 겹친다 | 새 기능을 크게 설계할 때 `game-plan`의 결정 순서만 참고한다 |
| 저장(save-systems), 패키징(unreal-packaging), itch 올리기(itch-publish) | 지금 단계에 필요 없다 | 각각 M3, M5, M5에 들인다 |
| 에이전트 여러 개 병렬 운영 | 주 5시간 규모에서는 관리 부담이 이득보다 크다 | 쓰지 않는다 |
| Unreal MCP로 에디터 직접 조작 | 클라우드 세션에서는 경주 PC에 닿지 못한다 | 경주 PC에서 `claude remote-control`로 세션을 열고, 에디터의 MCP를 켜면 Claude가 빌드, 로그 읽기, 레벨 배치를 직접 한다. **가장 효과가 큰 개선이라 M1부터 권한다** |

## 5. 스킬 갱신 절차

스킬은 Claude가 따르는 지시문이라, 남이 만든 것을 확인 없이 자동으로 넣으면 의도하지 않은 명령을 실행하게 될 수 있다.
그래서 **"주기적으로 찾아보고 보고 → 경주가 고르면 Claude가 들인다"**로 운영한다. 자동 적용은 하지 않는다.

1. 한 달에 한 번(또는 단계가 바뀔 때) Claude가 게임 개발 스킬 저장소를 둘러보고 후보를 보고한다: 무엇을 하는지, 지금 단계에 필요한지, 실행 파일이 있는지.
2. 경주가 고른 것만 Claude가 내용을 읽고 점검한 뒤 `.claude/skills/`에 넣고 `SOURCES.md`에 출처와 리비전을 적는다.
3. 한 단계에서 새로 들이는 스킬은 3개를 넘기지 않는다. 많으면 오히려 지시가 서로 부딪힌다.

이 보고를 매달 자동으로 받으려면 Claude에게 "매달 스킬 조사 예약해 줘"라고 하면 된다(예약 작업으로 만든다).

## 출처

- Slopwater: https://x.com/theo/status/2131472985521607127 , https://neongamewall.com/game/slopwater
- Void Balls, Catvivors 등: https://app.cinevva.com/news/2026-03-22-solo-devs-shipping-games-with-ai , https://app.cinevva.com/signals/2026-03-23-solo-devs-shipping-not-vibing.html
- 에이전트 제작 게임 정리: https://nativefirst.ai/blog/agent-built-games-2026/
- 에디터 조작 한계: https://www.metaplay.io/blog/agentic-ai-game-development-what-works-2026
- Codex Mortis: https://www.pcgamer.com/games/roguelike/this-roguelite-claims-to-have-the-dubious-honor-of-being-the-worlds-first-fully-playable-game-created-100-percent-through-ai-in-a-milestone-for-slop-everywhere/ , https://www.tweaktown.com/news/109355/codex-mortis-is-a-100-ai-made-roguelite-bullet-hell-and-its-proving-divisive-as-hell-too/index.html
- Steam AI 공개 통계: https://fragwyz.substack.com/p/half-of-new-steam-games-now-disclose , https://www.techtroduce.com/steam-games-ai-disclosure-october-2026 , https://originality.ai/blog/game-slop-study
- 스킬 저장소: https://github.com/gamedev-skills/awesome-gamedev-agent-skills , https://github.com/ehartye/agent-unreal , https://github.com/ThiagoFdaSLopes/game-dev-skills
