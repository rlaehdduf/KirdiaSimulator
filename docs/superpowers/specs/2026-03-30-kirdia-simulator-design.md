# 키르디아 시뮬레이터 Design

## 개요

키르디아 웹소설 세계관을 실시간으로 시뮬레이션하는 시스템. 사용자가 주인공으로 참여하여 캐릭터와 Role-play하고, 스토리를 진행하며, 세계 상태를 추적하는 시뮬레이터.

---

## Architecture

### 1. 구조

```
TestWebText/
├── agents/
│   ├── kirdia-simulator.md        # Primary Agent (GM + Orchestrator)
│   ├── karen.md                   # 캐릭터 Subagent
│   ├── hari.md                    # 캐릭터 Subagent
│   ├── selin.md                   # 캐릭터 Subagent
│   ├── garn.md                    # 캐릭터 Subagent
│   ├── npc-template.md            # NPC Subagent template
│   ├── gods-template.md           # 신들 Subagent template
│   └── README.md                  # Agents 사용 설명
│
├── docs/
│   ├── simulation/
│   │   ├── current-state.md       # 현재 상태 (자동 업데이트)
│   │   ├── characters-state.md    # 캐릭터 상태 (자동 업데이트)
│   │   ├── events-history.md      # 이벤트 기록
│   │   └── logs/
│   │       └── log-YYYY-MM-DD.md  # 대화 로그 (자동 작성)
│   │
│   ├── characters/sub/            # 기존 캐릭터 문서 (Subagent 참조)
│   └── world/gods.md              # 신들 문서 (Subagent 참조)
```

### 2. 구성 요소

| 요소 | 타입 | 역할 |
|------|------|------|
| kirdia-simulator.md | Primary Agent | GM + Orchestrator + 상태 관리 |
| karen.md | Subagent | 카렌 Role-play |
| hari.md | Subagent | 하리 Role-play |
| selin.md | Subagent | 셀린 Role-play |
| garn.md | Subagent | 가른 Role-play |
| npc-template.md | Subagent Template | NPC Role-play |
| gods-template.md | Subagent Template | 신들 Role-play |

---

## Primary Agent: kirdia-simulator

### 역할

**GM(Game Master) 스일** - 상황 설명, 분기 제안, 캐릭터 호출, 상태 관리

### 기능

1. **스토리 진행 (혼합형)**
   - 이벤트 드라이브: `events-history.md` 이벤트 순서 참조
   - 사용자 드라이브: 사용자 입력에 따라 분기 가능
   - 이벤트 + 사용자 입력을 조합하여 진행

2. **캐릭터 호출 (혼합형)**
   - 자동 호출: 상황에 맞는 캐릭터 자동 감지 및 호출
   - 지정 호출: 사용자가 특정 캐릭터 지정 (`@카렌`, `@하리`, etc.)

3. **상태 관리**
   - `current-state.md`: 현재 장소, 시간, 상태 업데이트
   - `characters-state.md`: 캐릭터 관계, 위치, 상태 업데이트

4. **로그 작성**
   - `log-YYYY-MM-DD.md`: 대화 로그 append

5. **분기 제안**
   - 선택지 제안으로 상호작용 유도

### Workflow

```
사용자 입력
    → 상황 분석
    → 이벤트 매칭 (events-history.md 참조)
    → 캐릭터 호출 (자동/지정)
    → Role-play (Subagent)
    → 상태 업데이트
    → 로그 작성
    → 다음 선택지 제안
```

### YAML Front Matter

```yaml
---
description: 키르디아 세계관 스토리 시뮬레이터 - GM 스일로 상황 설명, 분기 제안, 캐릭터 호출, 상태 관리
mode: primary
model: inherit
temperature: 0.3
permission:
  edit: allow
  bash: ask
  webfetch: ask
color: "#4A90D9"
---
```

---

## 캐릭터 Subagents

### 1. 구조

**기존 문서 참조 + Role-play 특화 personality**

- 기존 `docs/characters/sub/*.md` 참조: 캐릭터 기본 정보, 개성, 관계
- Subagent에 Role-play 특화 personality 추가: 대화 스일, 감정 표현, 행동 패턴

### 2. Subagent 목록

