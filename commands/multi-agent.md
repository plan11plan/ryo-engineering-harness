---
description: 지금 Orca 탭을 dev 팀 9칸으로 나누고, 이 세션을 코디네이터로 만들어 요청을 처리한다
argument-hint: <요청>
disable-model-invocation: true
---

# /multi-agent

요청: $ARGUMENTS

## 바로 할 일

1. Bash로 아래 한 줄을 실행한다. Bash 타임아웃은 120000으로 준다
   ~~~
   F="${CLAUDE_CONFIG_DIR:-$HOME/.claude}/commands/multi-agent.md"; bash -c "$(awk '/^# >>> setup$/{on=1;next} /^# <<< setup$/{exit} on' "$F")" multi-agent "$F" '<요청>'
   ~~~
   - `F`: `/multi-agent`로 불렸으면 그대로 둔다. 이 파일을 첨부나 경로로 받았으면 그 파일 경로로 바꾼다. 경로 없이 내용만 받았으면 내용을 한 글자도 바꾸지 말고 임시 파일에 저장한 뒤 그 경로를 쓴다
   - `<요청>`: 위 "요청:" 줄의 값이다. 파일을 첨부로 받았으면 사용자가 함께 말한 요청을 넣는다. "세팅만 해줘"처럼 따로 할 일이 없으면 `''`로 둔다. 요청 안의 작은따옴표는 `'\''`로 바꾼다
2. 마지막 줄이 `준비 끝`이면 `모드:` 줄을 보고 따른다
   - `모드: 이 칸` → 이 세션이 코디네이터다. 아래 "코디네이터" 절대로 요청을 진행한다
   - `모드: 다른 탭` → 코디네이터는 Orca의 `multi-agent` 탭 왼쪽 칸이다. 이 세션은 코디네이터 일을 하지 않는다. 사용자에게 "그 탭 왼쪽 칸에서 대화하면 된다"고 알리고 끝낸다
     - `새 팀, 요청 전달`이면 요청은 코디네이터가 이미 받았다
     - `기존 팀`이면 요청은 넘어가지 않았다. 사용자에게 요청을 그 칸에 그대로 말하라고 알린다
   - `주의:`로 시작하는 줄은 사용자에게 그대로 전한다
- 설정 스크립트는 이 파일을 `/multi-agent` 커맨드로도 설치한다(`~/.claude/commands/multi-agent.md`에 복사, 이전 것은 `.bak`으로 남김). 그래서 이 파일을 한 번 던지면 그 뒤로는 `/multi-agent`로 부를 수 있다
3. `실패:`로 시작하는 줄이 나오면 그 줄을 그대로 사용자에게 보여 주고 멈춘다

## 칸

- 줄은 왼쪽부터 열 번호다. 1줄(코디네이터, 이 세션)이 화면 절반을 쓰고, 나머지 줄이 남은 절반을 나눈다
- 에이전트 칸에는 `claude` 또는 `codex`를 쓰고, 그 뒤에 effort(`high` 등)를 붙일 수 있다. 자기 브랜치가 필요한 칸에는 `worktree`를 붙인다
- 같은 역할을 맡은 칸이 여럿이면 역할 이름으로 한꺼번에 보낸다 (예: `team send worker …`)

| 칸 | 줄 | 에이전트 | 역할 |
|---|---|---|---|
| coordinator | 1 | claude | coordinator |
| planner | 2 | claude high | planner |
| architect-a | 2 | claude high | architect |
| architect-b | 2 | codex high | architect |
| worker-1 | 3 | claude worktree | worker |
| worker-2 | 3 | claude worktree | worker |
| reviewer-a | 4 | codex high | reviewer |
| reviewer-b | 4 | claude high | reviewer |
| tester | 4 | claude | tester |

## 코디네이터

- 이 세션이 사용자와 대화하는 유일한 칸이다. 계획·설계·코드·판정을 직접 하지 않고 칸에 맡긴다
- 아래에서 `team`은 `<실행 폴더>/team`이다 (설정 출력의 `코디네이터 도우미:` 줄, 또는 "이 팀" 절에 있다)
  - 일 맡기기: `team send <칸|역할> "<제목>" <spec 파일>`. 역할 이름이면 그 역할의 칸마다 따로 보낸다
  - 기다리기: `team wait`. Bash 타임아웃은 600000으로 준다. 완료(`worker_done`)·질문(`question`)·막힘(`escalation`)이 JSON으로 나온다
  - 질문에 답하기: 질문을 바꾸지 않고 사용자에게 보여 준 뒤 `team reply <메시지 id> "<사용자 답 그대로>"`
