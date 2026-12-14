# dotfiles

Claude Code 보조 파일과 zsh 설정을 한곳에 모은 저장소. 파일은 여기 살고, `install.sh` 가
홈의 원래 자리로 심링크를 건다. 모델·플러그인·MCP·화면 설정처럼 기기마다 달라지는 개인
설정은 저장소에 넣지 않는다.

스킬과 에이전트 지침 문서는 여기 없다. [skills](https://github.com/ChaeHyunIM/skills) 저장소로
떨어져 나갔다. 「스킬·지침」 절을 볼 것.

- 에이전트 도구 — Claude Code 명령·hook
- 셸 — zsh(zinit · p10k · mise · fzf · zoxide), git, ghostty
- 에디터 — Neovim 단일파일 설정(init.lua) + mac_classic 테마

## 빠른 시작

```bash
git clone https://github.com/ChaeHyunIM/dotfiles.git ~/dotfiles
~/dotfiles/install.sh
```

## 구조

```
claude/
  commands/           /commit
  hooks/              EnterWorktree 후 .env 링크
shell/                zshrc, zprofile, gitconfig
config/
  ghostty/config      터미널 설정 — macOS 는 ~/Library/Application Support/ 아래를 읽는다
  nvim/               init.lua, colors/mac_classic.lua
```

## install.sh

심링크를 거는 게 전부다. 의존성이 없어서 새 맥에서 바로 돈다.

몇 번을 돌려도 결과가 같다. 목적지에 심링크가 아닌 실파일이 있으면 지우지 않고
`~/.dotfiles-backup/<타임스탬프>/` 로 옮긴 뒤 링크한다.

스킬과 지침 문서는 대상이 아니다. 그쪽은 저장소가 따로 있고 설치 스크립트를 두지 않는다.

`~/.gitconfig.local` 이 없으면 자리만 만들어 둔다. 값은 직접 채운다.

`~/.claude/settings.json` 과 `~/.codex/config.toml` 은 건드리지 않는다. 두 파일은 각 기기에서
직접 관리한다.

## 스킬·지침

**이 저장소에 없다.** [ChaeHyunIM/skills](https://github.com/ChaeHyunIM/skills) 로 떼어냈다.
스킬뿐 아니라 `CLAUDE.md` · `AGENTS.md` · `korean-output` output-style 도 그쪽이다.

가르는 기준은 **읽는 주체**다. 에이전트가 읽고 그대로 행동하는 글은 skills 로 간다.
런타임이 파싱해 기능을 켜고 끄는 값은 각 기기에서 직접 관리한다.

```bash
git clone https://github.com/ChaeHyunIM/skills.git ~/skills
```

링크는 그쪽 README 「설치」 절에 명령으로 적혀 있다. 두 저장소는 서브모듈로 묶지 않는다.

## 아키텍처

**`~/.claude` 는 통째로 링크하지 않는다.** 세션 기록·로그·크리덴셜이 같은 디렉터리에
산다. 명령·hook 같은 관리 대상만 파일 단위로 건다.

**런타임 개인 설정은 저장소 밖에 둔다.** `~/.claude/settings.json` 과
`~/.codex/config.toml` 에는 모델·플러그인·MCP·화면 설정과 앱이 쓰는 머신 상태가 함께
들어간다. 두 파일은 기기마다 직접 설정한다.

**git 신원은 저장소 밖에 둔다.** `shell/gitconfig` 가 `[include]` 로 `~/.gitconfig.local` 을
부른다. 기본값은 개인 계정, 회사 저장소는 저장소별로 덮어쓴다.

**안 넣는 것** — `history.jsonl` · `sessions/` · `projects/` · `daemon.log`(런타임 기록),
`.credentials.json` · `auth.json`(인증), `settings.local.json` · Claude `settings.json` ·
Codex `config.toml`(머신별), `keybindings.json`(기본값 덤프 — 두면 이후 기본값 변경이
안 따라온다).

## 환경 설정

`install.sh` 가 못 하는 것들.

| 항목 | 명령 |
|---|---|
| mise | `brew install mise` |
| Node | `mise use -g node@24` 후 `mise settings add idiomatic_version_file_enable_tools node`(`.nvmrc` 읽기) |
| pnpm | `curl -fsSL https://get.pnpm.io/install.sh \| sh -` |
| 로그인 | `claude`, `codex` 각각 실행 후 인증 |
| 개인 설정 | 각 기기에서 Claude · Codex 모델, 플러그인, MCP 설정 |
| git 신원 | `~/.gitconfig.local` 의 `name` · `email` |
| 스킬·지침 | `git clone .../skills.git ~/skills` 후 그쪽 README 「설치」 절 |

Homebrew 패키지는 관리하지 않는다. 필요한 걸 그때그때 깐다.
