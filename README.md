# NeuroTransient

A transient shaper (VST3): raises or lowers the **attack** and the **sustain** separately. Free, non-commercial, part of the Neuro plugin family.

![NeuroTransient](NeuroTransient-screenshot.png)

## Features

- Two envelope detectors (fast and slow) compare the signal in decibels, so the plugin does not depend on the level and has no threshold.
- **ATTACK** and **SUSTAIN** -12 to +12 dB, **SENSITIVITY**, **MIX** (mixed in the gain, no phase problems) and **OUTPUT**.
- **1 BAND / 3 BANDS:** separate attack and sustain for low, mid and high (Linkwitz-Riley 4th order, adjustable crossovers).
- **CLIP GUARD:** a soft safety clipper at the very end, not a lookahead limiter.
- 1 ms lookahead, reported to the host. Below -75 dBFS nothing is touched, so SUSTAIN does not raise the noise.
- Level and gain-change displays. Resizable window. There is also a small hidden surprise.

## Download

Get the latest build from the [Releases](../../releases) page: `NeuroTransient-VST3-win64-v0.1.0.zip`.
Unzip it and copy `NeuroTransient.vst3` to `C:\Program Files\Common Files\VST3\` (administrator rights needed), then rescan plugins in your DAW.

## Status

- Windows 64-bit, VST3 only. Version 0.1.0 is an early release.
- Native AAX for Pro Tools is not available yet (it needs Avid developer signing).
- The source code is not published.

## License

Free to use for personal and professional audio work, with no warranty. See [LICENSE.txt](LICENSE.txt). Built with JUCE and the VST3 SDK.
