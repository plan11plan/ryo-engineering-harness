# AI 에이전트 워크플로우

개발자는 코디네이터 Agent하고만 대화하며 판단하고 승인합니다. 코디네이터 Agent는 만들기, 검사, 반박을 서로 다른 Agent에게 맡기고 결과를 모아 보고합니다.

코드를 만든 Agent가 자기 코드의 통과를 정하지 않고, 중요한 결정은 개발자가 합니다.

## 구조도

![개발자와 코디네이터 Agent, 다섯 Agent의 흐름](workflow.png)

## 에이전트별 책임

이름을 누르면 각 Agent의 지침이 열립니다.

| 이름 | 책임 | 하지 않는 일 | 넘기는 것 | 모델 |
|---|---|---|---|---|
| 개발자 | 판단, 승인, 고칠 지적 결정, 제출 | Agent마다 따로 지시하기 | 결정과 이유 | |
| [코디네이터 Agent](template/.claude/agents/coordinator.md) | 작업 나누기, Agent 사이 조율, 개발자에게 보고, 프롬프트 이력 저장 | 코드 쓰기, 개발자의 판단을 바꾸거나 요약하기 | 작업 계획, 지시, 보고 | Opus 5.6 |
| [challenge Agent](template/agents/challenge.md) | 작업을 시작하기 전에 빠진 점과 다른 방법 찾기 | 파일 고치기 | 반박과 대안 | GPT-6.3 Astra |
| [core Agent](template/.claude/agents/core.md) | 실행 뼈대, 핵심 기능, README.md, API 문서, 검사 스크립트 만들기 | 자기 코드의 통과를 스스로 정하기 | 코드, 테스트, 문서 | Opus 5.6 |
| [verify Agent](template/agents/verify.md) | 새 폴더에서 README.md대로 실행하고, API 문서와 검사 스크립트로 확인하기 | 코드를 읽거나 고치기 | 통과 여부, 실패한 내용과 다시 해 보는 방법 | GPT-6.2 Sol |
| [review Agent](template/agents/review.md) | 검사를 통과한 핵심 코드를 새 세션에서 한 번 읽고 문제 찾기 | 코드 고치기 | 지적 목록 | GPT-6.2 Sol |
| [feature Agent](template/.claude/agents/feature.md) | 추가 기능을 하나씩 만들고 API 문서에 더하기 | 핵심 코드 구조 바꾸기 | 코드, 테스트, 문서 | Opus 5.6 |

## 진행 순서

1. 개발자가 시작 문서와 자신의 판단을 코디네이터 Agent에게 전합니다.
2. challenge Agent가 빠진 점과 다른 방법을 찾고, 코디네이터 Agent가 이를 반영해 작업 계획을 세웁니다.
3. 개발자가 작업 계획과 검사할 항목을 **승인**합니다.
4. core Agent가 실행 뼈대와 핵심 기능을 만들어 커밋합니다.
5. verify Agent가 그 커밋을 새 폴더에 받아 검사합니다.
6. 통과하면 review Agent가 핵심 코드를 한 번 읽고 문제를 지적합니다. 개발자도 핵심 코드를 직접 읽습니다.
7. 개발자가 고칠 지적을 정합니다. core Agent가 고치고 검사를 다시 통과하면 다음 단계를 **승인**합니다.
8. feature Agent가 추가 기능을 하나씩 만들고, 그때마다 verify Agent가 검사합니다.
9. 코디네이터 Agent가 결과를 보고하면 개발자가 GitHub 레포에 올려 제출합니다.

검사에 실패하면 코드를 쓴 Agent가 고칩니다. 같은 문제로 세 번 실패하면 멈추고 개발자에게 묻습니다.

## 파일 위치

[`template/`](template/) 안의 파일을 프로젝트에 복사하면 이렇게 놓입니다.

```text
프로젝트/
├── AGENTS.md              모든 Agent가 함께 지키는 규칙
├── PROBLEM.md             시작 문서 (직접 넣음)
├── .claude/agents/        Claude Code로 실행하는 Agent
│   ├── coordinator.md
│   ├── core.md
│   └── feature.md
└── agents/                Codex로 실행하는 Agent
    ├── challenge.md
    ├── verify.md
    └── review.md
```

프로젝트 루트의 `README.md`는 빌드, 실행, 테스트 방법을 적는 별도 문서이고 core Agent가 만듭니다.

## 시작하기

Claude Code와 Codex CLI에 로그인되어 있어야 합니다. 프로젝트는 Git 저장소여야 합니다.

1. `template/` 안의 파일을 숨김 폴더 `.claude/`까지 프로젝트 루트에 복사합니다. 이미 있는 `AGENTS.md`는 덮어쓰므로 먼저 확인합니다.

   ```bash
   cp -R template/. <프로젝트 경로>/
   ```

2. 시작 문서를 프로젝트 루트에 `PROBLEM.md`로 넣습니다.
3. 프로젝트 루트에서 코디네이터 Agent를 실행합니다.

   ```bash
   claude --agent coordinator
   ```

4. 시작 문서를 읽고 내린 자신의 판단과 이유를 전합니다.

Gradle을 쓰지 않는 프로젝트라면 `coordinator.md`의 `--add-dir "$HOME/.gradle"`을 그 빌드 도구의 캐시 폴더로 바꿉니다.
