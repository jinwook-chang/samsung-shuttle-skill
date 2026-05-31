# samsung-shuttle

[한국어](README.md)

Codex skill for checking Samsung commuter shuttle schedules from ShuttleGo.

The skill prefers ShuttleGo's public API at `https://cloud-api.shuttle-go.com` and falls back to the interactive site when needed.

## Install

Copy the skill folder into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
cp -R samsung-shuttle ~/.codex/skills/
```

Then invoke it with:

```text
$samsung-shuttle
```

Example request:

```text
타워팰리스에서 수원 디지털시티 제일 빠른차 늦은차
```

## Contents

- `samsung-shuttle/SKILL.md`: skill instructions and API workflow
- `samsung-shuttle/agents/openai.yaml`: UI metadata

## Source

Schedules and route data are checked live from `shuttle-go.com` / `cloud-api.shuttle-go.com`.
