# claude-notifier

Native OS notifications when Claude Code finishes a task or needs your input. Cross-platform.

## What it does

- **Stop hook** — toast when Claude finishes a turn (Glass sound on macOS).
- **Notification hook** — toast when Claude needs permission or input (Funk sound on macOS), with the prompt message in the body.

## Install

In Claude Code, replace `<owner>/<repo>` with this repo's GitHub path:

```
/plugin marketplace add <owner>/<repo>
/plugin install claude-notifier@claude-notifier
```

Then restart Claude Code or open `/hooks` once to load.

## Platform requirements

- **macOS** — works out of the box via `osascript`. For prettier toasts: `brew install terminal-notifier`.
- **Linux** — needs `notify-send` (`sudo apt install libnotify-bin` or distro equivalent).
- **Windows** — falls back to `msg`. For prettier toasts: `Install-Module BurntToast -Scope CurrentUser` in PowerShell.

## Uninstall

```
/plugin uninstall claude-notifier@claude-notifier
```
