**Language / Język / Sprache:** [Polski](README.md) · **English** · [Deutsch](README.de.md)

# FCbridge

**Full Betaflight configuration over WiFi — no USB cable, right at the field.**
FCbridge is a small ESP32 module that lives permanently in your drone on a
free UART of the flight controller. When you need to change a setting, it
wakes up its own WiFi for a short window and passes the controller's serial
port through to the network, so the Betaflight app connects to your drone
exactly like it would over a cable: every configurator tab and the CLI.

An **OZtronic** product. Current firmware version: **1.0.0** — the first
official release of the product.

📄 **Full step-by-step manual (in Polish):** [instrukcja-fcbridge.pdf](docs/instrukcja-fcbridge.pdf) — wiring, first start, the panel, connecting the app and troubleshooting.

🌐 **Flash the firmware from your browser:** [oztronic.github.io/fcbridge/webflasher](https://oztronic.github.io/fcbridge/webflasher/) — no downloads, no tools to install.

![FCbridge in action: the module panel and the Betaflight app connected to a real flight controller](docs/demo.gif)

## What makes FCbridge different

- **Mounted permanently on a free UART of the flight controller** — it is
  always in the drone, ready the moment something needs changing in the field.
- **Works with the official Betaflight app** on desktop, on the phone and in
  the browser; it is discovered on the network automatically, like the
  bridges the app already knows.
- **Full configuration, just like over a USB cable:** every configurator
  tab and the command line (CLI).
- **A radio that sleeps:** it turns on on demand at the press of a button,
  turns itself off when idle, and instantly when the drone arms — in flight
  the module stays silent.
- **No cable in the field:** configure over the module's own WiFi, or over
  your home network on the bench.
- **Free firmware**, updates from the module's own panel and flashing from
  the browser (web flasher) — no software to install.
- **Cheap, popular ESP32-C3 and ESP32-WROOM boards** — a DIY version you
  flash yourself.

## Supported boards

The same firmware runs on two boards — the panel shows the board next to
the version (e.g. `FW 1.0.0-C3`), and the update file is board-specific:
a module accepts only the file for **its own** board.

| Board | Status | Update file (panel / OTA) | First flash (USB) |
|---|---|---|---|
| **ESP32-C3 Super Mini** | main board, fully tested | `fcbridge-ota-<version>.bin` | web flasher or `firmware/esptool/fcbridge-full-0x0-<version>.bin` |
| **ESP32-WROOM DevKit** (classic ESP32) | port, live-tested | `fcbridge-wroom-ota-<version>.bin` | web flasher (board picker) or `firmware/esptool/fcbridge-wroom-full-0x0-<version>.bin` |

| | ESP32-C3 Super Mini | ESP32-WROOM DevKit |
|---|---|---|
| Wiring to the FC | TX = GPIO4, RX = GPIO5 | TX = GPIO16, RX = GPIO17 |
| BOOT button (radio wake-up) | GPIO9 | GPIO0 |
| Status LED | on-board RGB LED | built-in single-colour LED |
| USB | native USB | on-board USB-UART bridge |

⚠️ **Always download the file for YOUR board.** A build for the other
board will not boot on yours. Flashing the wrong file manually means
flashing again over USB.

## Wiring

Four wires to a **free UART** of the flight controller: 5 V, GND and the
two signal lines, TX and RX crossed (module TX to the controller's RX
pad, module RX to the controller's TX pad). On the Betaflight side, the
only thing to set is **MSP on that UART** (Ports tab) — nothing else.

![Wiring diagram](screenshots/schemat-podlaczenia.png)

The bridge is transparent: it does not interpret or change MSP frames,
it only moves bytes between the UART and the network. USB on the flight
controller keeps working in parallel — you can plug and unplug the cable
without affecting the bridge. Flashing the flight controller's own
firmware stays on USB; the bridge does not do that.

## The radio: a short window, on demand only

- Day to day the module's WiFi is **completely off** — it broadcasts
  nothing and takes no space in the 2.4 GHz band.
- After power-up the radio wakes up **by itself for the time you set**
  (40 seconds by default; 20–300 seconds in the panel) — that is your
  window to connect. An open app session keeps the radio on, also in
  the background; a session with no traffic for 5 minutes counts as
  abandoned and the window countdown resumes.
- After you disconnect and the set idle time passes, the radio turns
  off completely. The BOOT button on the module wakes it up again at any
  time (a second press turns it off).
- **Arming kills the radio instantly:** the module sees the MSP traffic,
  and the moment the flight controller arms, WiFi goes off — regardless
  of any session or timer.
- WiFi transmit power is adjustable in the panel — in the field the
  minimum is plenty, the drone stands right next to you.

## The panel

The module's web panel is available only while the radio is on. It opens
by itself on your phone when you join the module's network (captive
portal), and in a normal browser at **fcbridge.local** (the module's own
network) or **fcbridge-xxxx.local** (your home network) — the *Access
addresses* card on the Status tab always shows both addresses with the
module's real values, so you never have to remember an IP.

![Panel — access addresses](screenshots/panel-adresy.png)

- **Status** — whether the flight controller answers on MSP, who is
  connected, bytes transferred, arming state, the mDNS name, and the
  bridge mode switch (below).
- **Radio** — WiFi power, the password for the module's own network — the
  field shows the current password (default `most1234` — set your own), the "kill radio on arm" switch,
  and the home network: SSID, password and the module's address in it
  (static IP with gateway/mask/DNS on Auto, or manual).
- **Update** — firmware update from a file, with a progress bar.
  Settings save themselves as you change them (autosave) everywhere in
  the panel.
- **Info** — version, board, wiring description and support links.

### Two modes: real controller and test mode

On the Status tab (and on the connection card) you choose what the app
will talk to:

- **Real controller (transparent)** — the normal mode: the app talks to
  your flight controller.
- **Test mode (responder)** — a bench mode with no controller attached:
  the module itself answers with test data, so you can check the whole
  connection path. The panel says so in plain words — in test mode the
  app shows the module's test data, not your drone.

## Connecting the Betaflight app

In the panel, on the Status tab, the connection card leads you through
**two steps**: **“Step 1: Accept the certificate”** and then **“Step 2:
Open Betaflight”** — the step 2 button opens the app with this module's
address already filled in; the QR code next to it carries the same
address for a second device. The module is also
announced over mDNS, so the app can find it on your network by itself.

- **Desktop app** — connects over TCP (`tcp://<module address>:5761`)
  or WebSocket (`ws://<module address>/serial`).
- **Web app** (app.betaflight.com, HTTPS) — connects only over the
  encrypted WebSocket, **WSS** (`wss://<module address>:5762/serial`).
  Before the first connection, do **Step 1** on the connection card:
  accept the module's certificate in this browser (once) — the
  certificate is self-signed, the module issues it only for itself;
  without this step the app will only show “Connection failed”.

![Panel — Open Betaflight card](screenshots/panel-polaczenie.png)

## Updates

Later updates are done **from the module's own panel**: open the panel,
go to the "Update" tab and upload the single file for your board from
the `firmware/` folder of this repository (or from the release's Assets
section): `fcbridge-ota-1.0.0.bin` for the ESP32-C3 or
`fcbridge-wroom-ota-1.0.0.bin` for the ESP32-WROOM. The panel shows the
upload progress, the module restarts, and your settings are kept.

**First install (recommended):** flash the firmware straight from your
browser with the [FCbridge Web Flasher](https://oztronic.github.io/fcbridge/webflasher/) —
connect the module over USB, open the page in Chrome, Edge or Opera on
a computer, pick your board from the list and click "Install". Nothing
to download or install.

For advanced users only: first install of a blank module, or a module
that does not respond. The full esptool image lives separately, in the
`firmware/esptool/` folder (`fcbridge-full-0x0-1.0.0.bin` for the C3,
`fcbridge-wroom-full-0x0-1.0.0.bin` for the WROOM, address 0x0).
Note: a full image erases the module's memory, including all settings.
You do not need this file day to day.

## Compatibility

- Any flight controller with a **free UART** and **MSP** enabled on it —
  that is the whole requirement. The bridge does not care about the
  controller model or the firmware version; it only moves MSP bytes.
- **Confirmed live:** full configuration (tabs and CLI) of a Betaflight
  2025.12 flight controller (F405) through the C3 module installed in
  the drone.
- Module hardware: ESP32-C3 Super Mini or ESP32-WROOM DevKit
  (see Supported boards).

## Firmware model and license

You can download the FCbridge firmware **for free** and flash it to your own ESP32 board — the instructions are in this repository. If you prefer a ready-made solution, you can buy an **OZtronic kit**: an assembled board, a case, a cable and support. Both ways are welcome here — we do not fight DIY builders, we come from the same place.

The project is a hobby build; the firmware is and will stay free. If you want to chip in towards the next prototypes: Ko-fi (card/PayPal): ko-fi.com/fpvtaxi · BuyCoffee (BLIK): buycoffee.to/fpv-taxi

Firmware terms of use (full text: [FIRMWARE-LICENSE.md](FIRMWARE-LICENSE.md)):

- the source code **is not published** and remains the property of OZtronic;
- the firmware may be downloaded and used **for personal use**;
- you may **not** sell the firmware (alone or as part of third-party products, including boards with the firmware flashed) or modify it.

## Other OZtronic products

- **[CamTrigger](https://github.com/OZtronic/camtrigger)** — an ESP32 module that controls a GoPro camera over Bluetooth: recording starts when the drone arms, camera status in the Betaflight OSD, and control from your transmitter.

## Legal information

FCbridge is an independent OZtronic product. Betaflight and other names
mentioned in this document are trademarks of their owners. This product
is not affiliated with or endorsed by them; the names serve only to
describe compatibility.

The module software is proprietary (© OZtronic) and uses open source
components under the Apache-2.0, LGPL-2.1 and MIT licenses (including
ESP-IDF/Arduino-ESP32 and mbedTLS) — their sources and license texts are
available in the `third-party/` folder of this repository.
