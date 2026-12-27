# Push-to-Talk Button

**Status: Future build, not started.**

## What it is

Press a button to talk, release it, and your personal AI agent answers out loud. Unlike Siri, it is not always listening: the mic is only live while the button is held. The first target voice is Grok (xAI). It must be easy to reach and work one-handed without pulling out your phone.

Note: the xAI voice API is a developer API for Grok. It is not known to connect to a personal Grok Bot assistant's own memory or chat. No public device API for the Grok Bot app has been found.

## Hardware

**Boards**
- **ESP32-S3** (recommended): dual-core 240 MHz, Wi-Fi + BLE, enough RAM (PSRAM) for audio buffers and TLS.
- **Seeed XIAO ESP32S3 Sense**: 21 x 17.8 mm, 8 MB PSRAM, 8 MB flash, built-in digital microphone, charge LED (onboard battery charging). [Seeed](https://www.seeedstudio.com/XIAO-ESP32S3-Sense-p-5639.html)
- **M5Stack Atom Voice (Atom Echo)**: 24 x 24 x 17 mm, 5 g, ESP32-PICO-D4, SPM1423 PDM mic, 0.8 W speaker (NS4168 I2S), one button, SK6812 RGB LED. Smallest all-in-one start, but older ESP32 with 4 MB flash and a quiet speaker. [M5Stack](https://shop.m5stack.com/products/atom-echo-smart-speaker-dev-kit)
- **M5Stack AtomS3R / Core S3, ESP32-S3-BOX-3**: ESP32-S3 options with screens; good for a desk prototype, too big for a fob.
- **Raspberry Pi Zero 2 W**: runs Linux, easy software, but bigger, slower to boot, and uses more power. Not good for a wearable.
- **nRF52 Bluetooth button to phone**: very low power and tiny, but the phone does the AI call, so the phone usually has to be nearby or unlocked. Good fallback if direct Wi-Fi voice is too hard.

**Mic and speaker**
- I2S MEMS mic such as INMP441 or ICS-43434.
- MAX98357A I2S amplifier plus a small 8 ohm, 1 W speaker.
- xAI accepts PCM at 8000, 16000, 22050, 24000, 32000, 44100, or 48000 Hz. 16 kHz or 24 kHz is plenty for speech.

**Button and status light**
- Momentary tactile switch from a GPIO to GND, using the chip's internal pull-up. Debounce in software (about 20 to 50 ms).
- Hold to talk: on press, start streaming mic audio; on release, send the commit event so the AI answers.
- One WS2812/SK6812 LED for status: for example blue while listening, amber while thinking, green while speaking.

**Power**
- Battery: 3.7 V LiPo plus a charger. The XIAO charges a LiPo itself; otherwise a TP4056 USB-C board with protection.
- USB-C wired: simplest and no battery safety concerns, but it ties the device to a desk or cable.
- Battery life (estimate only): an ESP32 on Wi-Fi draws roughly 80 to 160 mA while active. A 300 to 500 mAh cell could give a few hours of active talking, and much longer if the board deep-sleeps between presses. Needs measuring on real hardware.

## Voice API

- xAI **Speech to Speech API**: realtime WebSocket at `wss://api.grok.com/v1/realtime?model=grok-voice-latest`. [Guide](https://docs.x.ai/developers/model-capabilities/audio/speech-to-speech)
- Compatible with the OpenAI Realtime API: change the base URL, API key, and model. [Pricing](https://docs.x.ai/developers/models/voice-agent-api)
- Price: $0.08 per minute of audio, plus $0.004 per text input message. Push-to-talk sessions are billed only for audio sent and received.
- Manual turns: set `turn_detection.type` to `null` and send the commit event when the user finishes speaking.
- Auth: the API key is server-side only. A device should get short-lived [ephemeral tokens](https://docs.x.ai/developers/model-capabilities/audio/ephemeral-tokens) from a small server the owner controls, or send audio through that server as a relay.
- Alternative: a Bluetooth button that triggers the phone's assistant app. Simpler hardware, but it depends on the phone.

## Existing projects

- [OpenAI openai-realtime-embedded (ESP32 branch)](https://github.com/openai/openai-realtime-embedded/tree/esp32): OpenAI's SDK for ESP32-S3 realtime voice.
- [ElatoAI](https://github.com/akdeb/ElatoAI): realtime voice AI on ESP32 for AI toys and desk companions.
- [Home Assistant Voice Preview Edition](https://www.home-assistant.io/voice-pe/): open ESP32-S3 voice speaker for the home.
- Commercial wearables and recorders: Rabbit R1, Humane AI Pin, Friend, Omi, Plaud, Limitless pendant. They show demand for pocket AI hardware, but most listen continuously or record, rather than push-to-talk.

## Form factor design targets

All three must be reachable and usable one-handed without taking out a phone. Sizes below are design targets (estimates), not measured.

| Target | Size target | Battery it allows | Mic / speaker placement | Attachment |
| --- | --- | --- | --- | --- |
| Keychain fob | about 45 x 35 x 15 mm | small, about 150 to 300 mAh | mic hole on the front face; speaker grille on the front or side, kept away from the mic | keyring loop at one end |
| Lanyard/necklace wearable | about 50 x 40 x 15 mm | about 300 to 500 mAh | mic on the top edge facing the mouth; speaker on the front facing outward | lanyard eyelet or slot at the top |
| Shirt clip | about 50 x 35 x 18 mm including clip | about 250 to 400 mAh | mic on the top edge facing the mouth; speaker on the front | printed or metal clip on the back |

**Model in Blender**
- Button cap
- Mic port hole(s)
- Speaker grille
- USB-C cutout
- Battery bay
- PCB standoffs
- LED diffuser window
- Snap-fit or screw lid
- Attachment: keyring loop, lanyard eyelet, or clip
- Tolerances about 0.2 to 0.3 mm for mating parts
- Material: PLA is fine for desk tests; PETG is tougher for something carried on keys or worn

[Kiln](https://www.kiln3d.com/) is a real AI 3D-design tool: describe a part, it designs and checks it, and it can print or order it. It lists Grok among supported AIs and can order prints for people without a printer.

## Rough bill of materials (v1 prototype, hobby prices)

| Part | Price | Source |
| --- | --- | --- |
| Seeed XIAO ESP32S3 Sense (built-in mic) | $18.90 | Seeed |
| INMP441 + MAX98357A I2S audio kit (amp needed; mic optional with Sense) | $12.99 | Amazon |
| Small 8 ohm 1 W speaker (4 pack) | $7.49 | Amazon |
| 500 mAh 3.7 V LiPo | $3.69 | listed retailer |
| Tactile button | under $1 | estimate |
| WS2812 LED, wires, filament | about $2 to $4 | estimate |
| **Estimated total** | **about $45 to $50** | before shipping |

Cheaper start: M5Stack Atom Voice at $13.50 already has mic, speaker, button, and LED, but no battery.

## Recommended v1 path

1. Prototype on USB-C power with an M5Stack Atom Voice or XIAO ESP32S3 Sense on the desk.
2. Use a small relay server that holds the xAI API key and hands out ephemeral tokens.
3. Once push-to-talk works, move to a battery and try the three wearable shapes.
4. No printer yet: design in Blender or Kiln and order the prints.
