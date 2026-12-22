# dotfiles 설치 지침

이 문서는 코딩 에이전트가 사용자의 컴퓨터에 dotfiles를 설치할 때 따르는 절차입니다.
사용자가 고른 묶음만, 계획을 승인받은 뒤에 설치합니다.

## 완료 조건

- 고른 묶음이 모두 설치되었거나, 설치하지 못한 이유가 보고되었습니다.
- 사용자의 기존 설정이 새 파일이나 백업에 남아 있습니다.
- 「5. 검증」의 확인 명령이 통과했습니다.

## 지킬 것

- 3단계에서 승인받기 전에는 아무것도 설치하거나 변경하지 않습니다. 저장소 clone만 예외입니다.
- 토큰이나 비밀번호로 보이는 값은 출력하지 않습니다.
- 사용자의 설정을 이 저장소의 파일에 기록하지 않습니다. 「개인 설정의 위치」에 기록합니다.
- 로그인과 `sudo` 입력은 사용자에게 맡깁니다.
- 막힌 단계는 이유를 기록하고 나머지를 계속합니다.

## 1. 확인

다음을 조사합니다.

- 운영체제, 기본 셸, 사용 중인 패키지 매니저(Homebrew, apt, dnf, pacman 등)
- 이미 clone한 dotfiles가 있는지. 있으면 그 위치를 그대로 사용합니다.
- 아래 표의 대상 파일과 `~/.gitconfig.local`이 있는지, 심링크이면 어디를 가리키는지
- 아래 표의 도구가 설치되어 있는지

반드시 있어야 하는 도구는 `git`뿐입니다. 나머지는 고른 묶음에 필요할 때만 확인합니다.
설정은 macOS에서 사용하던 것이며 다른 운영체제에서는 시험하지 않았습니다. 운영체제에 맞지 않는 설정을 발견하면 3단계의 계획에 처리 방법을 포함합니다.

| 묶음 | 대상 | 방식 | 필요한 도구 |
|---|---|---|---|
| `shell` | `~/.zshrc`, `~/.zprofile` | 불러오기 | zsh. `mise`, `fzf`, `zoxide`는 있을 때만 사용 |
| `git` | `~/.gitconfig` | 불러오기 | 없음 |
| `nvim` | `~/.config/nvim` | 심링크 | `nvim`, `tree-sitter-cli` |
| `ghostty` | Ghostty 설정 파일 | 심링크 | Ghostty, Lilex·Monoplex KR 글꼴 |
| `hooks` | `~/.claude/hooks/`의 파일 두 개 | 심링크 | Claude Code, `jq` |
| `agents` | `~/.claude/CLAUDE.md`, `~/.codex/AGENTS.md` | 심링크 | Claude Code 또는 Codex |
| 외부 스킬 | `~/.agents/skills/` | `npx skills` | Node |

- **불러오기**: 홈의 파일은 그 컴퓨터의 실제 파일로 두고, 맨 위에 공통 설정을 불러오는 블록을 추가합니다. 기존 내용은 블록 아래에 남깁니다.
- **심링크**: 저장소의 파일을 대상 위치에 연결합니다.

## 2. 질문

조사 결과를 짧게 알리고 다음을 한 번에 질문합니다. 이미 답을 아는 항목은 질문하지 않습니다.

1. 설치할 묶음. 기본값은 `shell`, `git`, `nvim`, `ghostty`입니다.
2. 저장소를 clone할 위치. 기본값은 `~/dotfiles`입니다.
3. 없는 도구를 설치할지. 패키지 매니저가 여러 개이거나 없으면 무엇을 사용할지도 질문합니다.
4. git 이름과 이메일이 없으면 사용할 값

`agents`에는 저장소 주인의 말투와 작업 규칙이 들어 있습니다. 주인이 아닌 사용자에게는 이 점을 알리고, 원할 때만 설치합니다.

## 3. 계획과 승인

저장소가 아직 없으면 clone합니다.

```bash
git clone https://github.com/ChaeHyunIM/dotfiles.git <clone 위치>
```

다음을 보여주고 승인을 받습니다.

- 만들거나 변경할 파일과 백업 위치
- 새로 설치할 도구와 명령
- 처음 실행할 때 내려받는 것. zsh는 zinit과 플러그인을, Neovim은 플러그인을 GitHub에서 받습니다.
- 기존 설정과 공통 설정이 겹치거나 충돌하는 부분과 처리 방법

`~/.zshrc`가 이미 zinit이나 oh-my-zsh 같은 플러그인 관리자를 불러오면, 둘 다 실행되지 않도록 무엇을 남길지 질문합니다.

## 4. 적용

1. 승인받은 도구를 그 컴퓨터의 패키지 매니저로 설치합니다. 패키지 이름은 매니저마다 다르므로 설치하기 전에 확인합니다. 패키지가 없거나 너무 오래되었으면 도구의 공식 설치 방법을 따릅니다.
2. 고른 묶음을 아래 「연결 방법」대로 연결합니다.
3. 승인받은 대로 `~/.zshrc`, `~/.zprofile`, `~/.gitconfig`에서 공통 설정과 겹치는 줄을 정리합니다.
4. git 이름과 이메일이 없으면 `git config --global user.name`과 `user.email`로 기록합니다.
5. git 자격 증명 helper가 없으면 사용자가 쓰는 방식으로 `~/.gitconfig`에 설정합니다. `gh`를 쓰면 `gh auth status`로 로그인을 확인하고 `gh auth setup-git`을 실행합니다. 그 밖에는 운영체제의 helper(macOS는 `osxkeychain`)를 제안합니다.
6. `hooks`를 골랐으면 아래 항목을 `~/.claude/settings.json`에 병합합니다. 다른 설정은 유지하고, 이미 있으면 추가하지 않습니다.
7. 외부 스킬을 골랐으면 [agents/external-skills.md](agents/external-skills.md)를 따릅니다.

