# Accessory ideas

These accessories have no AI of their own. Each one is a physical link to the personal AI agent the owner already uses. Ranked from easiest to hardest.

## 1. Tap Dock (Easy)

A printed stand with an NFC sticker inside. Tap a phone on the dock and a shortcut runs: ask the AI for a daily briefing, start focus mode, or fire any other shortcut the owner already trusts.

**Rough parts**

- 3D-printed stand
- NFC sticker (NTAG213 or similar)
- Phone with Shortcuts (iOS) or an NFC automation app (Android)

**How it connects**

The sticker stores a URL or shortcut trigger. The phone does the work. The AI agent is reached the same way the owner already reaches it: a shortcut action, a share-sheet prompt, or a webhook the shortcut calls. The dock itself never talks to the network.

## 2. Status Light (Easy)

An LED orb on a cheap Wi-Fi board (ESP32). Color changes when the AI needs the owner or finishes a task.

**Rough parts**

- ESP32 (or similar Wi-Fi board)
- RGB LED or small LED ring
- USB power
- 3D-printed orb / diffuser

**How it connects**

The agent (or a small relay the owner controls) sends a webhook when state changes. Firmware on the board maps that payload to a color: for example idle, working, needs you, done. A simple HTTP POST is enough; no custom AI runtime on the device.

## 3. E-ink Daily Board (Medium)

A small e-ink screen in a printed frame that shows the AI's daily summary.

**Rough parts**

- E-ink display module
- ESP32 or similar board
- USB or battery power
- 3D-printed frame

**How it connects**

On a schedule, or when the agent publishes a new summary, the board fetches a short text payload over Wi-Fi (webhook push or a simple GET). E-ink holds the last summary with almost no power, so the board can sleep between updates.

## 4. Status Keychain (Medium)

A tiny Bluetooth/LED keychain that buzzes or lights for urgent AI alerts.

**Rough parts**

- Small BLE microcontroller or LED/buzzer module
- Coin cell or tiny LiPo
- 3D-printed shell
- Phone as the bridge (the keychain itself may not have Wi-Fi)

**How it connects**

The phone already talks to the AI. A shortcut or companion notification on the phone forwards urgent alerts over Bluetooth to the keychain. The keychain only buzzes or lights; it does not run the agent.

## 5. Desk Companion Face (Medium)

A small screen with an animated face that reacts to the AI's state: listening, thinking, waiting, done.

**Rough parts**

- Small color display
- ESP32 or similar board
- USB power
- 3D-printed body or stand

**How it connects**

Same pattern as Status Light, with richer state. The agent posts a status webhook; firmware picks a face animation. Optional later: a button that starts a shortcut on the paired phone.

## 6. Approve Button (Hard)

A physical button to approve AI actions.

**Rough parts**

- Button
- ESP32 or similar board
- USB power
- 3D-printed enclosure

**How it connects**

The button can send a webhook when pressed. The hard part is the other side: most AI apps do not yet allow an outside device to approve an action. This stays on the list until those apps expose a real approval hook. Until then, a press can at most notify the owner or trigger a shortcut the owner already controls.

## 7. Talk-to-me Puck (Hard)

A mic/speaker puck that hands voice to the owner's AI.

**Rough parts**

- Microphone
- Speaker
- Board with audio I/O (ESP32-S3 or similar)
- USB or battery power
- 3D-printed puck

**How it connects**

The puck captures speech and plays replies. Getting audio to and from a personal AI agent usually needs an app, a local bridge, or an API the agent actually supports. That integration is why this is last. The puck still has no AI of its own; it is a voice endpoint for the assistant the owner already uses.

## Build order

1. Tap Dock
2. Status Light
3. Medium ideas, once the first two work
4. Hard ideas, when AI apps expose the needed hooks

Sales path later: print files first, then DIY kits, then finished units.
