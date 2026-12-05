# dotfiles

Настройки этого Mac под версией: правила для Claude, git-хуки, настройки git и оболочки.
Файлы лежат здесь, а на привычных местах — ссылки на них.

| Здесь | Ссылка на месте | Что это |
|---|---|---|
| `claude/CLAUDE.md` | `~/.claude/CLAUDE.md` | общие правила для Claude во всех проектах |
| `git/hooks/` | `~/.config/git/hooks` (`core.hooksPath`) | pre-commit: секреты и автор; commit-msg: заголовок ≤72, пустая строка, тело; pre-push: без переписывания и удаления main |
| `git/gitconfig` | `~/.gitconfig` | имя и почта, вход через `gh`, prune, обслуживание, rerere |
| `zsh/zshrc`, `zsh/zprofile` | `~/.zshrc`, `~/.zprofile` | PATH, Homebrew, окружение ESP8266 |

**Чего здесь нет и не будет:** ключей `~/.ssh`, токенов, `.env`, истории команд, сессий и кэша `~/.claude`.
Секреты хранятся в менеджере паролей.

## Новый Mac

```bash
git clone https://github.com/Unk1nd77/dotfiles ~/dotfiles
mkdir -p ~/.config/git ~/.claude
ln -s ~/dotfiles/git/hooks ~/.config/git/hooks
ln -s ~/dotfiles/git/gitconfig ~/.gitconfig
ln -s ~/dotfiles/zsh/zshrc ~/.zshrc
ln -s ~/dotfiles/zsh/zprofile ~/.zprofile
ln -s ~/dotfiles/claude/CLAUDE.md ~/.claude/CLAUDE.md
```

## Как вести

Правку файла по ссылке видно здесь (`git -C ~/dotfiles status`). Каждое законченное изменение правил или
хуков — коммит со сводкой, push по слову владельца.
