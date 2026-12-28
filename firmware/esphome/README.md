# Esparagus Echo - ESPHome configurations

ESPHome configurations for the Esparagus Echo boards. There is a folder per board revision, and a config per use case inside it. Shared functionality lives in [packages](packages) and is pulled in by each config, so a board folder only declares its own pinout and picks the packages it needs.

## Table of Contents

- [Which folder do I need](#which-folder-do-i-need)
- [Which config do I need](#which-config-do-i-need)
- [Duplex experiment: player and source on one board](#duplex-experiment-player-and-source-on-one-board)
- [Packages](#packages)
- [24-bit playback](#24-bit-playback)
- [Pairing with Music Assistant](#pairing-with-music-assistant)
- [Building and flashing](#building-and-flashing)
- [Secrets](#secrets)

## Which folder do I need

| Folder | Board | Status |
| --- | --- | --- |
| [echo-solo-c](echo-solo-c) | Esparagus Solo C1, the IKEA KALLSUP replacement PCB | Current |
| [echo-solo-b](echo-solo-b) | Esparagus Solo rev B, the boxed device | Current |
| [echo-duo-b](echo-duo-b) | Esparagus Duo rev B | Current |
| [echo-duo-a](echo-duo-a) | Esparagus Duo rev A | Prototype |

Solo C1 is a drop-in replacement for the board inside an IKEA KALLSUP Bluetooth speaker, so it reuses the speaker's battery, driver, LED position and buttons. Compared to rev B it adds battery and power sensing plus the action button, and moves the RGB LED to GPIO10. See the [pinout tables](../../README.md#boards-pinout) in the top-level README.

## Which config do I need

| Config | What it does |
| --- | --- |
| `*-sendspin.yaml` | Media player over the Sendspin protocol, for synchronised multi-room audio with Music Assistant |
| `*-voice-assist-sendspin.yaml` | Wake word plus voice pipeline on top of the Sendspin player, ducking the music while the assistant speaks |
| `*-voice-assist.yaml` | Wake word plus voice pipeline on top of the plain Home Assistant media player |
| `*-media-player.yaml` | Plain Home Assistant media player |
| `*-snapclient.yaml` | Snapcast client |
| `*-snapclient-with-dsp.yaml` | Snapcast client with DSP controls |
| `*-sendspin-duplex.yaml` | ⚠️ **Experimental/debug.** Sendspin player *and* Sendspin source on one hub: the usual playback, plus the onboard microphone streamed into Music Assistant as an input |

Not every revision has every config. Rev C ships `sendspin`, `voice-assist-sendspin` and `snapclient`, plus the experimental `sendspin-duplex`.

## Duplex experiment: player and source on one board

Every Echo has both a DAC and a microphone on it, which makes it a place to
answer two open questions: how the onboard mic sounds as a Sendspin *source*,
and whether a single ESP32-S3 has the CPU, PSRAM and WiFi headroom to stream
audio both ways at once. `echo-solo-c/echo-solo-c-idf-sendspin-duplex.yaml` is
that test bench, not a product configuration.

It takes the player side unchanged from `echo-solo-c-idf-sendspin.yaml` (the
`audio.yaml` + `sendspin.yaml` + button and DAC-enable addon stack) and adds a
second I2S bus for the microphone plus a `source:` block on the same `sendspin:`
hub. Music Assistant then sees one device it can both play to and pull from.
The capture side is inlined in the config rather than packaged, so the
experiment cannot break the shipping configs — and because `microphone.yaml` is
pinned to the 16 kHz voice-assistant rate, which the source role cannot use.

Extra entities beyond the usual Sendspin player set:

| Entity | What it does |
| --- | --- |
| **Mic Source Streaming** (binary sensor) | On while the server is actually pulling audio from the mic. Read from the hub, so it stays right across reconnects. |
| **Mic Signal** (switch) | The source's "something is playing here" hint to the server. Starts on; turn it off to see how the server handles a source going quiet. |
| **Mic Mute** (switch) | Mutes the mic in the driver while the stream keeps running — separates a dead capture path from a mic that hears nothing, and breaks a feedback loop without ending the test. |

Notes for whoever runs it:

- **Don't route the mic to this board's own player.** The speaker feeds straight
  back into the mic, and in an enclosure this small the coupling is far worse
  than on a larger board. Send the mic to a *different* player (or a group that
  excludes this one) and play music to this board from elsewhere — which is also
  what makes it a genuine duplex test rather than a loopback.
- **Node name is `echo-solo-duplex`**, not `echo-solo`, so the experiment can run
  next to a production board without colliding in mDNS or Home Assistant. The
  model reported to the server is still `Esparagus-Echo-Solo`.
- **Watch the diagnostics** while both directions run: Loop Time, Heap Free,
  Heap Max Block, Free PSRAM and CPU Temperature. They ship
  `disabled_by_default`, so enable them on the device page — no reflash needed.
  Battery Voltage and Battery Level are worth watching too: duplex streaming is
  the heaviest load this board can run, so it doubles as a worst-case runtime
  test.
- **Knobs in `substitutions:`** if it runs out of road: `source_bits_per_sample`
  and `source_gain_factor` (a MEMS mic is quiet once converted down to 16 bits;
  it starts at 64, carried over from the ICS-43432 on Louder-ESP32-Pro and
  untuned on this mic, so back it off if the mic clips on normal room noise).
  `mic_sample_rate` is 48000 and should not drop to the voice rate to save CPU —
  the onboard ICS-43434 needs a 64 × fs bit clock and is specified from 23 kHz
  to 51.6 kHz, so 32000 is the lowest sane step. The WiFi and TCP buffer sizes
  in `sdkconfig_options` are the next thing to look at if capture stutters while
  playback runs.
- **Static instead of audio** means the wrong half of the I2S frame is being
  read: the ICS-43434 drives only the half its L/R strap selects and tri-states
  the data line for the other, so a floating line arrives as noise. Flip
  `i2s_mic_channel` between `right` (current, and what the rev-C BOM straps) and
  `left`. `Mic Mute` silencing the static is not evidence against this — muting
  happens in the driver, after the read.
- **`use_apll: true` is kept** from `microphone.yaml`, since the playback bus does
  not use the APLL and there is one to share. It is the first thing to turn off
  if the two buses interfere.
- **Requires ESPHome 2026.11.0 or later** for the source role. Until that release
  ships, build against the ESPHome `beta` channel.

Louder-ESP32-Pro has the same experiment in
[its own repository](https://github.com/sonocotta/esp32-audio-dock/blob/main/firmware/esphome/10-louder-esp32-pro/louder-esp32-s3-pro-idf-sendspin-duplex.yaml),
which is where this config came from.

## Packages

The packages are shared between revisions and between this repository and [esparagus-media-center](https://github.com/sonocotta/esparagus-media-center). Each config lists the ones it needs by URL, so a build pulls them from `main` rather than from your working copy. Each config also carries a commented block of local `!include` lines, which is how to test a package change before pushing it.

Audio and voice:

| Package | Purpose |
| --- | --- |
| `audio.yaml` | I2S audio output, speaker and mixer |
| `microphone.yaml`, `microphone-i2s.yaml` | I2S microphone |
| `sendspin.yaml` | Sendspin media player |
| `media-player.yaml` | Home Assistant media player |
| `voice-assist.yaml`, `voice-assist-sendspin.yaml` | Wake word, voice pipeline and LED feedback |

Solo C1 hardware:

| Package | Purpose |
| --- | --- |
| `battery.yaml` | Battery voltage and level, external power and charging status |
| `voice-assist-addon-button.yaml` | Action button on the voice assistant configs |
| `sendspin-addon-button.yaml` | Action button on the media-only configs |

The two button packages are mutually exclusive, since both define the button, the event entity and the `Disable physical controls` switch. Use the voice assistant one wherever a pipeline exists.

The gestures are ordinary `on_multi_click` entries, so a board config can add one of its own with `!extend` on `center_button`. Lists merge by appending, so a new gesture is added to the shipped four rather than replacing them; pick timings that do not overlap.

The `*-addon-*` packages extend a base package rather than standing on their own, so each one needs its base package in the same config.

## 24-bit playback

Sendspin plays 16-bit audio by default. To play 24-bit, set this in the device config's `substitutions:`:

```yaml
substitutions:
  audio_bits_per_sample: "24"
```

That runs the Sendspin decoder, the media resampler and the mixer at 24 bits, and sends the audio to the DAC in 32-bit I2S slots. Announcements and TTS stay 16-bit; the mixer converts them. Set `"16"` to go back.

Before switching a board, keep in mind:

- **TAS5805M / TAS5825M**: read 32-bit slots without any driver change. Tested on the TAS5825M (Louder Esparagus Plus S3).
- **PCM5122**: the `dac-pcm5122` packages switch the DAC's word length along with the setting. A config that sets up its own PCM5122 has to set `bits_per_sample: 32bit` on it, or the DAC keeps only the top 16 bits.
- **MA12070P**: already runs 32-bit slots; only the mixer and decoder change.
- **MAX98357A** and other DACs without a driver detect the slot width themselves, but gain little from 24-bit.
- **Classic ESP32 (no S3)**: 24-bit costs more CPU and internal RAM. Test it on the board before relying on it.

## Pairing with Music Assistant

Music Assistant 2.11 and newer can *pair* with a Sendspin player, so the player trusts that server from then on. The Sendspin configs support this with a 6-digit pairing code that the device shows in Home Assistant.

**Pairing is optional.** The configs keep unpaired (guest) access on, so Music Assistant can still play on the device without pairing, just as before. You only need the code if you want to pair the player instead of using it as a guest.

To pair a player:

1. Install the current config on the device again, so it gets the new **Sendspin Pairing Code** sensor. The configs pull their packages from GitHub, and ESPHome caches them for up to a day, so on an existing install the sensor can take that long to appear.
2. Start pairing the player in Music Assistant. When it asks for a pairing code, open the device in Home Assistant (Settings → Devices & services → ESPHome) and read the **Sendspin Pairing Code** sensor.
3. Enter the 6-digit code in Music Assistant. The sensor clears once pairing is done.

The sensor is empty whenever no pairing is in progress. After 20 wrong codes in a row the device stops accepting new attempts; restart it to try again.

Without Home Assistant there is currently no way to read the code: it isn't logged, and these configs don't show it on a display yet. In that case keep using the player unpaired.

## Building and flashing

Over USB, with the device connected:

```sh
esphome run echo-solo-c/echo-solo-c-idf-voice-assist-sendspin.yaml
```

Over the network, once the device is on WiFi:

```sh
esphome run --device <name>.local echo-solo-c/echo-solo-c-idf-voice-assist-sendspin.yaml
```

A first flash on a factory-fresh board needs the manual download-mode dance described in the [top-level README](../../README.md#esphome---initial-flashing): hold FLASH, tap RESET, release FLASH.

To watch the logs without flashing, `esphome logs <config>`. Note that the log stream only carries what happens while you are attached, so reset the board if you want to see its boot.

## Secrets

Each board folder expects a `secrets.yaml` next to the configs. The usual arrangement is a symlink to a single `secrets.yaml` at this level, which is how `echo-solo-c` and `echo-duo-b` are set up. That file is not in the repository, and it needs three keys:

```yaml
esphome_wifi_ssid: "..."
esphome_wifi_password: "..."
esphome_ota_password: "..."
```
