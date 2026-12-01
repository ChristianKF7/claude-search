# Spec: search every Claude Code chat from Rex

## The problem

Claude Code's resume list is built around the directory you're in. That's fine
until you want to get back to a conversation and can't remember where you
started it. You remember what you were talking about, but not whether it was
in `~/Downloads`, the project folder, or your home directory.

I want to find a chat by what was said in it, without having to pin down the
directory first.

## What I want

Press **Cmd+Shift+F** in Rex. The current pane splits, and the new pane is a
search box covering every Claude Code session on the machine, from every
directory. Type a few words, pick the chat, and carry on where it left off.

## How it should behave

**Opening it**
- Cmd+Shift+F opens the search to the right of the focused pane and leaves the
  current pane alone. With no focused pane, it opens a new tab.
- It's also in the command palette as "Search Claude Chats".

**Searching**
- It looks at chat titles, directories, and what you and Claude wrote. Tool
  output and hook noise stay out of the results.
- Every word has to appear, in any order. Lowercase matches any case; a word
  with a capital in it matches exactly.
- Newest chats come first. Each row shows the date, directory, and title, with
  a preview of the matching text.

**Picking a chat**
- Enter resumes the chat in the directory it was started in.
- If the chat is already open in another Rex pane, Enter goes there instead of
  resuming it a second time. If Rex won't allow the jump, it says where the
  chat is.
- Ctrl-O opens a shell in the chat's directory.
- Esc closes the search.

**Permissions**
- Resumed chats run with `--dangerously-skip-permissions`, to match how I
  normally start Claude. That means Claude acts without asking first, so anyone
  else using this should decide whether they want that line.

## Limits

- It only sees sessions saved on this machine (`~/.claude/projects`). Cloud
  sessions, other machines, and chats Claude Code has cleaned up won't show up.
- Subagent transcripts aren't listed separately.
- Going to a chat in a *different* Rex session needs Remote Control turned on
  in Rex Settings > General. Moving between tabs in the same session doesn't.
- Readable chat text is cached in `~/.cache/claude-search`, accessible only to
  your user account.

## Done when

- [x] Search finds chats from different directories
- [x] Enter resumes a chat in its original directory, with the right flag
- [x] Enter goes to an already-open chat in the same Rex session
- [x] A chat open in another Rex session gets a clear message
- [x] Esc closes the pane
- [ ] Cmd+Shift+F confirmed with a physical key press
- [ ] Cross-session jump confirmed with Remote Control on
