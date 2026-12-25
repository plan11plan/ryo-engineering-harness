# AI 에이전트 워크플로우

개발자는 코디네이터 Agent하고만 대화하며 판단하고 승인합니다. 코디네이터 Agent는 정해지지 않은 요구사항을 먼저 묻고 기록합니다. 이어서 만들기, 검사, 반박을 서로 다른 Agent에게 맡기고 결과를 모아 보고합니다.

코드를 만든 Agent가 자기 코드의 통과를 정하지 않고, 중요한 결정은 개발자가 합니다.

## 구조도

![개발자와 코디네이터 Agent, 다섯 Agent의 흐름](workflow.png)

## 에이전트별 책임

이름을 누르면 각 Agent의 지침이 열립니다.

| 이름 | 책임 | 하지 않는 일 | 넘기는 것 | 모델 |
|---|---|---|---|---|
| 개발자 | 판단, 승인, 고칠 지적 결정, 제출이나 PR | Agent마다 따로 지시하기 | 결정과 이유 | |
| [코디네이터 Agent](template/.claude/agents/coordinator.md) | 요구사항 묻고 기록하기, 작업 나누기, Agent 사이 조율, 개발자에게 보고, 프롬프트 이력 저장 | 코드 쓰기, 개발자의 판단을 바꾸거나 요약하기 | 요구사항 문서, 작업 계획, 지시, 보고 | Opus 5.6 |
| [challenge Agent](template/agents/challenge.md) | 시작 문서와 요구사항 문서만 읽고 빠진 것, 서로 맞지 않는 것, 다른 방법 찾기 | 파일 고치기, 문서에 없는 내용 짐작하기 | 질문, 반박과 대안 | GPT-6.3 Astra |
| [core Agent](template/.claude/agents/core.md) | 실행 뼈대, 핵심 기능, README.md, API 문서, 검사 스크립트 만들기 | 자기 코드의 통과를 스스로 정하기 | 코드, 테스트, 문서 | Opus 5.6 |
| [verify Agent](template/agents/verify.md) | 새 폴더에서 README.md대로 실행하고, API 문서와 검사 스크립트로 확인하기 | 코드를 읽거나 고치기 | 통과 여부, 실패한 내용과 다시 해 보는 방법 | GPT-6.2 Sol |
| [review Agent](template/agents/review.md) | 검사를 통과한 핵심 코드를 새 세션에서 한 번 읽고 문제 찾기 | 코드 고치기 | 지적 목록 | GPT-6.2 Sol |
| [feature Agent](template/.claude/agents/feature.md) | 추가 기능을 하나씩 만들고 API 문서에 더하기 | 핵심 코드 구조 바꾸기 | 코드, 테스트, 문서 | Opus 5.6 |

## 진행 순서

1. 개발자가 시작 문서와 자신의 판단을 코디네이터 Agent에게 전합니다.
2. 코디네이터 Agent가 정해지지 않은 요구사항을 추천 답과 함께 묻고, 개발자가 정한 것을 요구사항 문서에 기록합니다.
3. challenge Agent가 문서만 읽고 빠진 것과 다른 방법을 찾습니다. 개발자가 답하면 코디네이터 Agent가 작업 계획을 세웁니다.
4. 개발자가 작업 계획과 검사할 항목을 **승인**합니다.
5. core Agent가 실행 뼈대와 핵심 기능을 만들어 커밋합니다.
6. verify Agent가 그 커밋을 새 폴더에 받아 검사합니다.
7. 통과하면 review Agent가 핵심 코드를 한 번 읽고 문제를 지적합니다. 개발자도 핵심 코드를 직접 읽습니다.
8. 개발자가 고칠 지적을 정합니다. core Agent가 고치고 검사를 다시 통과하면 다음 단계를 **승인**합니다.
9. feature Agent가 추가 기능을 하나씩 만들고, 그때마다 verify Agent가 검사합니다.
10. 코디네이터 Agent가 결과를 보고하면 개발자가 원격 저장소에 올려 제출하거나 PR을 만듭니다.

작은 작업은 개발자가 동의하면 challenge와 review를 건너뜁니다. 검사에 실패하면 코드를 쓴 Agent가 고칩니다. 같은 작업이 세 번 실패하면 멈추고 개발자에게 묻습니다.

## 준비

