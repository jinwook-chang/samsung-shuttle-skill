# samsung-shuttle

[English](README.en.md)

ShuttleGo에서 삼성 통근 셔틀 시간표를 확인하는 Codex 스킬입니다.

이 스킬은 기본적으로 ShuttleGo 공개 API `https://cloud-api.shuttle-go.com`를 직접 호출하고, API 구조가 바뀌거나 확인이 필요할 때만 웹 UI를 fallback으로 사용합니다.

## 설치

스킬 폴더를 Codex 스킬 디렉터리로 복사하세요.

```bash
mkdir -p ~/.codex/skills
cp -R samsung-shuttle ~/.codex/skills/
```

이후 Codex에서 다음처럼 호출합니다.

```text
$samsung-shuttle
```

예시 요청:

```text
타워팰리스에서 수원 디지털시티 제일 빠른차 늦은차
```

## 구성

- `samsung-shuttle/SKILL.md`: 스킬 지침과 API 조회 workflow
- `samsung-shuttle/agents/openai.yaml`: UI 메타데이터

## 데이터 출처

시간표와 노선 데이터는 `shuttle-go.com` / `cloud-api.shuttle-go.com`에서 실시간으로 확인합니다.
