<div align="center">

# MORSE

**Message-Oriented Relay & Speech Engine**

A screen-reader-first Telegram client.

</div>

MORSE is a local-first Telegram client for blind and low-vision people. Every flow — signing in,
switching accounts, reading a forum, sending a voice note, restoring a deleted message, changing
speech settings — is built to be completed with a keyboard and a screen reader alone.

It is a complete client, not a reduced demonstration: messaging, media, voice, forums, search,
bots, Mini Apps, Business features and the privacy tools people expect from a modern Telegram
client.

## Principles

- **Screen reader first.** Semantic HTML, meaningful announcements and deliberate focus
  management. NVDA and Narrator on Windows are the first targets.
- **Keyboard only.** Every action has a keyboard path, visible focus and no traps.
- **Local and private.** Messages, media and session keys stay on the user's machine. There is no
  MORSE server between the user and Telegram.
- **No cgo on desktop.** Prism is loaded through purego; SQLite uses a pure-Go encryption VFS;
  Opus is pure Go.
- **Small surface.** One Go binary, server-rendered HTML, a little CSS and JavaScript — no SPA,
  no Electron, no JavaScript build pipeline.
- **No overlays.** No canvas controls, clickable `div`s or accessibility overlay hacks.

The 1.0 scope includes Ghost Mode, anti-recall, edit history, a local archive, a notification
center, bot keyboards and Mini Apps, Business features and up to 12 connected accounts. Calls,
stories, payments, macOS, Linux and mobile are later phases.

## Repositories

| Repository | Purpose |
| --- | --- |
| [morse](https://github.com/morse-im/morse) | The client, architecture, accessibility contract and delivery plan |
| [.github](https://github.com/morse-im/.github) | Organization profile and community files |

## How it works

MORSE talks to Telegram directly over MTProto and serves its interface on `127.0.0.1`. The UI is
ordinary HTML rendered by a Go server with `templ`, enhanced with `htmx` and Server-Sent Events.

Two shells share the same HTTP handler:

- a browser in app mode for the first runnable shell;
- a Wails v3 native window for tray, global hotkeys, notifications and installers.

Wails loads the local server rather than its built-in asset server, because the asset server does
not support streaming responses and would break SSE.

Speech is routed through [Prism](https://github.com/ethindp/prism), loaded through purego, so
read-aloud can use the screen reader the user already runs or a system TTS engine. Prism is the
only speech backend; MORSE does not ship a screen reader of its own.

## Status

Pre-alpha. The architecture, accessibility contract and plan are written; there is no runnable
build yet. Progress and the roadmap live in the [morse repository](https://github.com/morse-im/morse)
and its [plan](https://github.com/morse-im/morse/blob/main/docs/PLAN.md).

## Get involved

Blind and low-vision users, screen reader users and accessibility testers are especially welcome.
Read [CONTRIBUTING.md](https://github.com/morse-im/morse/blob/main/CONTRIBUTING.md) before opening
an issue or a pull request.

## Attribution

MORSE's feature research builds on [Telegram Desktop](https://github.com/telegramdesktop/tdesktop),
[AyuGram Desktop](https://github.com/AyuGram/AyuGramDesktop) and
[SleepyGram](https://github.com/slpkbt/SleepyGram). Ghost Mode, anti-recall, edit history and the
local archive are ideas studied in those projects. See the
[full notice](https://github.com/morse-im/morse/blob/main/NOTICE.md) for attribution and
dependency licenses.

## License

MORSE is free software under the GNU General Public License v3.0. MORSE is an independent
project and is not affiliated with Telegram Messenger Inc.