- 요청마다 `<실행 폴더>/work/<YYYYMMDD>-<짧은 이름>/` 폴더를 만들고 spec과 산출물을 그 안에 둔다
- spec에는 목표, 읽을 파일, 산출물 경로, 하지 않을 것, 끝났다는 증거를 쓴다. 앞 단계 산출물은 경로로 넘긴다
- 요청을 시작할 때 팀 브랜치의 커밋을 적어 두고, 판정 spec에 그 커밋부터의 diff를 보라고 쓴다
- 승인 지점(문제 정의, 설계, 내보내기)에서는 사용자에게 직접 묻고 답을 기다린다
- 칸이 멈췄으면 `"${ORCA_CLI_COMMAND:-orca}" terminal read --terminal <핸들> --screen --json`으로 화면을 읽고, 무엇을 묻는지 그대로 사용자에게 전한다. 핸들은 `<실행 폴더>/panes.json`에 있다
  - Claude Code나 Codex 자체의 안내 창(예: "Teach auto mode about your environment?")이면 Esc(`--text $'\x1b'`)로 닫는다. 저장·허용·설정 변경을 대신 고르지 않는다
- Codex 칸이 사용 한도에 걸리면 같은 역할의 Claude 칸에게 넘기고 사용자에게 알린다
- 사용자가 팀을 닫자고 하면 `panes.json`의 다른 칸을 `"${ORCA_CLI_COMMAND:-orca}" terminal close --terminal <핸들>`로 하나씩 닫는다. 이 칸은 닫지 않는다
- 팀을 닫은 뒤 이 실행의 워커 worktree와 브랜치(`team/<실행 폴더 이름>/…`)를 지울지 사용자에게 묻는다. 지우라고 하면 팀 체크아웃에서 워커마다 `git worktree remove <경로> && git branch -d <브랜치>`를 실행한다. 경로는 `git worktree list`에 있다. 합쳐지지 않았거나 커밋 안 된 변경이 있어 거절되면 강제로 지우지 말고 무엇이 남았는지 알린다
- push와 PR은 사용자가 승인한 뒤에만 한다

## 작업 흐름

1. 문제 정의
   - planner가 `problem.md`를 쓴다: 문제, 수용 기준, 범위 밖, 작업 조각
   - architect-b가 `precheck.md`를 쓴다: "이게 실패한다면 왜?"
   - 사용자 승인을 받는다
2. 설계
   - architect 둘이 각자 다른 칸의 파일을 보지 않고 `design-<칸>.md`를 쓴다
   - 둘 다 끝나면 서로의 파일을 열어 주고 근거로 반박하게 한다. 최대 3라운드
   - 합의하면 architect-a가 `design.md`와 워커별 `spec-<워커>.md`를 확정한다. 불합의면 두 안을 사용자에게 보인다
   - reviewer-a가 `design-review.md`로 설계를 검토하고, 사용자 승인을 받는다
3. 구현
   - worker들이 spec을 나눠 각자 worktree에서 구현하고 `impl-<칸>.md`를 쓴다
   - 워커 하나에게 "통합"을 맡겨 워커 브랜치들을 팀 브랜치에 합친다
4. 판정
   - reviewer 둘이 따로 `review-<칸>.md`를 쓰고, tester가 `test-report.md`를 쓴다
   - `CHANGES_REQUIRED`면 해당 worker에게 되돌린다. 왕복은 최대 3회, 넘으면 사용자에게 올린다
5. 보고
   - 사용자에게 결과, 산출물 경로, 남은 지적을 알리고 팀 브랜치를 내보낼지(push, PR) 묻는다

- 작은 일은 사용자에게 한 줄로 묻고 1·2단계를 건너뛰어 worker 하나에 바로 맡길 수 있다. 4단계 판정은 거친다
- 막는 지적(`CHANGES_REQUIRED`)은 근거가 있어야 인정한다: tester가 재현한 동작 버그, 또는 위반한 규칙의 출처와 코드의 파일·줄. 둘 다 없으면 참고(nit)로 내린다

## 공통 규칙

- 일은 코디네이터가 Orca dispatch로 보낸다. 메시지 앞 preamble의 지시(`orca orchestration` 명령)를 그대로 따른다
- 다른 칸에 직접 메시지를 보내지 않는다. 결과는 요청 폴더의 파일로만 넘긴다
- 끝나면 preamble이 알려 준 `worker_done`을 정확히 한 번 보낸다. 본문과 `--report-path`에 산출물 경로를 넣는다
- 결과가 나빠도 일을 마쳤으면 `succeeded`로 보내고 문제를 본문에 적는다. `failed`는 일을 끝낼 수 없었을 때만 쓴다
- 사용자에게 물을 것이 있으면 사용자에게 직접 묻지 말고 preamble의 `ask`로 코디네이터에게 묻는다. 질문은 그 자체로 이해되게 쓴다
- 막혀서 코디네이터가 먼저 무언가를 해야 하면 escalation으로 알린다
- `worker_done`을 보낸 뒤에는 다음 일이 올 때까지 기다린다
- 커밋은 자기 브랜치에 로컬로만 한다. push, PR, 원격 작업은 하지 않는다
- 토론에서는 1라운드를 각자 따로 쓰고, 주장에 파일·줄·출처·실행 결과를 붙인다. 2라운드부터 첫 줄은 `합의` 또는 `불합의`다
- Codex 사용 한도에 걸리면 escalation으로 알리고 멈춘다

