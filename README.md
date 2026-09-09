# dotfiles

Claude Code · Codex · zsh 설정을 한곳에 모은 저장소. 파일은 여기 살고, `install.sh` 가 홈의
원래 자리로 심링크를 건다. 설정을 고치면 `git status` 에 잡히고, `git pull` 로 다른 머신에
간다.

스킬은 여기 없다. [skills](https://github.com/ChaeHyunIM/skills) 저장소로 떨어져 나갔다.
「스킬」 절을 볼 것.

- 에이전트 설정 — Claude Code(지침·모델·플러그인·hook), Codex(모델·MCP·플러그인)
- 셸 — zsh(zinit · p10k · nvm · fzf · zoxide), git, ghostty
- 에디터 — Neovim 단일파일 설정(init.lua) + mac_classic 테마

## 빠른 시작

```bash
git clone https://github.com/ChaeHyunIM/dotfiles.git ~/dotfiles
~/dotfiles/install.sh
```

## 구조

```
claude/
  CLAUDE.md           전역 지침
  settings.json       모델 · 플러그인 · hook · 언어
  commands/           /commit
  hooks/              EnterWorktree 후 .env 링크
  output-styles/      korean-output
codex/                config.toml, AGENTS.md
shell/                zshrc, zprofile, gitconfig
config/
  ghostty/config      터미널 설정 — macOS 는 ~/Library/Application Support/ 아래를 읽는다
  nvim/               init.lua, colors/mac_classic.lua
```

## install.sh

심링크를 거는 게 전부다. 의존성이 없어서 새 맥에서 바로 돈다.

몇 번을 돌려도 결과가 같다. 목적지에 심링크가 아닌 실파일이 있으면 지우지 않고
`~/.dotfiles-backup/<타임스탬프>/` 로 옮긴 뒤 링크한다.

스킬은 대상이 아니다. 그쪽은 skills 저장소의 `install.sh` 가 건다.

`~/.gitconfig.local` 이 없으면 자리만 만들어 둔다. 값은 직접 채운다.

## 스킬

**이 저장소에 없다.** 스킬은 [ChaeHyunIM/skills](https://github.com/ChaeHyunIM/skills) 로
떼어냈다. 설정과 스킬은 고치는 주기가 다르고, 읽는 주체도 다르다 — 설정은 머신이,
스킬은 에이전트가 읽는다.

```bash
git clone https://github.com/ChaeHyunIM/skills.git ~/skills
~/skills/install.sh
```

두 저장소는 서브모듈로 묶지 않는다. 새 머신에서는 둘 다 클론하고 각자의 `install.sh` 를
돌린다. 나머지 설치 규칙은 그쪽 README 를 볼 것.

## 아키텍처

**`~/.claude` 는 통째로 링크하지 않는다.** 세션 기록·로그·크리덴셜이 설정과 같은 디렉터리에
산다. 관리 대상만 파일 단위로 건다.

**git 신원은 저장소 밖에 둔다.** `shell/gitconfig` 가 `[include]` 로 `~/.gitconfig.local` 을
부른다. 기본값은 개인 계정, 회사 저장소는 저장소별로 덮어쓴다.

**안 넣는 것** — `history.jsonl` · `sessions/` · `projects/` · `daemon.log`(런타임 기록),
`.credentials.json` · `auth.json`(인증), `settings.local.json`(머신별),
`keybindings.json`(기본값 덤프 — 두면 이후 기본값 변경이 안 따라온다),
Codex `[projects.*]` 와 앱이 심는 마켓플레이스 `openai-bundled`·`openai-primary-runtime`
(후자는 머신별 캐시 절대경로다).

## 환경 설정

`install.sh` 가 못 하는 것들.

| 항목 | 명령 |
|---|---|
| nvm | `curl -o- https://raw.githubusercontent.com/nvm-sh/nvm/v0.40.1/install.sh \| bash` |
| Node | `nvm install 26` |
| pnpm | `curl -fsSL https://get.pnpm.io/install.sh \| sh -` |
| 로그인 | `claude`, `codex` 각각 실행 후 인증 |
| git 신원 | `~/.gitconfig.local` 의 `name` · `email` |
| 스킬 | `git clone .../skills.git ~/skills && ~/skills/install.sh` |

Homebrew 패키지는 관리하지 않는다. 필요한 걸 그때그때 깐다.
