# AI Agent Accessories

3D-printable accessories that work with your own personal AI agent.

These gadgets have no AI of their own. They sit on a desk, in a pocket, or on a keychain, and they talk to the assistant you already use — through NFC shortcuts, webhooks, simple APIs, and similar hooks.

## The idea

You already have a personal AI agent. What you do not have is a physical way to start a conversation, see that it needs you, or glance at a daily summary without opening an app.

This project is a set of small 3D-printable objects that fill that gap. Print a stand, drop an NFC sticker inside, tap your phone, and a shortcut asks your AI for a briefing. Put an LED on a cheap Wi-Fi board, and a webhook turns it green when a task finishes. The intelligence stays in the assistant you already chose. The accessory is just the physical link.

## Accessory ideas

Ranked from easiest to hardest to build.

1. **Tap Dock (Easy)** — NFC sticker inside a printed stand. Tapping a phone runs a shortcut that asks your AI something, such as a daily briefing or starting focus mode.
2. **Status Light (Easy)** — LED orb on a cheap Wi-Fi board (ESP32) that changes color when your AI needs you or finishes a task, via a webhook.
3. **E-ink Daily Board (Medium)** — Small e-ink screen in a printed frame showing your AI's daily summary.
4. **Status Keychain (Medium)** — Tiny Bluetooth/LED keychain that buzzes or lights for urgent AI alerts.
5. **Desk Companion Face (Medium)** — Small screen with an animated face that reacts to your AI's state.
6. **Approve Button (Hard)** — Physical button to approve AI actions. Hard because AI apps do not allow outside approvals yet.
7. **Talk-to-me Puck (Hard)** — Mic/speaker puck that hands voice to your AI.

More detail, rough parts lists, and how each one connects to an agent are in [`docs/ideas.md`](docs/ideas.md).

## Roadmap

1. Start with **Tap Dock**.
2. Then build **Status Light**.
3. Add the medium ideas once those two work end to end.
4. Revisit the hard ideas when AI apps expose the needed hooks.

Sales path, later:

1. Print files first.
2. Then DIY kits.
3. Then finished units.

## Folder guide

| Path | What lives here |
| --- | --- |
| [`prints/`](prints/) | STL/3MF print files, one subfolder per accessory. Starts with `prints/tap-dock/` and `prints/status-light/`. |
| [`firmware/`](firmware/) | Code for boards. Starts with `firmware/status-light/`. |
| [`shortcuts/`](shortcuts/) | Phone shortcut and NFC setup guides. |
| [`docs/`](docs/) | Extra notes, including [`docs/ideas.md`](docs/ideas.md). |

This repo is documentation and scaffolding for now. Firmware, print files, and shortcut exports will land in those folders as each accessory is built.

## Author

GitHub: [mthompsonbuilds](https://github.com/mthompsonbuilds)
