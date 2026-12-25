# 문서 목록

문서를 추가·삭제·이름 변경할 때마다 이 목록을 같이 고칩니다.

## [principles](principles/) — 판단 기준과 사고방식

아직 문서가 없습니다.

## [workflows](workflows/) — 일하는 순서와 절차

아직 문서가 없습니다.

## [conventions](conventions/) — 코드·커밋·문서 규칙

아직 문서가 없습니다.

## [decisions](decisions/) — 내린 결정과 그 이유

아직 문서가 없습니다.

## [commands](../commands/) — Claude Code 명령어

- [`ko-edit`](../commands/ko-edit.md) — 이력서와 포트폴리오의 한국어 문장을 교정하는 `/ko-edit` 명령어. 교정 기록 381건을 사례로 담고 있다.
- [`multi-agent`](../commands/multi-agent.md) — Orca 탭을 9칸 에이전트 팀(Claude, Codex)으로 나누고 이 세션을 코디네이터로 만드는 `/multi-agent` 명령어. 설정 스크립트까지 파일 하나에 들어 있다.
- [`multi-agent-setup-prompt`](../commands/multi-agent-setup-prompt.md) — Orca를 처음 설치한 사람이 `multi-agent`를 바로 쓸 수 있게 준비시키는 프롬프트. `multi-agent.md`를 첨부하고 붙여 넣어 쓴다.

## [skills](../skills/) — 스킬

- [`write-pr`](../skills/write-pr/SKILL.md) — PR 제목과 본문을 쓰는 스킬. 문제 발견 경로, 대안 검토, 구조도, 코드 발췌를 넣는다. 완성된 모양은 [`example.md`](../skills/write-pr/example.md)에 있다.

## [agent-workflow](../agent-workflow/) — 에이전트 워크플로우

- [`agent-workflow`](../agent-workflow/README.md) — 시작 문서를 받아 결과물을 제출하거나 PR로 만드는 워크플로우. 개발자는 코디네이터 Agent하고만 대화하고, 만들기·검사·반박은 서로 다른 Agent(Claude, Codex)가 맡는다.
