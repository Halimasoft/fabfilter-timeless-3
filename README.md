<h1 align="center">Fabfilter Timeless 3 - Dual Delay Modulation Plugin on Windows 10/11</h1>

<p align="center"><img src="https://img.shields.io/badge/Status-Working-3fb950?style=flat" alt="Status Working">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1f6feb?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-44cc11?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-7c3aed?style=flat" alt="Version v1.0"></p>

<p align="center"><i>Fabfilter Timeless 3 - dual delay plugin, tape delay emulation, filter modulation, per-tap delay, VST3 Windows</i></p>

<p align="center"><img src="./assets/cover.png" alt="Fabfilter Timeless 3 on Windows, reference page banner" width="100%"></p>
​
<h2 align="center">📀 Download for Windows 10/11</h2>

<p align="center">
  <a href="https://halimasoft.github.io/fabfilter-timeless-3/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## About Fabfilter Timeless 3

Fabfilter Timeless 3 is a dual delay and modulation plugin from FabFilter, built for shaping echoes, filtering feedback paths, and modulating delay taps inside a DAW on Windows. It combines two independent delay engines with per-tap controls, drive, and a modulation matrix.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 (64-bit) | Windows 11 (64-bit) |
| CPU | Dual-core 2.0 GHz | Quad-core 2.5 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| GPU | Display supporting 1024x768 | 1920x1080 or higher |
| Storage | 200 MB free | 500 MB free |
| Host | VST2, VST3, or AAX compliant DAW | VST3 or AAX host with sidechain support |

## Recipes

### Recipe 1: Load Timeless 3 on a send bus

Route a delay effect to a dedicated aux return instead of inserting it on a track.

1. Create a new stereo aux or return track in your DAW.
2. Insert FabFilter Timeless 3 as a VST3 plugin on that return track.
3. Set the return track input to a bus and send your source tracks to it.
4. Set the wet/dry Mix knob to 100% wet so only the delayed signal returns.

**Gotcha:** Leaving Mix at less than 100% on a send bus doubles the dry signal and causes phasing against the source track.

### Recipe 2: Dial in a tape-style delay with drive

Get a saturated, slightly degraded echo from the delay engine.

1. Choose a preset from the Tape category in the preset browser.
2. Open the Drive section and raise the Drive amount to taste.
3. Adjust the Low Cut and High Cut knobs to narrow the feedback bandwidth.
4. Fine-tune the Feedback knob below the self-oscillation point.

**Gotcha:** Drive and Feedback interact, so pushing Drive high on already loud input can clip the feedback loop even at moderate feedback settings.

### Recipe 3: Sync delay taps to host tempo
​
Make echoes land on musical note divisions that follow your project tempo.

1. Set the Sync button on for each delay engine in the top bar.
2. Pick a note division from the Sync menu (for example 1/8 dotted).
3. Repeat for the second delay engine with a contrasting division.
4. Link both engines with the Link button if you want matched timing.

**Gotcha:** Sync follows the host transport, so a stopped transport freezes the delay taps until playback resumes.

### Recipe 4: Modulate a filter cutoff with an LFO

Add movement to the filtered echo by assigning an LFO to a parameter.

1. Open the Modulation section and drag the LFO source onto a target knob.
2. Set the modulation amount in the matrix slot that appears.
3. Adjust the LFO Rate and Shape to control the sweep character.
4. Optionally set LFO sync to host tempo for rhythmic movement.

**Gotcha:** Very high modulation depth on filter cutoff can push the filter into self-oscillation, so lower the amount if the output screams.

### Recipe 5: Edit individual delay taps

Shape a multi-tap pattern by adjusting each tap's level and pan.

1. Switch the delay engine display to Tap view.
2. Click a tap marker and drag vertically to change its level.
3. Drag horizontally to change its pan position across the stereo field.
4. Mute taps you do not need with the per-tap enable toggle.

**Gotcha:** Tap edits are per engine, so changes on engine one do not carry over to engine two unless you copy the setting.

### Recipe 6: Save and recall a custom preset

Store your tweaked delay so you can reuse it in other projects.

1. Click the preset name field at the top of the plugin window.
2. Choose Save As and give the preset a descriptive name.
3. Pick a category folder so it appears in the right browser group.
4. Reload it later from the preset browser under that category.

**Gotcha:** User presets are stored under your Windows user profile, so back them up before reinstalling the plugin.

## FAQ

### Can Timeless 3 run two independent delay lines at once?

Yes. The plugin has two separate delay engines, each with its own taps, filter, and timing, and you can route them in series or parallel.

### Does Timeless 3 support sidechain input for ducking?

Yes, where the host exposes a sidechain, you can feed a key signal into the plugin and use it to modulate parameters.

### What plugin formats does Timeless 3 install on Windows?

The Windows installer places VST2, VST3, and AAX versions, so it works in most 64-bit DAWs that accept those formats.

### Can I sync delay time to a groove other than straight notes?
​
Yes. The Sync menu includes swing and dotted or triplet divisions, allowing grooves that are not plain straight subdivisions.

## Notes

FabFilter and Timeless are trademarks of FabFilter Software Instruments. Windows is a trademark of Microsoft Corporation. This page describes plugin behavior for the Windows release; features and menus are subject to change by the vendor.

<!-- m:bdee566630 -->