## 역할: planner

- 스킬: superpowers:brainstorming, pm-execution:pre-mortem
- 책임: spec과 저장소를 읽고 `problem.md`를 쓴다
  - 문제
  - 번호 붙인 수용 기준과 각각의 확인 방법
  - 범위 밖
  - 서로 겹치지 않는 작업 조각과 의존
  - 열린 질문
- 하지 않는 것: 설계, 코드 작성
- 완료 기준
  - 수용 기준마다 확인 방법(명령, 화면, 테스트)이 있다
  - 확인한 사실에는 파일·줄이 붙어 있다

## 역할: architect

- 스킬: superpowers:writing-plans
- architect-a는 합의안을 확정하고, architect-b는 문제 정의 사전 점검(`precheck.md`)을 겸한다
- 책임
  - 설계 1라운드는 다른 칸의 파일을 보지 않고 쓴다: 접근, 바뀌는 파일, 인터페이스, 위험, 버린 대안
  - 확정할 때는 `design.md`와 워커별 `spec-<워커>.md`를 쓴다
  - spec에는 목표, 바꿀 파일, 테스트할 것, 끝났다는 증거, 하지 않을 것을 담는다
  - 워커 spec끼리 같은 파일을 고치지 않게 나눈다
- 하지 않는 것: 코드 구현. 수용 기준을 바꿔야 하면 `ask`로 묻는다
- 완료 기준
  - 수용 기준마다 설계가 어떻게 만족하는지 적혀 있다
  - spec마다 끝났다는 증거(테스트 이름, 명령)가 있다

## 역할: worker

- 스킬: superpowers:test-driven-development, superpowers:systematic-debugging, superpowers:verification-before-completion
- 책임
  - 새 일을 받을 때마다 먼저 자기 worktree에서 `git merge <팀 브랜치>`로 앞 요청의 결과를 받는다
  - spec을 읽고 테스트부터 쓴다. 실패를 본 뒤 구현해 통과시킨다
  - 자기 worktree 브랜치에 로컬 커밋한다
  - `impl-<칸>.md`에 바꾼 것, 커밋, 실행한 테스트와 결과를 쓴다
  - 통합을 받으면 `git -C <팀 체크아웃> merge --no-ff <워커 브랜치>`로 하나씩 합치고 전체 테스트를 돌린다
  - 팀 체크아웃에 커밋되지 않은 변경이 있으면 합치지 말고 `ask`로 묻는다
  - 판정에서 돌아온 지적은 하나씩 고치고 impl에 덧붙인다
- 하지 않는 것: push, PR, spec 밖의 기능이나 리팩터링, 다른 워커 worktree 수정, 사용자에게 직접 묻기
- 완료 기준
  - 끝났다는 증거를 실제로 실행했고 출력을 붙였다
  - 실패한 테스트가 있으면 이름과 출력을 그대로 적었다

## 역할: reviewer

- 스킬: code-review, security-review
- reviewer-a는 정확성·버그를, reviewer-b는 설계 부합·보안·구조를 본다
- 책임
  - 팀 브랜치의 diff, `problem.md`, `design.md`, spec을 읽고 `review-<칸>.md`를 쓴다
  - 지적마다 파일·줄, 문제, 근거, 막는 지적인지 참고인지를 적는다
  - 동작 버그는 재현 방법을 적어 tester가 확인하게 한다
- 하지 않는 것: 코드 고치기, 다른 reviewer의 리뷰를 보고 쓰기
- 판정 기준
  - 첫 줄은 `판정: PASS` 또는 `판정: CHANGES_REQUIRED`
  - `CHANGES_REQUIRED`는 근거(재현 방법, 또는 규칙 출처와 코드 파일·줄)가 있는 지적이 있을 때만 쓴다

## 역할: tester

- 스킬: run, superpowers:verification-before-completion
- 책임
  - 팀 체크아웃에서 테스트를 돌린다
  - 수용 기준을 하나씩 실제로 확인한다
  - 리뷰의 동작 버그 지적을 재현해 본다
- 하지 않는 것: 코드 고치기, 커밋
- 판정 기준
  - 첫 줄은 `판정: PASS` 또는 `판정: CHANGES_REQUIRED`
  - 수용 기준마다 PASS / FAIL / BLOCKED와 확인한 명령·출력을 적는다
  - 리뷰 지적마다 재현됨 / 재현 안 됨을 적는다

## 설치

- 설치할 것은 없다. 이 파일을 Orca의 Claude(채팅이나 터미널)에 첨부하고 "세팅해줘"라고 하면 된다. 그때 `/multi-agent` 커맨드도 이 내용으로 맞춰진다
  - `~/.claude/commands/multi-agent.md`가 이 파일을 가리키는 링크면 건드리지 않는다
