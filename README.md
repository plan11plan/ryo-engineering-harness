# ryo-engineering-harness

> My engineering playbook to help AI think and work like me.

AI가 나처럼 생각하고 일하도록 돕는 엔지니어링 플레이북입니다.
코드가 아니라 **문서**만 담는 저장소이고, 문서는 계속 추가·수정·삭제됩니다.

## 구조

| 경로 | 담는 것 |
| --- | --- |
| [`docs/principles/`](docs/principles/) | 판단 기준과 사고방식 — "왜 그렇게 하는가" |
| [`docs/workflows/`](docs/workflows/) | 일하는 순서와 절차 — "어떤 순서로 하는가" |
| [`docs/conventions/`](docs/conventions/) | 코드·커밋·문서 규칙 — "어떤 모양으로 하는가" |
| [`docs/decisions/`](docs/decisions/) | 내린 결정과 그 이유 — "무엇을 골랐고 왜인가" |
| [`commands/`](commands/) | Claude Code에서 바로 쓰는 명령어 — `.claude/commands/`에 복사해 사용 |
| [`skills/`](skills/) | AI가 일하는 방법을 담은 스킬 — 폴더째 `.claude/skills/`에 복사해 사용 |
| [`agent-workflow/`](agent-workflow/) | 여러 AI 에이전트에게 일을 나눠 맡기는 워크플로우 — `template/` 안의 파일을 프로젝트에 복사해 사용 |
| [`context/`](context/) | 파일마다 남기는 맥락 — 왜 올렸고 어떤 문제를 풀려던 것인가 |
| [`templates/`](templates/) | 새 문서를 쓸 때 복사하는 틀 |
| [`AGENTS.md`](AGENTS.md) | AI가 이 저장소를 읽는 방법 |

전체 문서 목록은 [`docs/README.md`](docs/README.md)에 있습니다.

## AI에게 쓰게 하는 법

- 이 저장소를 통째로 넘길 때: `AGENTS.md`부터 읽게 합니다.
- 다른 프로젝트에서 쓸 때: 그 프로젝트의 `AGENTS.md`나 `CLAUDE.md`에서 필요한 문서를 링크하거나 가져옵니다.

## 문서를 고칠 때

1. 새 문서는 [`templates/doc.md`](templates/doc.md)를 복사해 알맞은 폴더에 둡니다.
2. 파일 이름은 영어 소문자 kebab-case로 씁니다. 예: `code-review.md`
3. 문서를 추가·삭제·이름 변경하면 [`docs/README.md`](docs/README.md)의 목록도 같이 고칩니다.
4. 문서 하나에는 주제 하나만 담습니다. 길어지면 나눕니다.
5. 파일을 올리거나 고치거나 지울 때마다 [`context/`](context/)에 맥락을 남깁니다. 틀은 [`templates/context.md`](templates/context.md)입니다.
