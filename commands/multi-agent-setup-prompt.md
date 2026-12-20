# multi-agent 처음 설정 프롬프트

- Orca를 처음 설치한 사람이 `multi-agent.md`를 바로 쓸 수 있게 준비시키는 프롬프트다
- 쓰는 법: Orca에서 Claude 채팅을 열고 `multi-agent.md`를 첨부한 뒤, 아래 상자 안의 내용을 그대로 붙여 넣는다
- 설치 명령은 macOS 기준이다

```
첨부한 multi-agent.md를 이 컴퓨터에서 바로 쓸 수 있게 준비해줘.
이 파일은 Orca 탭을 9칸 에이전트 팀(Claude·Codex)으로 나누고 일을 나눠 맡기는 /multi-agent 커맨드다.
준비만 하고, 팀을 띄우거나 작업을 시작하지는 마.

1. 도구 확인과 설치 (없거나 낡았으면 설치·업데이트)
   - git, jq: `git --version`, `jq --version`. jq가 없으면 `brew install jq`
   - Claude Code: `claude update`로 최신으로
   - Codex: 없으면 `brew install --cask codex` (또는 `npm install -g @openai/codex`), 있으면 최신으로
   - Orca CLI: `"${ORCA_CLI_COMMAND:-orca}" --version`이 되는지 본다. 안 되면 Orca를 최신으로 업데이트하라고 알려 준다

2. Claude 플러그인 설치 (이미 있으면 건너뛴다)
   - `claude plugin install superpowers@claude-plugins-official`
   - `claude plugin marketplace add phuryn/pm-skills` 후 `claude plugin install pm-execution@pm-skills`

3. 로그인 확인. 로그인은 대신 하지 말고, 안 돼 있으면 방법을 알려 주고 내가 끝낼 때까지 기다린다
   - `claude -p --permission-mode auto "ok라고만 답해"`가 답하는지. 자동 모드를 못 쓴다고 나오면 그대로 알려 준다
   - `codex login status`. 안 돼 있으면 터미널에서 `codex login`을 하라고 알려 준다

4. /multi-agent 커맨드 설치
   - 첨부 파일을 한 글자도 바꾸지 말고 `~/.claude/commands/multi-agent.md`로 복사한다
   - 그 자리에 다른 파일이 있으면 `multi-agent.md.bak`으로 남긴다

5. 작업할 프로젝트 준비 (어떤 폴더인지 나에게 묻는다)
   - git 저장소이고 커밋이 하나 이상 있어야 한다. 아니면 `git init`과 첫 커밋을 해도 되는지 묻는다
   - Orca에 프로젝트로 등록돼 있는지 `"${ORCA_CLI_COMMAND:-orca}" repo list --json`으로 본다. 없으면 `repo add --path <폴더>`로 등록한다
   - Claude가 그 폴더를 신뢰해야 한다. 안 돼 있으면 Orca에서 그 폴더의 터미널 탭에 `claude`를 띄우고, 내가 직접 "Yes, I trust this folder"를 고르게 한다. 신뢰 화면은 대신 고르지 않는다

6. 정리해서 알려 줘
   - 설치한 것, 이미 있어서 건너뛴 것, 내가 직접 해야 하는 것
   - 사용법: Orca의 Claude(터미널이나 채팅)에서 `/multi-agent <요청>`. 채팅에서 부르면 `multi-agent` 탭이 새로 열리고, 그 탭 왼쪽 칸이 코디네이터다

지킬 것
- 이 일과 상관없는 설정은 바꾸지 않는다
- 실패한 단계는 오류를 그대로 보여 주고, 다음에 어떻게 할지 묻는다
```