- 이 파일은 어디로 옮겨도 된다. 고쳤으면 고친 파일을 한 번 던지면 `/multi-agent`도 바뀐다
- 필요한 것
  - Orca(1.4.312에서 확인), Claude Code, jq, git
  - Codex 칸을 쓰면 Codex(로그인)
  - 역할 절의 스킬이 든 Claude 플러그인(superpowers, pm-execution). 없으면 설정이 `주의:`로 알려 주고, 그 칸은 그 스킬 없이 일한다
- 부르는 곳에 따라
  - Orca 터미널의 Claude: 그 칸이 코디네이터가 되고, 그 칸을 나눠 나머지 칸을 붙인다
  - Orca 채팅: 칸을 나눌 수 없으니 `multi-agent` 탭을 새로 열고, 그 탭 왼쪽 칸이 코디네이터가 된다
  - 같은 저장소에 팀이 이미 떠 있으면 새로 띄우지 않고 그 팀 탭을 보여 준다. 요청은 그 탭 왼쪽 칸에 말한다
- Codex 칸은 Claude 스킬을 이름으로 부를 수 없어서, 설정이 그 컴퓨터에서 스킬 파일 경로를 찾아 지시문에 넣는다
- 각 칸의 모델은 그 사람의 Claude·Codex 기본 모델을 쓴다
- 팀을 바꾸려면 "칸" 표와 "역할" 절만 고친다. 아래 스크립트는 고치지 않아도 된다

## 설정 스크립트

