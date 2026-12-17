# code-check

OWASP, Ruff, Semgrep, SonarQube, Vulture 점검을 명령 하나로 쓰는 Claude Code 스킬입니다. 점검 스킬은 직접 작성하지 않고, 처음 쓸 때 원본 저장소에서 내려받습니다. 동작 규칙은 [SKILL.md](skills/code-check/SKILL.md)에 있습니다.

## 설치

아래 명령 중 하나를 실행합니다. 같은 이름의 스킬이 이미 있으면 `SKILL.md`를 덮어씁니다.

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills\code-check" | Out-Null
irm https://raw.githubusercontent.com/Oztalun/code-check-skill/HEAD/skills/code-check/SKILL.md -OutFile "$HOME\.claude\skills\code-check\SKILL.md"
```

macOS / Linux:

```bash
curl -fsSL --create-dirs -o ~/.claude/skills/code-check/SKILL.md https://raw.githubusercontent.com/Oztalun/code-check-skill/HEAD/skills/code-check/SKILL.md
```

내려받기에는 `git`이 필요합니다.

## 사용법

```text
/code-check [owasp|ruff|semgrep|sonar|vulture|all|update] [경로]
```

| 명령어 | 동작 |
| --- | --- |
| `/code-check ruff` | 현재 폴더를 Ruff로 린트 |
| `/code-check owasp ./src` | `src` 폴더 보안 리뷰 |
| `/code-check all` | Ruff, Vulture, Semgrep, OWASP 순으로 점검 (SonarQube는 연결돼 있을 때만) |
| `/code-check update` | 원본 스킬의 새 버전 확인 |

## 필요한 도구

| 대상 | 도구 |
| --- | --- |
| `owasp` | 없음 |
| `ruff` | `pip install ruff` |
| `vulture` | `pip install vulture` |
| `semgrep` | 전용 가상환경 권장: `python -m venv ~/.venvs/semgrep` 후 그 안에서 `pip install semgrep` |
| `sonar` | SonarQube 계정 또는 서버, `sonar` CLI. MCP 방식은 Docker 등 컨테이너도 필요 |

도구가 없으면 스킬이 설치 여부를 먼저 묻습니다.

## 원본 스킬

내려받는 파일은 `~/.claude/skills/code-check/vendor/`에 저장되며, 각 저장소의 라이선스를 따릅니다. 이 저장소에는 포함하지 않습니다. 버전은 커밋 SHA로 고정합니다.

| 대상 | 저장소 | 라이선스 |
| --- | --- | --- |
| `owasp` | [agamm/claude-code-owasp](https://github.com/agamm/claude-code-owasp) | MIT |
| `ruff`, `vulture` | [laurigates/claude-plugins](https://github.com/laurigates/claude-plugins) | MIT |
| `semgrep` | [semgrep/skills](https://github.com/semgrep/skills) | 저장소의 LICENSE 참고 |
| `sonar` | [SonarSource/sonarqube-agent-plugins](https://github.com/SonarSource/sonarqube-agent-plugins) | Sonar Source-Available License |