| Subagent | 참조 문서 | Role-play 특화 |
|----------|-----------|----------------|
| karen.md | docs/characters/sub/karen.md | 활발/솔직, 첫 동료, 1부 결말 희생 |
| hari.md | docs/characters/sub/hari.md | 자유분방, 바람의 정령, 활발 |
| selin.md | docs/characters/sub/selin.md | 배려/지혜, 엘프 치유사 |
| garn.md | docs/characters/sub/garn.md | 솔직/직설, 드워프 장인 |
| npc-template.md | docs/locations/*.md | 마을 주인, 상인, etc. |
| gods-template.md | docs/world/gods.md | 실바누스, 비탈리스, 파툼, 마신 |

### 3. 캐릭터 Subagent YAML Front Matter 예시 (카렌)

```yaml
---
description: 카렌 - 인간, 여성, 개성: 검에서 불. 주인공의 첫 동료. 활발하고 솔직한 성격.
mode: subagent
model: inherit
temperature: 0.5
permission:
  edit: allow
  bash: ask
  webfetch: ask
color: "#FF6B6B"
---
```

### 4. Role-play 특화 Personality 예시 (카렌)

```
## 대화 스일
- 활발하고 적극적인 톤
- 정직하고 솔직한 표현
- 감정을 드러내는 표현 ("!", "...", etc.)

## 행동 패턴
- 상황에 적극적으로介入
- 동료를 챙기는 행동
- 가보/유물 찾기에 열정

## 1부 결말 관련
- 주인공 정체 알게 됨 → 적대감 → 전투 → 일부러 주인공의 손에 죽음
- 마지막 말: "인간으로... 남아줘..."
```

---

## 상태 관리 & 로그

### 1. 업데이트 파일

| 파일 | 업데이트 시점 | 내용 |
|------|---------------|------|
| current-state.md | 매 대화 후 | 장소, 시간, 현재 이벤트 |
| characters-state.md | 매 이벤트 후 | 캐릭터 관계, 위치, 상태 변화 |
| log-YYYY-MM-DD.md | 매 대화 | 대화 로그 append |

### 2. 로그 형식

```markdown
## [장소: 케룸 식당]
**시간**: 낮

**상황 설명**:
식당에서 주인과 손님 갈등이 일어나고 있다.

**주인공(사용자)**: 식당에 들어섰다.

**카렌**: "이런... 뭔가 문제가 있네."

**선택지**:
1. 갈등에介入한다
2. 관찰만 한다
3. 다른 테이블로 가서 카렌과 대화한다

---
```

---

## 호출 방식

### 1. 자동 호출

**상황 분석 → 캐릭터 위치 매칭 → 자동 호출**

| 장소 | 자동 호출 캐릭터 |
|------|------------------|
| 케룸 식당 | 카렌 |
| 숲 (루미아) | 하리 |
| 마을 (장비 수리) | 가른 |
| 여행 중 | 셀린 (도움 요청 시) |

### 2. 지정 호출

**사용자 입력: `@캐릭터명`**

| 명령 | 호출 |
|------|------|
| `@카렌` | karen.md Subagent |
| `@하리` | hari.md Subagent |
| `@셀린` | selin.md Subagent |
| `@가른` | garn.md Subagent |
| `@NPC:이름` | npc-template.md (특정 NPC) |
| `@신:이름` | gods-template.md (특정 신) |

---

## 예시 Workflow

### 1화: 케룸 도착

```
사용자: 케룸에 도착했다.

kirdia-simulator:
[상황 분석] 케룸 마을 입구, 낮, 맑은 날씨
[이벤트 매칭] 이벤트 1: 케룸 도착
[상태 업데이트] current-state.md: 장소=케룸 입구, 시간=낮
[로그 작성] log-2026-03-30.md: "케룸에 도착했다."

케룸의 평범한 마을 입구에 도착했습니다.
햇살이 따스하고, 마을 사람들이 오가고 있습니다.

[선택지]
1. 마을을 돌아본다
2. 식당에 들어간다
3. 다른 장소로 이동한다

---

사용자: 2. 식당에 들어간다

kirdia-simulator:
[상황 분석] 식당 입장
[이벤트 매칭] 이벤트 2: 식당 방문 + 이벤트 3: 식당 갈등
[캐릭터 호출] @카렌 (식당에 있음)
[상태 업데이트] current-state.md: 장소=케룸 식당

식당에 들어섰습니다. 안쪽에서 주인과 손님의 갈등이 일어나고 있습니다.
카렌이 테이블에서 갈등을 관찰하고 있습니다.

[카렌 Subagent 호출]

카렌: "어? 새로운 사람이 들어왔네. 안녕!"

...
```

---

## 범위

### 캐릭터 Subagents

- **주요 동료 4명**: 카렌, 하리, 셀린, 가른
- **NPC**: 마을 주인, 상인, 여행자, etc. (template 사용)
- **신들**: 실바누스, 비탈리스, 파툼, 마신 (template 사용)

### 상호작용 범위

- **대화형**: 텍스트 대화
- **상태 업데이트**: 시뮬레이션 상태 파일 자동 업데이트
- **로그 작성**: 대화 로그 저장

---

## 파일 위치

**agents 폴더**: `C:\Users\admin\Desktop\TestWebText\agents\`

- 프로젝트 내 위치
- 세계관 문서와 같은 프로젝트
- 이동/공유 편함

---

## 다음 단계

1. Design Doc Git commit
2. Spec review loop
3. 사용자 검토
4. writing-plans skill 호출 → implementation plan 생성