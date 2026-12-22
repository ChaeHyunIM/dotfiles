# dotfiles

zsh, git, Neovim, Ghostty와 코딩 에이전트 설정입니다. 필요한 것만 골라 설치할 수 있습니다.

## 에이전트로 설치

사용하는 코딩 에이전트에 붙여넣습니다.

```text
https://raw.githubusercontent.com/ChaeHyunIM/dotfiles/main/SETUP.md 를 읽고 이 컴퓨터에 맞게 설치해줘.
```

`git`만 있으면 됩니다. 다른 도구는 고른 항목에 필요할 때 그 컴퓨터의 패키지 매니저로 설치합니다.
에이전트가 현재 설정을 확인하고, 설치할 항목을 질문한 뒤, 승인받은 계획대로 설치합니다.
기존 파일은 `~/.dotfiles-backup/<시각>/`에 백업합니다.

| 묶음 | 내용 | 기본 설치 |
|---|---|---|
| `shell` | zsh(zinit · p10k · mise · fzf · zoxide) | 예 |
| `git` | git 공통 설정 | 예 |
| `nvim` | Neovim 단일 파일 설정과 mac_classic 테마 | 예 |
| `ghostty` | 터미널 설정 | 예 |
| `hooks` | Claude Code가 worktree를 만들면 `.env` 파일을 링크하는 hook | 아니요 |
| `agents` | 저장소 주인의 전역 지침과 말투 문서 | 아니요 |
| 외부 스킬 | [agents/external-skills.md](agents/external-skills.md)의 목록 | 아니요 |

절차는 [SETUP.md](SETUP.md)에 있습니다. 에이전트 없이 설치할 때도 같은 문서를 따릅니다.
직접 만든 스킬은 [ChaeHyunIM/skills](https://github.com/ChaeHyunIM/skills)에서 따로 설치합니다.

## 구조

```
SETUP.md              에이전트가 따르는 설치 절차
shell/                zshrc, zprofile, brew.zsh, gitconfig
config/
  ghostty/config      터미널 설정
  nvim/               init.lua, colors/mac_classic.lua
claude/
  CLAUDE.md           AGENTS.md를 불러오는 Claude Code 전역 지침
  hooks/              worktree에 .env 파일을 링크하는 hook
agents/
  AGENTS.md           Codex·Claude Code 공통 전역 지침
  SOUL.md             말투·소통 방식. AGENTS.md가 연결합니다
  external-skills.md  외부 스킬의 출처·고른 스킬·설치 명령
```

## 설계

**셸과 git의 홈 파일은 심링크하지 않습니다.** `~/.zshrc`, `~/.zprofile`, `~/.gitconfig`는 그 컴퓨터의 실제 파일이고, 저장소의 공통 설정을 불러옵니다.
설치 프로그램이 홈 파일에 경로를 추가해도 저장소는 바뀌지 않습니다.

```zsh
# >>> dotfiles >>>
source "<clone 위치>/shell/zshrc"
# <<< dotfiles <<<
```

**공통 설정에는 컴퓨터마다 다른 경로를 기록하지 않습니다.** 패키지 매니저는 운영체제에 맞는 것을 사용하고, 없는 도구의 설정은 건너뜁니다.

**`~/.claude`는 통째로 링크하지 않습니다.** 세션 기록·로그·인증 정보가 같은 디렉터리에 있으므로 필요한 파일만 링크합니다.

**다음은 저장소에 포함하지 않습니다.**

- 런타임 기록: `history.jsonl`, `sessions/`, `projects/`, `daemon.log`
- 인증 정보: `.credentials.json`, `auth.json`
- 컴퓨터별 설정: Claude `settings.json`·`settings.local.json`, Codex `config.toml`, git 이름과 이메일
- 기본값을 옮긴 파일: `keybindings.json`. 두면 이후 기본값 변경이 반영되지 않습니다.
