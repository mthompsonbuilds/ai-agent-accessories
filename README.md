# AI Agent Accessories

3D-printable accessories that work with your own personal AI agent.

These gadgets have no AI of their own. They sit on a desk, in a pocket, or on a keychain, and they talk to the assistant you already use — through NFC shortcuts, webhooks, simple APIs, and similar hooks.

## The idea

You already have a personal AI agent. What you do not have is a physical way to start a conversation, see that it needs you, or glance at a daily summary without opening an app.

This project is a set of small 3D-printable objects that fill that gap. Print a stand, drop an NFC sticker inside, tap your phone, and a shortcut asks your AI for a briefing. Put an LED on a cheap Wi-Fi board, and a webhook turns it green when a task finishes. The intelligence stays in the assistant you already chose. The accessory is just the physical link.

## Accessory ideas

**Current lead / top priority: Grok Bot Phone Dock.** A 3D-printed desk dock. Place your iPhone on it and a Shortcuts automation starts a two-way voice call with your personal Grok Bot. Full notes: [`docs/phone-dock.md`](docs/phone-dock.md). Build plan: [`docs/phone-dock-build-plan.md`](docs/phone-dock-build-plan.md).

Ranked from easiest to hardest to build.

1. **Tap Dock (Easy)** — NFC sticker inside a printed stand. Tapping a phone runs a shortcut that asks your AI something, such as a daily briefing or starting focus mode.
2. **Status Light (Easy)** — LED orb on a cheap Wi-Fi board (ESP32) that changes color when your AI needs you or finishes a task, via a webhook.
3. **E-ink Daily Board (Medium)** — Small e-ink screen in a printed frame showing your AI's daily summary.
4. **Status Keychain (Medium)** — Tiny Bluetooth/LED keychain that buzzes or lights for urgent AI alerts.
5. **Desk Companion Face (Medium)** — Small screen with an animated face that reacts to your AI's state.
6. **Approve Button (Hard)** — Physical button to approve AI actions. Hard because AI apps do not allow outside approvals yet.
7. **Talk-to-me Puck (Hard)** — Mic/speaker puck that hands voice to your AI. See also item 8, Push-to-Talk Button, a wearable hold-to-talk version.
8. **Push-to-Talk Button (Hard)** — *Future build, not started. Follow-on wearable after the Phone Dock.* Press the button to talk, release it, and your AI answers out loud. It is not always listening like Siri. It uses an ESP32 with an I2S microphone, a small speaker, and a button in a printed shell, and it talks to a realtime voice API. It must be easy to reach and work one-handed without pulling out your phone. Open design question: battery or USB-C power. Full specs: [`docs/push-to-talk-button.md`](docs/push-to-talk-button.md).

   **Form factor design targets**
   - **Keychain fob**: hangs on keys, pressed with the thumb.
   - **Lanyard/necklace wearable**: hangs at chest height, mic faces up toward the mouth.
   - **Shirt clip**: clips to a collar or pocket, mic faces up toward the mouth.

   **Short parts/spec summary**
   - Board: ESP32-S3 (for example Seeed XIAO ESP32S3 Sense, which has a built-in digital mic and battery charging). Easiest all-in-one option: M5Stack Atom Voice, 24 x 24 x 17 mm, with mic, speaker, button, and RGB LED.
   - Audio: I2S MEMS mic (INMP441) and I2S amp (MAX98357A) with a small 8 ohm speaker. Voice API PCM at 16 or 24 kHz.
   - Button: momentary tactile switch to a GPIO, debounced in software. Status LED (WS2812/SK6812).
   - Power: small 3.7 V LiPo with charging, or USB-C only.
   - Voice: xAI Speech to Speech (Grok Voice) realtime WebSocket API, compatible with the OpenAI Realtime API, $0.08 per minute of audio. The API key must stay on a small server or relay, or the device uses short-lived ephemeral tokens.

More detail, rough parts lists, and how each one connects to an agent are in [`docs/ideas.md`](docs/ideas.md).

## Roadmap

Current lead: **Grok Bot Phone Dock** ([`docs/phone-dock.md`](docs/phone-dock.md)).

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
| [`docs/`](docs/) | Extra notes, including [`docs/ideas.md`](docs/ideas.md) and [`docs/phone-dock.md`](docs/phone-dock.md). |

This repo is documentation and scaffolding for now. Firmware, print files, and shortcut exports will land in those folders as each accessory is built.

## Author

GitHub: [mthompsonbuilds](https://github.com/mthompsonbuilds)
