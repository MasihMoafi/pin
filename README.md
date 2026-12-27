# Pin

![Pin](assets/screenshot.png)

Pin keeps your ranked priorities on top of every window. Each line is a task: drag it up or down, color it, give it
subtasks and a date. The list is a plain Markdown file, so any notes app can read and edit it too. Pin follows your
desktop's light or dark appearance.

## Install

- [GitHub releases](https://github.com/MasihMoafi/pin/releases/latest) include an AppImage and a Debian package for 64-bit Linux on Intel and AMD. Make the AppImage executable before opening it.
- [Snap Store](https://snapcraft.io/pinned) users can run `sudo snap install pinned`. The store and GitHub can have different versions.

## See your priorities change in the file

1. Use **Add task** to create three tasks. Drag the first task to the bottom using the handle on its left.
2. Open `Pin.md` in your Documents folder. The same task should now be last.
3. Close and reopen Pin. Check the first task to finish it. It moves to **History** and the file marks it `[x]`. Press **Ctrl+Z** to restore its place.

See [the list file](#the-list-file) if you use a custom path.

## Use

| Do | How |
|---|---|
| New task | **Add task**, or Enter at the end of a task (Enter mid-text splits it) |
| Subtask | **+** on the row, Ctrl+T, or Tab (Shift+Tab lifts it back) |
| Delete | trash icon on the row, Ctrl+Shift+Backspace, or Backspace on an empty task |
| Date and time | Ctrl+D, or **⋯ → Add date** |
| Color | click the round dot: twelve colors or any custom color |
| Done | the checkbox, or Ctrl+Enter |
| Reorder | drag the handle, or Alt+↑ / Alt+↓ |
| Undo / redo | Ctrl+Z / Ctrl+Shift+Z or Ctrl+Y |
| Keep on top | the pin in the header: filled while Pin floats on top |

## The list file

Pin edits `Pin.md` in your Documents folder. A task line looks like
`- [ ] ==🟢Ship the release notes== 📅 2026-11-07 10:00`; two spaces of indent make a subtask.
The six named colors use the `==🟢…==` highlight markers; any other color is saved as
`<mark style="background: #ec4899;">…</mark>`.

## Sync across devices

Sync the list file with your dotfiles tool, Git, or another file-sync service. Pin does not run a sync service itself.
To put the list in a synced folder, add its path to `settings.json` on each device. For a native install:

```json
{ "file": "~/dotfiles/Pin.md" }
```

For a native install, the settings file is `~/.config/Pin/settings.json` (or `$XDG_CONFIG_HOME/Pin/settings.json`
if set). In Snap, it is `~/snap/pinned/current/.config/Pin/settings.json`. Create the folder and file if needed.
In Snap, use the absolute path to the real home directory, for example `/home/your-user/dotfiles/Pin.md`:
`~` there means Snap's private home. Snap's home interface allows non-hidden paths under your real home; a hidden
dotfiles directory or a symlink into one is not accessible.
The optional `PRIORITIES_FILE` environment variable takes precedence over this setting. Window bounds and folded
state are local; you only need to sync the list.

Pin detects disk changes while open. If you are editing or have unsaved changes, it pauses saving and asks whether
to use the disk version or overwrite it with yours. Copy any text you want to keep before choosing. Pin checks the
file before saving and replaces it atomically, but a change made in the instant between that check and replacement
can still collide. Keep Git history or another backup for simultaneous edits across devices.

## Build

The current Linux app uses Rust and Iced. Follow the [native build instructions](native/README.md#build-and-verify). The npm scripts build the earlier Electron app.

MIT licence. Icons: [Lucide](https://lucide.dev) (ISC); see `THIRD_PARTY_NOTICES.md`.

<!-- more-projects:start -->
## More projects

- [Elpis](https://github.com/MasihMoafi/Elpis): a coding agent for the terminal and desktop, with explicit context control
- [Rustidian](https://github.com/MasihMoafi/rustidian): a native Markdown notebook for Linux that opens Obsidian-format vaults
- [rag-mcp](https://github.com/MasihMoafi/rag-mcp): local hybrid search over your documents, as a CLI and MCP server
- [Skills](https://github.com/MasihMoafi/skills): SKILL.md workflows for coding agents
- [WhisperType](https://github.com/MasihMoafi/WhisperType#recordings-and-privacy) for Linux dictation with online transcription
- [Read Aloud](https://github.com/MasihMoafi/read-aloud): select text, press Super+R, hear it in a local voice
- [Love Spot](https://github.com/MasihMoafi/love-spot): a shared drawing board where characters talk, draw and compete with you
- [SVG Studio](https://svg.masihmoafi.com): high-quality image vectorization
- [Clocki](https://github.com/MasihMoafi/clocki): a floating desktop timer for tracking focus hours

All of them: [masihmoafi.com](https://masihmoafi.com/projects)
<!-- more-projects:end -->
