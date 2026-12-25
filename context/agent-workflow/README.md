# agent-workflow 맥락

- 파일: [`agent-workflow/README.md`](../../agent-workflow/README.md)와 [`agent-workflow/template/`](../../agent-workflow/template/) 안의 파일 전체
- 올린 날: 2026-12-25
- 마지막 수정: 2026-12-25

## 왜 올렸나

AI와 끝까지 개발하면서도 판단과 검증은 AI에게 통째로 맡기지 않으려고 만든 워크플로우예요.

## 어떤 문제가 있었나

- 임의로 정하는 문제: 요구사항이 모호하면 AI가 알아서 골라요. 그래서 challenge Agent가 먼저 반박하고, 개발자가 정해서 승인해요.
- 스스로 통과시키는 문제: 코드를 쓴 Agent는 자기 실수를 놓치기 쉬워요. 그래서 verify Agent가 새 폴더에서 직접 실행하고, review Agent가 따로 읽어요.
- 설명하지 못하는 문제: AI가 쓴 코드는 이유를 답하기 어려워요. 그래서 결정한 이유와 프롬프트를 기록하고, 핵심 코드는 개발자가 직접 읽어요.

## 무엇을 해결하고 싶었나

판단과 검증을 AI에게 통째로 맡기지 않는 것. 문제마다 어떻게 풀었는지는 위에 함께 적었다.

## 올릴 때 정한 것

원본은 파일이 모두 한 폴더에 있었다. 올리면서 My Friend(AI)가 아래를 제안했고 Ryo가 승인했다.

- 설명 문서(`README.md`, `workflow.png`)는 맨 앞에 두고, 프로젝트에 복사할 파일은 `template/`에 모았다. 폴더를 열면 설명이 바로 보이고, `template/` 안의 것만 복사하면 되기 때문이다.
- `README.md`의 링크와 파일 위치를 새 배치에 맞추고, "시작하기"에 복사 단계를 넣었다.
- `coordinator.md`에서 feature Agent를 최대 셋까지 동시에 맡긴다는 문장을 뺐다. feature Agent는 매번 `docs/API.md`와 `scripts/check.sh`를 고치므로 항상 겹치고, `README.md`에는 하나씩 만든다고 적혀 있었다.
- `coordinator.md`에 승인 뒤 `docs/PLAN.md`와 `AGENTS.md`를 커밋한다는 문장을 넣었다. verify Agent는 커밋된 파일만 받기 때문이다.
- 나머지 지침은 원본 그대로 올렸다.
- 고친 뒤 에이전트를 실제로 돌려 보지는 않았다.

## 변경 기록

- 2026-12-25: 처음 올림
- 2026-12-25: Ryo가 준 수정본(`ai-agent-workflow.zip`)으로 바꿈
  - 요구사항을 먼저 묻고 기록하는 `grill` 스킬과 요구사항 문서 양식 `docs/REQUIREMENTS.md`가 새로 들어왔다. 에이전트 지침 여섯 개와 `AGENTS.md`, `README.md`, `workflow.png`도 수정본으로 바꿨다. 위 "올릴 때 정한 것"의 `coordinator.md` 두 가지는 수정본에도 반영되어 있다.
  - "불필요한 파일은 빼"라는 Ryo의 요청에 따라 `install.sh`는 올리지 않았다. `template/`을 복사하면 같은 배치가 되기 때문이다. My Friend(AI)가 고른 것이다.
  - `README.md`의 설치 안내는 `install.sh` 대신 복사 명령과 직접 맞출 것으로 바꿨다. 지침 파일은 수정본 그대로다.
  - 에이전트를 실제로 돌려 보지는 않았다.