```json
{
  "hooks": {
    "PostToolUse": [
      {
        "matcher": "EnterWorktree",
        "hooks": [
          { "type": "command", "command": "$HOME/.claude/hooks/link-env-after-worktree.sh" }
        ]
      }
    ]
  }
}
```

### 연결 방법

변경하기 전에 기존 파일을 `~/.dotfiles-backup/<YYYYMMDD-HHMMSS>/`에 홈과 같은 경로로 백업합니다. `~/.claude/settings.json`도 포함합니다. 심링크는 심링크 그대로 백업합니다.

이미 올바르게 연결된 파일은 변경하지 않습니다. 다시 설치해도 블록이나 백업이 늘어나지 않아야 합니다.

**불러오기** 대상에는 다음 블록을 추가합니다. `<clone 위치>`는 절대 경로로 기재합니다. 블록이 이미 있으면 경로만 맞춥니다.

`~/.zshrc`:

```zsh
# >>> dotfiles >>>
source "<clone 위치>/shell/zshrc"
# <<< dotfiles <<<
```

`~/.zprofile`에는 같은 블록을 추가하고 경로만 `shell/zprofile`로 기재합니다.

`~/.gitconfig`:

```gitconfig
# >>> dotfiles >>>
[include]
	path = "<clone 위치>/shell/gitconfig"
# <<< dotfiles <<<
```

대상이 심링크이면 심링크를 실제 파일로 교체한 뒤 블록을 추가합니다. 심링크를 통해 쓰면 가리키는 원본이 바뀌기 때문입니다. 다른 파일을 가리켰으면 그 내용도 블록 아래로 옮깁니다. 이 저장소의 파일을 가리켰으면 블록만 남깁니다.

**심링크** 대상은 다음과 같습니다. 그 자리에 다른 파일이나 디렉터리가 있으면 백업으로 옮긴 뒤 연결합니다.

| 저장소 | 대상 |
|---|---|
| `config/nvim` | `~/.config/nvim` |
| `config/ghostty/config` | macOS는 `~/Library/Application Support/com.mitchellh.ghostty/config`, Linux는 `~/.config/ghostty/config` |
| `claude/hooks/link-env-after-worktree.sh` | `~/.claude/hooks/link-env-after-worktree.sh` |
| `claude/hooks/link-worktree-env` | `~/.claude/hooks/link-worktree-env` |
| `claude/CLAUDE.md` | `~/.claude/CLAUDE.md` |
| `agents/AGENTS.md` | `~/.codex/AGENTS.md` |

`~/.claude/hooks`에는 사용자의 다른 hook이 있을 수 있으므로 디렉터리가 아니라 파일을 연결합니다. `~/.claude/hooks` 자체가 심링크이면 실제 디렉터리로 교체한 뒤 연결합니다.

### 개인 설정의 위치

| 설정 | 기록할 곳 |
|---|---|
| PATH, 환경변수, alias | `~/.zshrc` 또는 `~/.zprofile`의 dotfiles 블록 아래 |
| git 이름, 이메일, 자격 증명 | `~/.gitconfig`의 dotfiles 블록 아래 |
| 프롬프트 모양 | `~/.p10k.zsh`. `p10k configure`가 만듭니다 |

블록 아래의 값은 공통 설정보다 나중에 적용됩니다.
공통 설정은 `~/.gitconfig.local`도 불러오므로, 이미 사용하던 파일은 그대로 두어도 됩니다.

## 5. 검증

설치한 묶음만 확인합니다.

```bash
zsh -n ~/.zshrc && zsh -n ~/.zprofile
git config --global --includes --show-origin --get-all pull.rebase
git config --global --includes --get user.email
nvim --headless +qa
```

- `pull.rebase`의 출처에 저장소의 `shell/gitconfig`가 나와야 합니다. 사용자의 값이 따로 있으면 함께 나오며, 마지막 값이 적용됩니다.
- `nvim` 명령은 처음 실행할 때 플러그인을 내려받습니다.
- 심링크가 저장소의 파일을 가리키고, 불러오기 대상이 심링크가 아닌 실제 파일인지 확인합니다.
- 저장소에서 `git status`를 실행해 설치 과정이 저장소 파일을 변경하지 않았는지 확인합니다.
- 새 터미널에서 오류가 없는지는 사용자에게 확인을 부탁합니다. 처음 열 때 zinit이 플러그인을 내려받습니다.

## 6. 보고

다음을 알리고 마칩니다.

- 설치한 묶음과 변경한 파일
- 백업 위치
- 건너뛴 항목과 이유
- 사용자가 직접 할 일(로그인, 새 터미널 열기)

## 되돌리기

- **불러오기**: 홈의 파일에서 `# >>> dotfiles >>>`부터 `# <<< dotfiles <<<`까지 삭제합니다. 원래 심링크였던 파일은 백업한 심링크로 되돌립니다.
- **심링크**: 링크를 삭제하고 `~/.dotfiles-backup/<시각>/`의 파일을 원래 위치로 옮깁니다.
- **hook**: `~/.claude/settings.json`에서 추가한 `EnterWorktree` 항목만 삭제합니다.
