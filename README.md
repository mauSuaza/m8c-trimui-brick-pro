# m8c for TrimUI Brick Pro (stock OS)

Run a **Dirtywave M8 Headless** (Teensy 4.1) on the **TrimUI Brick Pro (TG4040)** with
picture, controls and sound, as a plain app on the **stock TrimUI OS**. No custom firmware needed.

Why this exists: as of November 2026 the Brick Pro isn't supported by Knulli's public builds (the
Brick image shows white stripes on the Pro's screen), the NextUI M8C pak is gone, and PortMaster
has no m8c. The stock OS drives the screen fine, so this packages m8c as a stock app.

## What you need

- TrimUI Brick Pro on stock firmware (tested on kernel `4.9.191`, Aug 2026 build)
- Teensy 4.1 flashed with [M8 Headless firmware](https://github.com/Dirtywave/M8HeadlessFirmware)
  (tested with 6.6.4A), with a FAT32 micro SD card in the Teensy
- A micro USB to USB-C **data** cable (charge-only cables won't work)
- A FAT32 micro SD card for the Brick Pro

## Install

1. Download `M8C-brickpro.zip` from [Releases](../../releases) (or clone this repo).
2. Copy the `Apps/M8C` folder to the Brick Pro's SD card so you end up with `SD:/Apps/M8C/launch.sh`.
3. Put the card in the Brick Pro and turn it on.
4. Plug the Teensy into the Brick Pro's **top** USB-C port. The bottom port doesn't work for this.
5. Open **Apps → M8C**.

## Controls

| Brick Pro | M8 |
|---|---|
| D-pad | Arrows |
| A | PLAY |
| B | SHIFT |
| X | OPTION |
| Y | EDIT |
| Select + B | Quit m8c |

Your songs are saved on the Teensy's SD card, not on the Brick.

## Known limitations

- **Sleep: short reconnect after waking.** Sleeping with m8c open now works. When the Brick wakes,
  the Teensy drops off USB and comes back about 4 seconds later, so m8c shows "device not detected"
  for a moment and then reconnects by itself. The M8 keeps running on the Teensy during sleep.
  - The audio glitches you'd otherwise get after waking are fixed automatically (see
    [How it works](#how-it-works)).
  - Tested with sleeps of about a minute. Still **save often** (Project view → SAVE); songs live
    on the Teensy's SD card, not the Brick's.
  - If something does go wrong after a wake: quit m8c (Select + B) and **restart the Brick**,
    then relaunch M8C. If the Teensy still isn't detected, unplug and replug it as well.
- **Brick volume buttons don't work inside m8c.** Set the volume in the Brick's menu before
  opening M8C, and use the M8's **MIX** level in the Mixer view. (M8 **OUTPUT VOL** does nothing
  on a headless M8: it controls the headphone jack and speakers the Teensy doesn't have.)

## How it works

- **m8c 2.2.3** ARM64 build with SDL 3.2.20 and the Brick framebuffer/controls bridge from
  [myldy20/m8c-trimui-brick-knulli](https://github.com/myldy20/m8c-trimui-brick-knulli) (r2),
  originally made for Knulli on the original Brick. It runs unmodified on the Brick Pro's stock OS.
- **libserialport** (`lib/libserialport.so.0`) isn't on the stock OS, so it's bundled from Debian
  bullseye arm64 (`libserialport0 0.1.1-4`, unmodified).
- **USB serial**: the stock kernel has `cdc_acm` built in, so the Teensy shows up as `/dev/ttyACM0`.
- **Audio fix**: the stock ALSA config defines `sysdefault` without a `CARD` argument, so SDL3 can't
  open `sysdefault:N` to list cards and never finds the M8's USB audio. `asoundrc` overrides
  `ctl.sysdefault`/`pcm.sysdefault` for the m8c process only (`launch.sh` sets `HOME` to the app
  folder and copies it to `.asoundrc`). System audio isn't touched.
- **Sleep/wake audio fix**: after the Brick Pro wakes, the audio clock (PLL register `0x03001060`)
  comes back as `0x89002701` instead of `0x89002401`. The internal codec then runs about 8% fast,
  so m8c's 44.1 kHz stream from the M8 keeps running dry (glitches/"echo") until reboot, and the
  kernel doesn't notice. While m8c is open, `launch.sh` runs a small watcher that writes the
  correct value back through `/sys/class/sunxi_dump`, **only** when both PLL registers match the
  exact bad values measured on a stock Brick Pro. It logs sleep/wake, USB events and any fix to
  `Apps/M8C/sleep.txt`. Diagnosis and fix found by a fellow Brick Pro m8c user, then confirmed
  on a second unit with this build.

## Troubleshooting

`launch.sh` writes `Apps/M8C/log.txt` every run: screen size, input devices, sound cards, the M8's
USB audio formats, ALSA devices, and m8c's own output. `sleep.txt` has sleep/wake events and the audio clock fix. Put the card in a computer and read them.

- `Found M8 in /dev/ttyACM0` missing → try the other USB-C port or another data cable.
- `Cannot find M8 recording device` → audio fix didn't apply; open an issue with your `log.txt`.
  Remove your Wi-Fi MAC address from the log first if you care about that.

## Credits and licenses

- [m8c](https://github.com/laamaa/m8c) by Jonne Kokkonen, MIT (`LICENSE-m8c`)
- Brick port by [myldy20](https://github.com/myldy20/m8c-trimui-brick-knulli), MIT (`LICENSE-m8c-brick-port.txt`)
- [SDL3](https://libsdl.org), zlib license (`LICENSE-SDL.txt`)
- [libserialport](https://sigrok.org/wiki/Libserialport), LGPL-3.0+ (`LICENSE-libserialport.txt`).
  Unmodified binary from Debian; source: <https://sources.debian.org/src/libserialport/0.1.1-4/>
- M8 and M8 Headless firmware © Dirtywave. Not included here; get it from Dirtywave.
- Launcher, ALSA fix and packaging in this repo: MIT (`LICENSE`)

Not affiliated with Dirtywave or TrimUI.
