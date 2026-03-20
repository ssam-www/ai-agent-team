# 원본 경로 기록

> 이 repo는 두 곳의 파일을 합쳐서 구성되었습니다.
> 실제 Claude Code에서 운영할 때는 아래 원본 경로에 파일을 배치해야 합니다.

## 1. 에이전트 팀 (agents/)

**원본 경로:** `~/.claude/agents/`

```
~/.claude/agents/
├── MEMORY.md              ← 영구 기억 (CEO 프로필, 전략, 의사결정)
├── HEARTBEAT.md           ← 단기 기억 (오늘의 할 일, 진행 상황)
├── chief-of-staff.md      ← 비서실장 프로필
├── biz-team/              ← 문과팀 (7명)
│   ├── biz-researcher.md
│   ├── tech-researcher.md
│   ├── writer.md
│   ├── content-creator.md
│   ├── analyst.md
│   ├── strategist.md
│   └── proposal-maker.md
├── dev-team/              ← 이과팀 (5명)
│   ├── builder.md
│   ├── designer.md
│   ├── qa-tester.md
│   ├── devops.md
│   └── data-engineer.md
└── support-team/          ← 지원팀 (2명)
    ├── memory-manager.md
    └── scheduler.md
```

**왜 이 경로인가:**
- `~/.claude/agents/`는 Claude Code의 글로벌 경로로, 어떤 프로젝트에서든 에이전트를 호출할 수 있습니다.
- 프로젝트에 종속되지 않는 "회사 단위" 팀이므로 글로벌 위치가 적합합니다.

## 2. 참조 문서 (참조문서/)

**원본 경로:** `~/Desktop/OS_에이전트팀과 Skill/Reverse/참조문서/`

```
참조문서/
├── 팀구성도.md            ← 15명 조직도 + 역할 요약 + 협업 패턴
├── 메모리시스템-설명.md     ← MEMORY.md/HEARTBEAT.md 구조 및 사용법
└── 사용가이드.md           ← /team 명령어 사용법 + 예시
```

**왜 이 경로인가:**
- 참조 문서는 에이전트 팀의 구조를 설명하는 문서로, 프로젝트 디렉토리에 위치합니다.
- 에이전트 팀을 처음 세팅하거나 다른 사람에게 공유할 때 참고용으로 사용합니다.

## 3. 비서실장 스킬 (별도)

**원본 경로:** `~/.claude/skills/agent-team/SKILL.md`

- 이 repo에는 포함되지 않았습니다.
- `/team` 명령어로 비서실장을 호출하는 스킬 정의 파일입니다.
- 필요 시 `~/.claude/skills/agent-team/` 디렉토리를 만들고 SKILL.md를 작성하세요.

## 설치 방법

```bash
# 1. 에이전트 프로필 복사
cp -r agents/* ~/.claude/agents/

# 2. MEMORY.md 템플릿을 본인 정보로 수정
vi ~/.claude/agents/MEMORY.md

# 3. (선택) 비서실장 스킬 설치
mkdir -p ~/.claude/skills/agent-team/
# SKILL.md는 별도 작성 필요
```
