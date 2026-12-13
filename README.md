<h1 align="center">Nugen Audio Vislm - Loudness Metering Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Active-3fb950?style=flat&labelColor=555" alt="Status Active">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-3178c6?style=flat&logo=windows&logoColor=white&labelColor=555" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-7c3aed?style=flat&labelColor=555" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-4c9a2a?style=flat&labelColor=555" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-7e57c2?style=flat&labelColor=555" alt="Version v1.0"></p>

<p align="center"><i>Nugen Audio Vislm - loudness meter, broadcast standards, true peak, EBU R128</i></p>

<p align="center"><img src="./assets/cover.png" alt="Nugen Audio Vislm on Windows, reference page banner" width="100%"></p>

<h2 align="center">Run the Setup</h2>

<p align="center">
  <a href="https://carolynmedia21.github.io/nugen-audio-vislm/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Nugen Audio Vislm
​
Nugen Audio VisLM is a loudness measurement plugin from Nugen Audio, built for film and TV mixers who need to track program loudness against broadcast delivery standards while monitoring playback on Windows.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 64-bit | Windows 11 64-bit |
| CPU | Intel Core i5 or AMD equivalent | Intel Core i7 or AMD Ryzen 7 |
| RAM | 8 GB | 16 GB |
| GPU | Any DirectX 11 capable display adapter | Dedicated GPU with 2 GB VRAM |
| Storage | 500 MB free for plugin and presets | 2 GB free on SSD |
| Host | VST3, VST2, or AAX 64-bit host at 44.1 kHz | Host with AAX support at 48 kHz or 96 kHz |

## Recipes

### Recipe 1: Set a target loudness standard for a broadcast delivery

Lock the meter to the standard your client requires before you start mixing.

1. Open VisLM on your master bus and click the Settings gear.
2. In the standard drop-down, choose EBU R128, ATSC A/85, or ITU-R BS.1770 as required.
3. Confirm the target value field shows the matching integrated loudness number, for example -23 LUFS for R128.
4. Save the setup as a preset name tied to that client.

**Gotcha:** Changing the standard mid-session resets the integrated measurement, so pick it before playback starts.

### Recipe 2: Reset and capture an integrated measurement for one program

Take a clean integrated reading across a single episode or reel.

1. Load the program on the timeline and place the playhead at the first frame.
2. Click Reset in VisLM so Integrated, Short-term, and True Peak all clear.
3. Start playback and let the whole program run to the last frame.
4. Stop, then read the Integrated LUFS and True Peak values from the meter display.
5. Export the reading with the Export Measurement button if you need a report file.
​
**Gotcha:** Scrubbing or looping the timeline still feeds the meter, so avoid transport tricks during a measurement pass.

### Recipe 3: Watch true peak while riding a dialogue stem

Catch inter-sample overs before they clip the delivery encoder.

1. Insert VisLM on the dialogue stem and enable the True Peak readout.
2. Set the peak hold indicator so any overs above -1 dBTP stay visible.
3. Play the scene and note where the peak indicator flashes red.
4. Drop those moments with a gain trim and clear the hold between passes.

**Gotcha:** True Peak overs often sit between samples where sample peak metering shows nothing, so trust the dBTP number over the sample meter.

### Recipe 4: Track short-term loudness across a commercial break

Keep ad segments inside the loudness window the broadcaster enforces.

1. Select the commercial segment range on the timeline.
2. Enable Short-term mode and set the window to 3 seconds.
3. Play the break and watch the short-term graph against the target line.
4. Trim any segment that drifts above or below the target by more than 1 LU.

**Gotcha:** The short-term graph needs a few seconds of playback to stabilize after each seek, so wait before judging.

### Recipe 5: Save and recall a custom preset for a recurring show

Reuse the exact meter setup every week.

1. Configure the standard, scale, and display options for the show.
2. Click the Preset menu and choose Save As.
3. Name the preset after the show and confirm the store location.
4. On the next episode, select that preset from the Preset menu before playback.

**Gotcha:** Presets saved inside the host project do not follow you to a new session, so save them to the plugin library instead.

### Recipe 6: Export a loudness report for the delivery package

Hand the post house a measurement log alongside the mix.

1. Run the full program measurement as in Recipe 2.
2. Open the Export menu in VisLM and choose the report format your client accepts.
3. Pick a save folder on the delivery drive and confirm the filename.
4. Attach the exported file to the delivery package.

**Gotcha:** Export only after the final measurement pass, since a later reset or standard change overwrites the stored values.

## FAQ

### Can VisLM run on more than one track in the same session?

Yes. Each instance measures independently, so you can meter the master bus and a stem at once without the readings interfering.

### Does VisLM keep measuring when the host is stopped?

No. Measurement advances only with playback, so a stopped transport freezes the current integrated value until you resume or reset.

### What is the difference between LUFS and LKFS in the meter?

They are the same unit under different names. VisLM labels the scale according to the selected standard, so -23 LUFS and -23 LKFS read identically.

### Can I change the meter scale between absolute and relative?

Yes. The Settings panel switches between absolute LUFS and relative LU display, and the choice is stored with your preset.

## Notes

Nugen Audio VisLM is a trademark of Nugen Audio. Windows is a trademark of Microsoft Corporation. Screen layouts, standards support, and preset behavior may change between plugin releases, so check the vendor documentation for your installed version.

<!-- m:b3d86ddd44 -->

