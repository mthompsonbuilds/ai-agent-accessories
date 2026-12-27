# Phone Dock build plan and parts list

Written Dec 27, 2026. This adds the face Mark agreed to on Dec 26 ("that's the move") to the Phone Dock plan in [`phone-dock.md`](phone-dock.md).

## What we are building

Two stages.

1. **Plain dock.** A printed stand. Setting the iPhone on it starts a two-way voice call to Mark's personal Grok Bot. No electronics of its own.
2. **Dock face.** A small mic and a small screen built into the dock. The mic listens to the room's loudness. The screen shows a simple cartoon Dana face: idle, listening, or talking. The face lives on the dock, not on the iPhone, so there is no iPhone app and no App Store.

A realistic live avatar can be a paid upgrade later. It is not part of this build.

## Stage 1: plain dock

### Parts

| Part | Price | Notes |
| --- | --- | --- |
| Printed stand | Roughly the cost of a small phone-stand print plus shipping. One published example put a delivered phone stand near $19. Get a quote before ordering. | Mark does not own a 3D printer yet. Order the print from an online service or a library. |
| MagSafe charger, dedicated to the dock | Apple lists the MagSafe Charger (1 m) at $39. A cheaper Qi magnetic puck can work if it reliably starts charging. | Primary trigger is the Shortcuts "connected to power" automation. Keep this charger only for the dock, because that trigger fires on any charge. |
| NFC sticker (backup) | About $1. A 12-pack of NTAG213 stickers was listed around $6.80. | Backup trigger if the charger automation is unreliable. NFC reading needs the screen awake. |

### Steps

1. Design the stand so the phone sits on the MagSafe puck, with a pocket later for the face board and screen.
2. Order the print.
3. Seat the MagSafe puck in the stand and plug it in.
4. On the iPhone, in Shortcuts, make a personal automation: Charger, Is Connected. Turn off Ask Before Running.
5. Set the action to either Call, pointed at the Grok Bot phone number, or Grok Bot's Start Voice Chat shortcut. Prefer calling the bot's phone number if we want the face later, because a regular phone call can keep running while another screen is in front. The face is on the dock, so this matters less than it did for an on-phone face.
6. Test: place the phone on the dock and see whether the call starts with no tap. Watch for a Face ID prompt or a confirmation on the call action itself.
7. If the charger trigger is unreliable, glue the NFC sticker where the phone rests and repeat the test with an NFC automation, Ask Before Running turned off.

Dana handles the shortcut setup guidance and any code. Mark does the physical assembly.

## Stage 2: dock face

### Parts

| Part | Price | Notes |
| --- | --- | --- |
| [M5Stack AtomS3R AI Chatbot Kit V1B](https://shop.m5stack.com/products/atoms3r-ai-chatbot-kit-8mb-psram-v1b) | $21.00 on the M5Stack store, listed in stock on Dec 27, 2026 | One kit: AtomS3R with a 0.85 inch 128 x 128 color screen, plus the Atomic Voice Base with a microphone and a small speaker. About 24 mm square. USB-C power. This is the recommended face board because the screen, mic, and speaker come together. |
| USB-C cable and a phone charger brick | Use one already on hand if possible | Powers the face board. Separate from the MagSafe puck if that puck uses its own cable. |
| Printed pocket in the stand | Included in a revised print | Holds the board so the screen faces Mark and the mic can hear the room. |

The 0.85 inch screen is small. It is enough for cartoon eyes and a mouth on a prototype. A larger screen can come later if the small one is hard to read.

Do not use the kit's speaker for the conversation. The call audio stays on the iPhone.

### How the face decides what to show

1. The mic on the dock measures how loud the room is. It does not record the conversation and does not send audio to the phone.
2. Quiet room, phone not on a call: idle face, slow blink.
3. Sound above a set level: talking face, mouth moving with the loudness.
4. A short pause after sound: listening face.

This cannot reliably tell Mark's voice from Dana's. Loudness is enough for a prototype. Distance helps a little if the mic sits closer to the phone's speaker than to Mark.

### Steps

1. Finish Stage 1 first, and confirm the call starts when the phone is set down.
2. Order the AtomS3R AI Chatbot Kit and a revised stand with a face pocket, or mount the kit on the front of the first stand.
3. Dana writes the firmware: read the mic level, pick idle, listening, or talking, and draw the cartoon face.
4. Flash the board. Mark plugs it in and sets it in the dock.
5. Place a call from the dock and tune the loudness threshold so the mouth moves when someone is talking and rests when the room is quiet.
6. Only after that works, decide whether a bigger screen or a realistic avatar is worth it.

## Checks on claims from Dec 26

- **Charger and NFC automations can run without asking.** Confirmed. Apple lists Charger and NFC among personal automations that can run automatically once Ask Before Running is off. Apple also warns that an action inside the shortcut can still show its own prompt. So the trigger can be automatic, and the call step still has to be tested on the phone.
- **Grok Bot does not expose call state or audio levels.** Still unconfirmed. Public write-ups describe the Start Voice Chat shortcut and the Action Button, and none of them describe a shortcut or API that reports whether a call is active or how loud it is. Nothing found says such a feature exists. The dock face does not depend on it, because the dock's own mic measures loudness.
- **A companion app getting Bluetooth loudness signals during a call.** No longer needed. The agreed design puts the screen on the dock, so the phone does not have to receive those signals.

## Recommended order

Build and test the plain dock first. Add the $21 face kit only after the call starts on its own. Do not buy a realistic avatar service for this prototype.
