# 키르디아 시뮬레이터 Agents

## 개요

키르디아 웹소설 세계관 시뮬레이션을 위한 Agent 시스템.

## 구성

### Primary Agent
- **kirdia-simulator.md** - GM 스일의 토리 시뮬레이터

### 캐릭터 Subagents
- **karen.md** - 카렌 (인간, 여성, 검에서 불)
- **hari.md** - 하리 (바람의 정령)
- **selin.md** - 셀린 (엘프, 중상 치료)
- **garn.md** - 가른 (드워프, 장비 수리)

### Template Subagents
- **npc-template.md** - NPC Role-play 템플릿
- **gods-template.md** - 신들 Role-play 템플릿

## 사용 방법

### 1. Primary Agent 시작
OpenCode에서 `kirdia-simulator`를 Primary Agent로 선택하여 세션 시작.

### 2. 캐릭터 호출
- **자동 호출**: 상황에 맞는 캐릭터가 자동 호출
- **지정 호출**: `@카렌`, `@하리`, `@셀린`, `@가른`, `@NPC:이름`, `@신:이름`

### 3. 상태 파일
- `docs/simulation/current-state.md` - 현재 상태
- `docs/simulation/characters-state.md` - 캐릭터 상태
- `docs/simulation/logs/log-YYYY-MM-DD.md` - 대화 로그

## 참조 문서

- `docs/characters/sub/*.md` - 캐릭터 기본 정보
- `docs/world/gods.md` - 신들 정보
- `docs/simulation/events-history.md` - 이벤트 순서