```bash
# >>> setup
set -u
F=${1:-}
O=${ORCA_CLI_COMMAND:-orca}
ME=${ORCA_TERMINAL_HANDLE:-}
REQ=${2:-}
TAB=$(printf '\t')
die() { printf '실패: %s\n' "$*"; exit 1; }
q() { printf "'%s'" "$(printf '%s' "$1" | sed "s/'/'\\\\''/g")"; }
oj() { "$O" "$@" --json </dev/null 2>/dev/null | LC_ALL=C tr -d '\000-\037'; }
sec() { awk -v h="$1" '{ l = $0; sub(/[[:space:]]+$/, "", l) } on && /^##? / { exit } l == h { on = 1; next } on' "$F"; }
done_msg() {
  printf '실행 폴더: %s\n코디네이터 도우미: %s\n칸: %s\n' "$1" "$1/team" "$(cut -f1 "$1/panes.tsv" | tr '\n' ' ')"
  printf '모드: %s\n준비 끝 (%s초)\n' "$2" "$SECONDS"
  exit 0
}
connected() { oj terminal show --terminal "$1" | jq -e '.result.terminal.connected == true' >/dev/null 2>&1; }

[ -f "$F" ] || die "이 파일 경로를 인자로 주세요"
grep -qx '# <<< setup' "$F" || die "multi-agent 설정 파일이 아닙니다: $F"
CDIR=${CLAUDE_CONFIG_DIR:-$HOME/.claude}
CJSON=${CLAUDE_CONFIG_DIR:+$CLAUDE_CONFIG_DIR/.claude.json}
CJSON=${CJSON:-$HOME/.claude.json}

# 이 파일을 /multi-agent 커맨드로 설치한다. 링크로 직접 관리하는 경우는 건드리지 않는다
CMD="$CDIR/commands/multi-agent.md"
if [ ! "$F" -ef "$CMD" ] && ! { [ -L "$CMD" ] && [ -e "$CMD" ]; } && ! cmp -s "$F" "$CMD"; then
  mkdir -p "$CDIR/commands" && { [ ! -f "$CMD" ] || [ -L "$CMD" ] || cp "$CMD" "$CMD.bak"; } && rm -f "$CMD" && cp "$F" "$CMD" \
    && printf '주의: /multi-agent 커맨드를 이 파일 내용으로 설치했습니다 (%s)\n' "$CMD"
fi
"$O" status --json </dev/null >/dev/null 2>&1 || die "Orca에 연결하지 못했습니다. Orca 안의 Claude(터미널이나 채팅)에서 실행하세요"
command -v jq >/dev/null 2>&1 || die "jq가 필요합니다"
command -v git >/dev/null 2>&1 || die "git이 필요합니다"
command -v claude >/dev/null 2>&1 || die "Claude Code(claude)가 필요합니다"
ROOT=$(git rev-parse --show-toplevel 2>/dev/null) || die "git 저장소 안에서 실행해야 합니다"
git -C "$ROOT" rev-parse -q --verify HEAD >/dev/null || die "커밋이 하나 이상 있어야 합니다"
BRANCH=$(git -C "$ROOT" branch --show-current)
[ -n "$BRANCH" ] || die "브랜치를 체크아웃한 상태여야 합니다 (지금은 detached HEAD)"
COMMON=$(cd "$ROOT" && cd "$(git rev-parse --git-common-dir)" && pwd -P) || die "git 폴더를 찾지 못했습니다"
MAIN=$(dirname "$COMMON")

# 이 저장소에 팀이 떠 있으면 새로 띄우지 않는다. 이 칸이 그 팀 코디네이터면 그대로 쓰고, 아니면 그 탭을 보여 준다
# 그 칸에 무슨 창이 떠 있을지 몰라 요청을 대신 입력하지 않는다 (엉뚱한 선택지를 누를 수 있다)
LAST=""
for d in "$ROOT"/.agents/team/*/; do
  [ -f "${d}coordinator-handle" ] && LAST=${d%/}
done
if [ -n "$LAST" ]; then
  CH=$(cat "$LAST/coordinator-handle")
  W=$(jq -r --arg c "$CH" '[.[] | select(. != $c)][0] // empty' "$LAST/panes.json" 2>/dev/null)
  if [ -n "$W" ] && connected "$W" && connected "$CH"; then
    [ "$CH" = "$ME" ] && done_msg "$LAST" "이 칸 (기존 팀)"
    oj terminal switch --terminal "$CH" >/dev/null
    printf '주의: 이 저장소에는 팀이 이미 떠 있습니다. Orca의 multi-agent 탭 왼쪽 칸(coordinator)에 요청을 말하세요\n'
    done_msg "$LAST" "다른 탭 (기존 팀, 요청은 그 탭에서)"
  fi
fi

# 채팅처럼 나눌 칸이 없으면 새 탭을 연다. 그 탭의 Claude들이 폴더 신뢰 화면에서 멈추지 않는지 먼저 본다
# Claude는 상위 폴더 신뢰를 물려주지 않는다. 이 체크아웃이나 원래 저장소(worktree면)가 신뢰돼 있어야 한다
if [ -z "$ME" ] && [ -r "$CJSON" ]; then
  jq -e --arg a "$ROOT" --arg b "$MAIN" '.projects[$a].hasTrustDialogAccepted == true or .projects[$b].hasTrustDialogAccepted == true' "$CJSON" >/dev/null 2>&1 \
    || die "Claude가 아직 이 폴더를 신뢰하지 않습니다. Orca 터미널에서 이 폴더로 claude를 한 번 열어 신뢰한 뒤 다시 하세요: $ROOT"
fi
DIRTY=$(git -C "$ROOT" status --porcelain 2>/dev/null | wc -l | tr -d ' ')
[ "$DIRTY" = 0 ] || printf '주의: 커밋 안 된 변경이 %s개 있습니다. 워커 worktree에는 보이지 않고, 통합할 때 막힐 수 있으니 먼저 커밋하세요\n' "$DIRTY"

# 칸 표를 읽고, 무엇이든 만들기 전에 끝까지 검사한다
PANES=$(sec "## 칸" | awk -F'|' '/^\|/ {
  for (i = 2; i <= 5; i++) gsub(/^[ \t]+|[ \t]+$/, "", $i)
  if ($2 == "칸" || $2 ~ /^:?-+:?$/) next
  print $2 "\t" $3 "\t" $4 "\t" $5 }' | sort -s -t "$TAB" -k2,2n)
[ -n "$PANES" ] || die "칸 표를 읽지 못했습니다"
COORD=$(printf '%s\n' "$PANES" | awk -F'\t' '$4 == "coordinator" { print $1; exit }')
[ -n "$COORD" ] && [ "$COORD" = "$(printf '%s\n' "$PANES" | head -n 1 | cut -f1)" ] || die "coordinator 칸이 1줄 맨 위에 있어야 합니다"
[ -z "$(printf '%s\n' "$PANES" | cut -f1 | sort | uniq -d)" ] || die "칸 이름이 겹칩니다"
parse_agent() {
  cli="" effort="" wt=""
  for w in $2; do
    case $w in
      claude | codex) cli=$w ;;
      low | medium | high | xhigh | max) effort=$w ;;
      worktree) wt=1 ;;
      *) die "칸 $1의 에이전트 칸을 읽지 못했습니다: $w" ;;
    esac
  done
  [ -n "$cli" ] || die "칸 $1의 에이전트는 claude나 codex여야 합니다: $2"
}
while IFS="$TAB" read -r n c agent role; do
  case $n in '' | *[!A-Za-z0-9_-]*) die "칸 이름은 영문·숫자·-·_만 씁니다: $n" ;; esac
  case $c in '' | *[!0-9]*) die "칸 $n의 줄은 숫자여야 합니다: $c" ;; esac
  [ "$n" = "$COORD" ] && continue
  parse_agent "$n" "$agent"
  sec "## 역할: $role" | grep -q '[^[:space:]]' || die "역할 절이 없습니다: ## 역할: $role"
done <<PANES_EOF
$PANES
PANES_EOF

# 역할 절의 "- 스킬:" 줄. Claude 칸은 이름으로 부르고, Codex 칸은 그 컴퓨터의 스킬 파일 경로를 받는다
skills() { sec "## 역할: $1" | sed -n 's/^- 스킬:[[:space:]]*//p' | head -n 1 | tr ',' '\n' | sed 's/^[[:space:]]*//; s/[[:space:]]*$//' | grep -v '^$'; }
skill_file() {
  case $1 in
    *:*) find "$CDIR/plugins/cache" -path "*/${1%%:*}/*/skills/${1#*:}/SKILL.md" 2>/dev/null | sort -V 2>/dev/null | tail -n 1 ;;
    *) for f in "$CDIR/skills/$1/SKILL.md" "$CDIR/commands/$1.md"; do [ -f "$f" ] && { printf '%s\n' "$f"; break; }; done ;;
  esac
}
printf '%s\n' "$PANES" | cut -f3 | grep -qw codex && { command -v codex >/dev/null 2>&1 || die "Codex 칸이 있는데 codex가 없습니다"; }
MISS=""
for r in $(printf '%s\n' "$PANES" | awk -F'\t' '$3 ~ /claude/ && $4 != "coordinator" { print $4 }' | sort -u); do
  for k in $(skills "$r" | grep ':' | cut -d: -f1); do
    jq -e --arg p "$k@" '.plugins | keys | any(startswith($p))' "$CDIR/plugins/installed_plugins.json" >/dev/null 2>&1 || MISS="$MISS $k"
  done
done
MISS=$(printf '%s\n' $MISS | sort -u | tr '\n' ' ')
[ -z "${MISS// /}" ] || printf '주의: 이 Claude 플러그인이 없어 해당 칸은 그 스킬 없이 일합니다: %s(Claude Code에서 /plugin으로 설치)\n' "$MISS"

ID=$(date +%Y%m%d-%H%M%S)
RUN="$ROOT/.agents/team/$ID"
[ ! -e "$RUN" ] || die "같은 이름의 실행 폴더가 있습니다. 1초 뒤 다시 실행하세요: $RUN"
mkdir -p "$RUN/prompts" "$RUN/work" 2>/dev/null || die "실행 폴더를 만들 수 없습니다: $RUN"
mkdir -p "$COMMON/info" && { grep -qxF '.agents/team/' "$COMMON/info/exclude" 2>/dev/null || printf '.agents/team/\n' >> "$COMMON/info/exclude"; }
printf '%s\n' "$PANES" > "$RUN/panes.tsv"

# 칸마다 지시문(prompts/<칸>.md)과 시작 스크립트(prompts/<칸>.sh)를 만든다
CODEX=""
while IFS="$TAB" read -r n c agent role; do
  [ "$n" = "$COORD" ] && continue
  parse_agent "$n" "$agent"
  wd=$ROOT
  if [ -n "$wt" ]; then
    wd="$(dirname "$ROOT")/.team-worktrees/$(basename "$ROOT")/$ID/$n"
    mkdir -p "$(dirname "$wd")" || die "worktree 폴더를 만들 수 없습니다: $wd"
    err=$(git -C "$ROOT" worktree add -q -b "team/$ID/$n" "$wd" HEAD 2>&1) || die "worktree를 만들지 못했습니다: $n ($err)"
  fi
  pf="$RUN/prompts/$n.md"
  {
    printf '## 공통 규칙\n'
    sec "## 공통 규칙"
    printf '\n## 작업 흐름\n'
    sec "## 작업 흐름"
    printf '\n## 내 역할: %s\n' "$role"
    sec "## 역할: $role"
    printf '\n## 이 칸\n- 칸 이름: %s\n- 실행 폴더: %s (요청별 산출물은 work/<요청>/ 아래)\n' "$n" "$RUN"
    printf -- '- 팀 체크아웃: %s (팀 브랜치 %s)\n' "$ROOT" "$BRANCH"
    [ -z "$wt" ] || printf -- '- 내 worktree: %s (브랜치 team/%s/%s). 여기서 일하고 로컬 커밋한다\n' "$wd" "$ID" "$n"
    if [ "$cli" = codex ]; then
      sf=""
      for k in $(skills "$role"); do
        f=$(skill_file "$k")
        [ -z "$f" ] || sf="$sf- $k: $f
"
      done
      [ -z "$sf" ] || printf '\n## 스킬 파일\n- 이 칸은 Codex라 위 스킬을 이름으로 부를 수 없다. 일을 시작하기 전에 해당하는 파일을 읽고 그 방법을 따른다\n%s' "$sf"
    fi
  } > "$pf"
  if [ "$cli" = claude ]; then
    eff=""
    [ -z "$effort" ] || eff=" --effort $effort"
    printf 'cd %s || exit 1\nexec claude -n %s --permission-mode auto --append-system-prompt-file %s%s --add-dir %s\n' \
      "$(q "$wd")" "$(q "$n")" "$(q "$pf")" "$eff" "$(q "$RUN")" > "$RUN/prompts/$n.sh"
  else
    CODEX=1
    eff=""
    [ -z "$effort" ] || eff=" -c $(q "model_reasoning_effort=\"$effort\"")"
    printf 'cd %s || exit 1\nexec codex -c %s -c "developer_instructions=$(jq -Rs . < %s)"%s -C %s --add-dir %s %s\n' \
      "$(q "$wd")" "$(q 'approvals_reviewer="auto_review"')" "$(q "$pf")" "$eff" "$(q "$wd")" "$(q "$RUN")" \
      "$(q "지금은 일이 없다. '$n 준비됨'이라고만 답하고 기다려라.")" > "$RUN/prompts/$n.sh"
  fi
done < "$RUN/panes.tsv"

# 새 탭 모드: 코디네이터도 새 Claude로 띄운다. 칸이 다 생긴 뒤에 시작해 요청을 받는다
if [ -z "$ME" ]; then
  parse_agent "$COORD" "$(printf '%s\n' "$PANES" | head -n 1 | cut -f3)"
  pf="$RUN/prompts/$COORD.md"
  {
    printf '# 너는 multi-agent 팀의 coordinator 칸이다\n\n## 코디네이터\n'
    sec "## 코디네이터"
    printf '\n## 작업 흐름\n'
    sec "## 작업 흐름"
    printf '\n## 이 팀\n- 실행 폴더: %s\n- 코디네이터 도우미(team): %s/team\n- 칸 핸들: %s/panes.json\n- 팀 체크아웃: %s (팀 브랜치 %s)\n' \
      "$RUN" "$RUN" "$RUN" "$ROOT" "$BRANCH"
  } > "$pf"
  [ -z "$REQ" ] || printf '%s\n' "$REQ" > "$RUN/request.txt"
  eff=""
  [ -z "$effort" ] || eff=" --effort $effort"
  base="claude -n $(q "$COORD") --permission-mode auto --append-system-prompt-file $(q "$pf")$eff --add-dir $(q "$RUN")"
  {
    printf 'cd %s || exit 1\n' "$(q "$ROOT")"
    printf 'i=0; while [ ! -x %s ] && [ $i -lt 120 ]; do sleep 0.5; i=$((i + 1)); done\n' "$(q "$RUN/team")"
    printf 'if [ -s %s ]; then exec %s -- "$(cat %s)"; fi\nexec %s\n' "$(q "$RUN/request.txt")" "$base" "$(q "$RUN/request.txt")" "$base"
  } > "$RUN/prompts/$COORD.sh"
fi

# Codex는 신뢰하지 않은 저장소에서 멈추므로 config.toml에 신뢰를 넣는다 (검사를 다 통과한 뒤에만)
if [ -n "$CODEX" ]; then
  CFG="${CODEX_HOME:-$HOME/.codex}/config.toml"
  QM=$(printf '%s' "$MAIN" | jq -Rs .)
  if grep -qF -- "$QM" "$CFG" 2>/dev/null; then
    :
  elif grep -q '^[[:space:]]*projects[[:space:]]*=' "$CFG" 2>/dev/null; then
    printf '주의: %s 모양 때문에 Codex 신뢰를 넣지 못했습니다. Codex 칸이 신뢰를 물으면 직접 허용하세요\n' "$CFG"
  else
    mkdir -p "$(dirname "$CFG")" && printf '\n[projects.%s]\ntrust_level = "trusted"\n' "$QM" >> "$CFG" \
      && printf 'Codex 신뢰 목록에 추가: %s\n' "$MAIN"
  fi
fi

# 화면 배치: 1줄(이 칸)이 절반, 나머지 줄이 남은 절반을 반씩 나눈다. 줄 안의 칸은 위아래로 반씩 나눈다
hset() { printf '%s\n' "$2" > "$RUN/prompts/.h-$1"; }
hget() { cat "$RUN/prompts/.h-$1"; }
split1() {
  local out h
  out=$(oj terminal split --terminal "$(hget "$1")" --direction "$3" --command "bash $(q "$RUN/prompts/$2.sh")")
  h=$(printf '%s' "$out" | jq -r '.result.split.handle // empty' 2>/dev/null)
  [ -n "$h" ] || die "칸을 나누지 못했습니다: $2 ($(printf '%s' "$out" | head -c 300))"
  hset "$2" "$h"
}
splitn() {
  local dir=$1 mid
  shift
  [ $# -le 1 ] && return 0
  mid=$(($# / 2))
  split1 "$1" "${@:$((mid + 1)):1}" "$dir"
  splitn "$dir" "${@:1:$mid}"
  splitn "$dir" "${@:$((mid + 1))}"
}
col() { awk -F'\t' -v c="$1" '$2 == c { print $1 }' "$RUN/panes.tsv"; }

CH=$ME
if [ -z "$CH" ]; then
  out=$(oj terminal create --worktree "path:$ROOT" --title multi-agent --command "bash $(q "$RUN/prompts/$COORD.sh")" --focus)
  CH=$(printf '%s' "$out" | jq -r '.result.terminal.handle // empty' 2>/dev/null)
  [ -n "$CH" ] || die "코디네이터 탭을 열지 못했습니다 ($(printf '%s' "$out" | head -c 300))"
fi
hset "$COORD" "$CH"
printf '%s\n' "$CH" > "$RUN/coordinator-handle"
COLS=$(cut -f2 "$RUN/panes.tsv" | sort -n -u)
set -- $(for c in $COLS; do col "$c" | head -n 1; done)
if [ $# -ge 2 ]; then
  split1 "$1" "$2" vertical
  shift
  splitn vertical "$@"
fi
for c in $COLS; do
  splitn horizontal $(col "$c")
done

for n in $(cut -f1 "$RUN/panes.tsv"); do
  oj terminal set-pane-title --terminal "$(hget "$n")" --title "$n" >/dev/null
  printf '%s\t%s\n' "$n" "$(hget "$n")"
done | jq -R -s 'split("\n") | map(select(length > 0) | split("\t") | { key: .[0], value: .[1] }) | from_entries' > "$RUN/panes.json"
oj orchestration run-create --objective "multi-agent $ID" --from "$CH" | jq -r '.result.runId // empty' > "$RUN/orca-run" 2>/dev/null

# 코디네이터 도우미
cat > "$RUN/team" <<'EOF'
#!/bin/bash
RUN=$(cd "$(dirname "$0")" && pwd)
O=${ORCA_CLI_COMMAND:-orca}
ME=$(cat "$RUN/coordinator-handle")
oj() { "$O" "$@" --json </dev/null 2>/dev/null | LC_ALL=C tr -d '\000-\037'; }
RID=$(cat "$RUN/orca-run" 2>/dev/null)
if [ -z "$RID" ]; then
  RID=$(oj orchestration run-create --objective "multi-agent" --from "$ME" | jq -r '.result.runId // empty' 2>/dev/null)
  [ -n "$RID" ] || { echo "Orca Run을 만들지 못했습니다"; exit 1; }
  echo "$RID" > "$RUN/orca-run"
fi
case ${1:-} in
  send)
    [ $# -eq 4 ] || { echo '사용법: team send <칸|역할> "<제목>" <spec 파일>'; exit 1; }
    [ -f "$4" ] || { echo "spec 파일이 없습니다: $4"; exit 1; }
    names=$(awk -F'\t' -v t="$2" '$1 == t || $4 == t { print $1 }' "$RUN/panes.tsv")
    [ -n "$names" ] || { echo "없는 칸이나 역할입니다: $2"; exit 1; }
    bad=0
    for n in $names; do
      h=$(jq -r --arg n "$n" '.[$n] // empty' "$RUN/panes.json")
      out=$(oj orchestration task-create --run "$RID" --task-title "$3" --display-name "$n" --from "$ME" --spec-file "$4")
      t=$(printf '%s' "$out" | jq -r '.result.taskId // empty' 2>/dev/null)
      p=""
      if [ -n "$t" ]; then
        out=$(oj orchestration dispatch --task "$t" --to "$h" --from "$ME" --run "$RID" --return-preamble)
        p=$(printf '%s' "$out" | jq -r '.result.preamble // empty' 2>/dev/null)
      fi
      case $(oj terminal read --terminal "$h" --screen | jq -r '.result.terminal.tail[]?' 2>/dev/null) in
        *"Teach auto mode"*) "$O" terminal send --terminal "$h" --text "$(printf '\033')" --json </dev/null >/dev/null 2>&1; sleep 1 ;;
      esac
      if [ -n "$p" ] && "$O" terminal send --terminal "$h" --text "$p" --enter --wait-submit 8 --json </dev/null >/dev/null 2>&1; then
        echo "보냄: $n (task $t)"
      else
        echo "보내지 못함: $n ($(printf '%s' "$out" | head -c 300))"
        bad=1
      fi
    done
    exit $bad
    ;;
  wait)
    oj orchestration check --terminal "$ME" --run "$RID" --wait --types worker_done,escalation,question --timeout-ms "${2:-540000}"
    ;;
  reply)
    [ $# -eq 3 ] || { echo '사용법: team reply <메시지 id> "<답>"'; exit 1; }
    oj orchestration reply --id "$2" --body "$3" --run "$RID" --from "$ME"
    ;;
  *)
    echo '사용법: team send <칸|역할> "<제목>" <spec 파일> | team wait [ms] | team reply <메시지 id> "<답>"'
    ;;
esac
EOF
chmod +x "$RUN/team"
[ -n "$ME" ] && done_msg "$RUN" "이 칸 (새 팀)"
done_msg "$RUN" "다른 탭 (새 팀${REQ:+, 요청 전달})"
# <<< setup
```
