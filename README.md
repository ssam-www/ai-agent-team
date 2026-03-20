# AI Agent Team for Claude Code

> 코드를 한 줄도 못 쓰던 문과 출신이 3주 만에 구축한 AI 에이전트 팀 15명 시스템

## What is this?

Claude Code 위에서 동작하는 **15명의 AI 에이전트 팀** 구성 템플릿입니다.
비서실장 에이전트가 업무를 분석하고, 적절한 전문 에이전트에게 자동으로 배분합니다.

```
              CEO (You)
                │
          Chief of Staff (비서실장)
           ┌────┼────┐
      문과팀(7)  이과팀(5)  지원팀(2)
```

## Team Structure

### 비서실장 (1명)
| Agent | Role |
|-------|------|
| chief-of-staff | 업무 분석, 에이전트 배분, 품질 관리, CEO 소통 |

### 문과팀 — Business (7명)
| Agent | Role |
|-------|------|
| biz-researcher | 시장 리서치, 경쟁사 분석 |
| tech-researcher | 기술 트렌드, 도구 조사 |
| writer | 보고서, 제안서, 이메일 |
| content-creator | SNS, 블로그, LinkedIn |
| analyst | 데이터 분석, KPI 추적 |
| strategist | 전략 수립, OKR, 의사결정 |
| proposal-maker | 제안서, IR 자료, 피치덱 |

### 이과팀 — Engineering (5명)
| Agent | Role |
|-------|------|
| builder | 코딩, 자동화, 프로토타입 |
| designer | UI/UX, 와이어프레임 |
| qa-tester | 테스트, 버그, 품질 관리 |
| devops | 배포, 인프라, CI/CD |
| data-engineer | 데이터 파이프라인, 대시보드 |

### 지원팀 — Support (2명)
| Agent | Role |
|-------|------|
| memory-manager | 기억 관리, 컨텍스트 승급 |
| scheduler | 일정 관리, 우선순위 |

## Memory System

```
MEMORY.md    → 영구 기억 (CEO 프로필, 전략, 의사결정 로그)
HEARTBEAT.md → 단기 기억 (오늘의 할 일, 진행 상황, 블로커)
```

- memory-manager가 기억의 승급/폐기를 판단
- "기억해"라고 하면 즉시 영구 기억에 저장
- 3회 이상 반복 참조되면 자동 승급 제안

## Quick Start

```bash
# 1. Clone
git clone <repo-url>
cd ai-agent-team

# 2. 에이전트 프로필 설치
cp -r agents/* ~/.claude/agents/

# 3. MEMORY.md를 본인 정보로 수정
vi ~/.claude/agents/MEMORY.md

# 4. (선택) 비서실장 스킬 설치 — ORIGIN_PATHS.md 참조
```

## Usage

```bash
# 비서실장에게 맡기기
/team 국내 AI 에듀테크 시장 분석해줘

# 특정 에이전트 직접 호출
/team @builder 로그인 페이지 만들어줘
/team @content-creator LinkedIn 글 써줘

# 복합 프로젝트
/team 새 B2B SaaS 제품 기획 → 시장 조사부터 MVP 설계까지
```

## Recommended Model Assignment

| Model | Agents | Use Case |
|-------|--------|----------|
| **Opus** (5) | chief-of-staff, writer, content-creator, strategist, proposal-maker | 판단, 창의, 전략, 설득 |
| **Sonnet** (6) | biz-researcher, tech-researcher, analyst, builder, designer, data-engineer | 리서치, 코딩, 분석 |
| **Haiku** (4) | qa-tester, devops, memory-manager, scheduler | 반복, 검증, 정리 |

## File Structure

```
.
├── README.md
├── ORIGIN_PATHS.md          ← 원본 경로 기록 (두 소스의 차이 설명)
├── agents/                  ← 에이전트 프로필 (원본: ~/.claude/agents/)
│   ├── MEMORY.md            ← 영구 기억 템플릿
│   ├── HEARTBEAT.md         ← 단기 기억
│   ├── chief-of-staff.md
│   ├── biz-team/
│   ├── dev-team/
│   └── support-team/
└── 참조문서/                 ← 참조 문서 (원본: 프로젝트 디렉토리)
    ├── 팀구성도.md
    ├── 메모리시스템-설명.md
    └── 사용가이드.md
```

## Philosophy

> "AI야 이거 해줘"라고 하지 않았습니다.
> 반복되는 업무를 먼저 식별하고,
> 각 작업을 전문화된 에이전트로 나누고,
> 컨텍스트를 MD 파일로 관리해 에이전트가 기억하게 만들었습니다.
> 사람은 판단과 방향 설정에만 집중합니다.

## License

MIT
