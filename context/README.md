# context

파일마다 맥락을 남기는 곳입니다. 나중에 고치거나 지울 때, 그 파일을 왜 올렸고 어떤 문제를 풀려던 것인지 여기서 확인합니다.

- 맥락 파일은 대상 파일과 같은 경로에 둡니다. 예: `commands/ko-edit.md`의 맥락은 `context/commands/ko-edit.md`
- 새 맥락 파일은 [`templates/context.md`](../templates/context.md)를 틀로 씁니다.
- 맥락 파일 맨 위에 올린 날과 마지막 수정 날짜를 적습니다. 대상 파일이나 맥락 파일을 고치면 마지막 수정 날짜를 바꿉니다.
- 대상 파일을 고치면 맥락 파일의 "변경 기록"에 한 줄을 더합니다.
- 대상 파일을 지우면 맥락 파일은 지우지 않고, "변경 기록"에 지운 날과 이유를 적습니다.
- 이유를 모르면 지어내지 않고 "아직 적지 않음"으로 둡니다.

## 목록

- [`commands/ko-edit.md`](commands/ko-edit.md)
- [`commands/multi-agent.md`](commands/multi-agent.md)
- [`commands/multi-agent-setup-prompt.md`](commands/multi-agent-setup-prompt.md)
- [`skills/write-pr/SKILL.md`](skills/write-pr/SKILL.md)
- [`agent-workflow/`](agent-workflow/README.md)
