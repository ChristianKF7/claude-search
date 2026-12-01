# claude-search

Find any Claude Code chat on your machine from Rex, whichever directory you
started it in, and pick it back up. See [SPEC.md](SPEC.md) for how it should
behave.

## Install

```sh
brew install jq ripgrep fzf
mkdir -p ~/.local/bin
install -m 755 claude-search ~/.local/bin/claude-search
~/.local/bin/claude-search --install-rex    # binds Cmd+Shift+F
```

To use a different key, add it to the end: `--install-rex shift+cmd+g`.
To remove the shortcut: `~/.local/bin/claude-search --uninstall-rex`.

**Note:** chats are resumed with `--dangerously-skip-permissions`. Remove that
flag near the end of the script if you want Claude to ask before acting.
