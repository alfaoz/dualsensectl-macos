# dualsensectl-macos

macOS port of [dualsensectl](https://github.com/nowrep/dualsensectl). control your dualsense from the command line.

## why this exists

dualsensectl is a great open-source cli tool for controlling the ps5 dualsense controller — adaptive triggers, lightbar, speaker, mic, haptics, battery, firmware info, the works. but it only runs on linux because it depends on libudev.

turns out 95% of the code is platform-agnostic hid byte manipulation. the only linux-specific part was device monitoring. so this port replaces libudev with iokit/corefoundation, swaps the hidapi backend, and everything just works.

the entire port is behind `#ifdef __APPLE__` — the linux code is untouched. this builds and runs on both platforms.

## what works

tested on macOS sequoia (arm64) with a dualsense over both usb and bluetooth.

| feature | bluetooth | usb |
|---|---|---|
| device listing | yes | yes |
| battery | yes | yes |
| firmware info | yes | yes |
| lightbar | yes | yes |
| player leds | yes | yes |
| adaptive triggers (all modes) | yes | yes |
| mic led | yes | yes |
| speaker routing | — | yes |
| volume | — | yes |
| microphone on/off | — | yes |
| monitor (plug/unplug) | yes | yes |
| power-off | bt only | — |
| firmware update | — | untested |

speaker/mic/volume require usb. this is a hardware limitation of the dualsense, not a software one.

## install

requires [homebrew](https://brew.sh).

```bash
brew install hidapi
git clone https://github.com/alfaoz/dualsensectl-macos.git
cd dualsensectl-macos
make -f Makefile.macos
make -f Makefile.macos install  # installs to /usr/local/bin
```

to install to a different location:

```bash
make -f Makefile.macos PREFIX="$HOME/.local" install
```

### building with meson (alternative)

```bash
brew install hidapi meson
meson setup build
meson compile -C build
```

## usage

```
dualsensectl [options] command [ARGS]
```

### options

```
-l                          list available devices
-d SERIAL                   specify device by serial number (00:00:00:00:00:00)
-w                          wait for shell command to complete (monitor only)
-h --help                   show help
-v --version                show version
```

### examples

```bash
# list connected controllers
dualsensectl -l

# battery level
dualsensectl battery

# lightbar to purple, half brightness
dualsensectl lightbar 128 0 255 128

# weapon trigger on right (resistance + click)
dualsensectl trigger right weapon 3 6 8

# bow trigger on left
dualsensectl trigger left bow 2 5 8 4

# vibration on both triggers
dualsensectl trigger both vibration 3 5 8

# reset triggers
dualsensectl trigger both off

# mic led pulsing
dualsensectl microphone-led pulse

# speaker to internal, volume 50%
dualsensectl speaker internal
dualsensectl volume 128

# monitor for plug/unplug events
dualsensectl monitor add 'echo "connected: $DS_DEV"' remove 'echo "disconnected: $DS_DEV"'

# firmware info
dualsensectl info
```

### all commands

```
power-off                                turn off controller (bt only)
battery                                  get battery level
info                                     get firmware info
lightbar STATE                           enable (on) or disable (off)
lightbar RED GREEN BLUE [BRIGHTNESS]     set color (0-255)
led-brightness NUMBER                    led dimming (0-2)
player-leds NUMBER [instant]             player leds (0-7)
microphone STATE                         mic on/off
microphone-led STATE                     mic led on/off/pulse
microphone-mode STATE                    mic mode: chat/asr/both
microphone-volume VOLUME                 mic volume (0-255)
speaker STATE                            internal/headphone/both
volume VOLUME                            audio volume (0-255)
attenuation RUMBLE TRIGGER               motor attenuation (0-7)
trigger TRIGGER off                      disable trigger effect
trigger TRIGGER feedback POS STRENGTH    resistance at position
trigger TRIGGER weapon START STOP STR    gun trigger feel
trigger TRIGGER bow START STOP STR SNAP  bow draw feel
trigger TRIGGER galloping ...            galloping effect
trigger TRIGGER machine ...              alternating vibration
trigger TRIGGER vibration POS AMP FREQ   vibration at position
monitor [add CMD] [remove CMD]           run commands on connect/disconnect
update FILE                              update firmware
```

## how the port works

the original dualsensectl communicates with the controller entirely through hidapi, which is already cross-platform. all the dualsense protocol logic — trigger effects, led control, audio routing, battery parsing — is pure byte-level hid report manipulation. none of it cares what os you're on.

the only linux-specific code was the `monitor` command, which used libudev to watch for device plug/unplug events. the port replaces this with iokit's `IOHIDManager`, which provides equivalent device matching and callback-based hotplug notifications through a `CFRunLoop`.

other changes:
- `hidapi-hidraw` (linux) → `hidapi` (iokit backend on macos)
- `<threads.h>` `thrd_sleep` → `nanosleep` (macos compatibility)
- silenced a harmless serial number warning on usb (macos iokit doesn't always expose it)
- added `Makefile.macos` as a simple one-command build alternative to meson

total diff: ~165 lines added, ~14 removed. all behind `#ifdef __APPLE__`.

## vs dualsensem

[dualsensem](https://apps.apple.com/us/app/dualsensem/id1598693570?mt=12) is a $3.99 mac app that does similar things with a gui. this is the free, open-source, cli alternative. use whichever you prefer.

## credit

- [nowrep/dualsensectl](https://github.com/nowrep/dualsensectl) — the original linux tool this is ported from
- [nondebug/dualsense](https://github.com/nondebug/dualsense) — dualsense hid protocol documentation
- [controllers.fandom.com](https://controllers.fandom.com/wiki/Sony_DualSense/Data_Structures) — data structure reference

## license

gnu gplv3