- Claude Code 2.1.277 이상과 Codex CLI에 로그인되어 있어야 합니다.
- macOS나 Linux의 터미널에서 씁니다. Windows에서는 WSL을 씁니다.
- 아래 두 명령에 답이 오는지 확인합니다. 쓸 수 없는 모델이면 복사한 뒤 `.claude/agents/coordinator.md`에서 바꿉니다.

  ```bash
  codex exec -m gpt-6.3-astra "hi"
  codex exec -m gpt-6.2-sol "hi"
  ```

## 설치

[`template/`](template/) 안의 파일을 프로젝트 루트에 복사합니다. 프로젝트는 Git 저장소여야 하고, `-n`을 붙이면 이미 있는 파일은 덮어쓰지 않습니다. 명령은 이 `README.md`가 있는 폴더에서 실행합니다.

```bash
cp -Rnv template/. ~/내-프로젝트/
```

복사하면 파일이 이렇게 들어갑니다. `.claude`는 숨김 폴더라 Finder에서는 **Cmd+Shift+.** 을 눌러야 보입니다.

```text
내-프로젝트/
├── AGENTS.md                  모든 Agent가 함께 지키는 규칙
├── .claude/agents/            Claude Code로 실행하는 Agent
│   ├── coordinator.md
│   ├── core.md
│   └── feature.md
├── .claude/skills/grill/
│   └── SKILL.md               요구사항을 묻고 기록하는 방법
├── agents/                    Codex로 실행하는 Agent
│   ├── challenge.md
│   ├── verify.md
│   └── review.md
└── docs/
    └── REQUIREMENTS.md        요구사항 문서 양식
```

프로젝트에 따라 직접 맞출 것이 있습니다.

- `AGENTS.md`가 이미 있으면 `template/AGENTS.md`를 `AGENTS.workflow.md`라는 이름으로 복사하고, `CLAUDE.local.md`에 `@AGENTS.md`와 `@AGENTS.workflow.md`를 한 줄씩 적습니다. 코디네이터 Agent에게 공통 규칙이 `AGENTS.workflow.md`에 있다고 알립니다.
- `CLAUDE.md`나 `CLAUDE.local.md`가 있으면 Claude Code가 `AGENTS.md`를 읽지 않으므로 `CLAUDE.local.md`에 `@AGENTS.md`를 적습니다.
- 회사나 팀 프로젝트처럼 PR에 이 파일들을 넣지 않으려면 복사한 파일과 `PROBLEM.md`, `docs/PLAN.md`, `prompts/`를 `.git/info/exclude`에 적습니다. 코디네이터 Agent에게 워크플로우 파일은 커밋하지 않는다고 알립니다.
- `CLAUDE.local.md`를 만들었다면 그것도 `.git/info/exclude`에 적습니다.

## 시작하기

1. 시작 문서를 프로젝트 루트에 `PROBLEM.md`로 넣습니다. 만들 것이나 고칠 문제를 적은 문서입니다. PR에서 빼기로 한 것이 아니라면 복사한 파일과 함께 커밋합니다.
2. 프로젝트 루트에서 코디네이터 Agent를 실행합니다.

   ```bash
   claude --agent coordinator
   ```

3. 시작 문서를 읽고 내린 자신의 판단과 이유를 전합니다. 설치하면서 코디네이터 Agent에게 알리기로 한 것이 있다면 함께 알립니다. 이어서 코디네이터 Agent의 질문에 답합니다.

프로젝트의 빌드, 실행, 테스트 방법을 적는 `README.md`는 core Agent가 만듭니다.

## 이미 코드가 있는 프로젝트에 쓸 때

- 새 브랜치를 먼저 만듭니다.
- API 문서나 검사 방법이 `docs/API.md`, `scripts/check.sh`가 아닌 곳에 있으면 코디네이터 Agent에게 알립니다.
- 회사 코드라면 Claude와 Codex에 보내도 되는지 먼저 확인합니다.
- Gradle을 쓰지 않으면 `coordinator.md`의 `--add-dir "$HOME/.gradle"`을 그 빌드 도구의 캐시 폴더로 바꿉니다.
- 다음 기능을 시작할 때는 `PROBLEM.md`와 `docs/PLAN.md`를 새로 쓰고, `docs/REQUIREMENTS.md`는 이어서 고칩니다.

요구사항을 묻는 방법은 Matt Pocock의 [grilling](https://github.com/mattpocock/skills)을, 문서만 읽고 확인하는 방법은 Jesse Vincent의 [Superpowers](https://github.com/obra/superpowers)를 참고했습니다.
