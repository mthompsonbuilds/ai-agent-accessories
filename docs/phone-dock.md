# Grok Bot Phone Dock

**Status: #1 priority, lead project as of Dec 26, 2026.**

## Build plan

The plan in [`phone-dock-build-plan.md`](phone-dock-build-plan.md) covers Stage 1 (plain dock) and Stage 2 (on-dock cartoon face with the M5Stack AtomS3R AI Chatbot Kit).

## Concept

A 3D-printed desk dock or stand. You place your iPhone on it, and that automatically starts a two-way voice call to your personal Grok Bot (the one with your memory, not plain Grok). Audio goes through the phone's own speaker and mic. The dock has no AI of its own. It is a physical way to start a conversation with the assistant you already use.

## Trigger options

**Primary:** a MagSafe/Qi charger automation in Shortcuts. Use "When iPhone is connected to power" and set it to run immediately.

**Backup:** an NFC sticker inside the dock, using a Shortcuts NFC automation.

## Action

The automation can use either of these:

- The Shortcuts "Call" action, pointed at the Grok Bot's phone number
- Grok Bot's official "Start Voice Chat" Shortcut

## Build path

v1 uses no active electronics.

1. Print a stand.
2. Glue in a ~$1 NFC sticker, or drop in a cheap MagSafe charging puck.
3. Build one automation in Shortcuts.

## Ratings (Dana's opinion, not measured)

- Prototype: 9/10
- Product: 6/10 (easy to copy, the magic is in the free Shortcut)

## Timeline

A desk prototype is achievable in about a day.

## Origin

This combines the Tap Dock NFC concept with a phone-charging-dock form factor. It is inspired by BotPOD's desk presence, but it is a bridge to the user's existing Grok Bot rather than a separate AI.

## Known catches

- NFC reading needs the screen awake.
- The charger trigger fires on any charge, so use a pad dedicated to the dock.
- Starting a call or opening the app may need a Face ID unlock.
- The charger and NFC triggers can run automatically, but the Call step itself may still show its own prompt. Needs a test on the phone.

## Roles

Mark has no hardware or software background. Dana (his AI chief of staff) handles all code, flashing, and step-by-step guidance. Mark only does the physical plugging in and assembly.

## Priority note

This supersedes the Push-to-Talk Button as the lead project for now. The button stays as a follow-on wearable idea. See [`docs/push-to-talk-button.md`](push-to-talk-button.md).
