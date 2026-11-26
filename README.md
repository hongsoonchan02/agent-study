# agent-study

AI 에이전트를 **쓰는 사람이자 만드는 사람**이 되기 위한 학습 레포입니다.
코딩 에이전트를 하네스·스킬스·SDD로 통제해서 쓰고, 같은 구조를 Python으로 프레임워크 없이 직접 만들어 봅니다.
여기서 익힌 역량은 실사용자가 있는 Spring Boot 서비스(개인 프로젝트, 별도 레포)에 넣어서 증명합니다.

## 도구
| 용도 | 도구 |
|---|---|
| 코딩 에이전트 | Antigravity IDE (주력). 병렬 에이전트가 필요해지면 Antigravity 2.0 앱 추가 |
| 규칙 | `AGENTS.md` (+ 필요하면 `.agents/rules/`) |
| 스킬 | `.agents/skills/<이름>/SKILL.md` (Agent Skills 표준) |
| MCP·hooks | `mcp_config.json`, `hooks.json` |
| LLM API | Gemini API (`google-genai` Python SDK, function calling) |

## 운영 방식
- **A. 사용 트랙**: Antigravity를 매일 실제 작업에 사용 (AGENTS.md, Rules·Skills·Workflows, hooks, MCP, SDD)
- **B. 구현 트랙**: Python + Gemini API로 에이전트 루프 → 하네스 → eval·관측을 직접 구현
- **실패 노트**: 에이전트가 틀릴 때마다 [failure-notes.md](failure-notes.md)에 기록하고, 하네스(환경)로 막는 방법을 찾는다
- **Python**: 만들면서 모르는 문법만 그때그때 공부하고 [python-notes.md](python-notes.md)에 기록

## 로드맵
| 단계 | 기간 | 이 레포 (B 트랙) | 개인 프로젝트 |
|---|---|---|---|
| 0. 기반 | 2026-11-26 ~ 12-21 | Gemini API 호출 → 멀티턴 챗봇 → 구조화 출력 → function calling, 토큰·비용 로그, pytest | 아이디어 3개 |
| 1. 에이전트 루프 | 12-22 ~ 2027-01-24 | 도구 3개(파일 읽기·쓰기, bash) 최소 에이전트, 미니 eval | 01-24 주제 확정 |
| 2. 하네스 & 보안 | 01-25 ~ 02-21 | 허용 목록, 샌드박스, 비밀 정보 차단, 인젝션 실험 | LLM 없는 첫 배포 |
| 3. LLM 기능 & MCP | 02-22 ~ 03-21 | 컨텍스트 2기법 비교, MCP 클라이언트 | RAG, Spring AI MCP 서버 |
| 4. 평가·관측 & 운영 | 03-22 ~ 04-18 | eval 세트, LangGraph 비교 | eval CI, 비용 대시보드 |
| 5. 포트폴리오·지원 | 04-19 ~ 05월 | 정리, 블로그 | 운영 계속 |

## 진행 기록
- 2026-11-17: 레포 생성
- 2026-11-26: AI 도구를 Antigravity·Gemini로 전환, 일정 1주 순연 후 0단계 재시작
- 2026-11-26: Antigravity는 IDE부터 설치 (앱은 필요할 때 추가)

## 원칙
- 읽기 1 : 만들기 2. 매주 코드가 남아야 한다.
- 구현 코드는 직접 짜고, 에이전트는 리뷰용으로 쓴다.
- 하네스를 바꿀 때마다 eval로 효과를 확인한다.
