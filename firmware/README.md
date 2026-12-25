# Firmware

Board code for accessories that need a microcontroller.

Start with [`status-light/`](status-light/), which will listen for a webhook (or poll a simple API) and set LED color.

No firmware is in the repo yet. Keep Wi-Fi credentials and webhook secrets out of git; use a local `secrets.h` or `.env` that `.gitignore` already covers.
