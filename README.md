# WingVIn-rdna2

> **This is an unofficial fork of [WingVIn](https://radicle.network/nodes/seed.radicle.garden/rad:z3LpR11DDTA6XyYrPfBAXGt4DGCho), not the original project.**
> All credit for the program goes to the WingVIn and [PengVIn](https://radicle.network/nodes/seed.radicle.garden/rad:z2K8fticzSEZb5PF9YDFk2GHY3V3b) authors, who do not make or support this fork.

WingVIn 0.1.23 for Radeon RX 6000 (RDNA 2) cards, with **a sharper picture far away** and **less card memory for ray tracing**. Tested on an RX 6900 XT at 3440x1440 only.

## This fork against the original

| | Original WingVIn 0.1.23 | This fork, r6 |
|---|---|---|
| **Far away** | Blurred by haze; distant ground, roads, walls and lawns are soft | **Clear edges; distant fronts show 9 to 15% more fine detail** |
| **Power lines** | Break into dashes while the camera turns | **Stay whole**, but look a little paler |
| **Card memory for ray tracing** | 624 to 752 MB | **464 to 512 MB**, 25 to 32% less |
| **Textures** | Loaded for the smaller picture the upscaler starts from | Asked for from farther off while the card has room; not confirmed to the eye |
| **Fixes from PengVIn** | Not included | **Four**: card memory given back, steadier slow frames, real frames sent sooner, frame generation that comes back after a pause |
| **Mod "Aim, shadows and trees"** | Not included | Included, [switched off](#the-mod) |
| **Frame rate** | 46.0, 46.2 FPS | 45.6, 45.7 FPS, [about 1% lower](#performance) |

Near by, the picture is the same. How each change works, its source and its switch: [engine-source](engine-source).

**The settings differ too**, in `config.toml`:

| | Original | This fork |
|---|---|---|
| FSR sharpness | 0.2 | **0.7** |
| Flat pictures of far trees and buildings | Medium | **Ultra** |
| Heat haze | On | **Off** |
| Motion blur | On | **Off** |
| Lighter shaders for RDNA 2 | Some of them | **All of them** |

It also comes set to FSR 4 Quality, XeSS 2x frame generation and at most 120 rendered FPS. The picture follows your screen: for a fixed size, add `output = "1920x1080"` under `[display]`. For an HDR screen, set `hdr = true` there.

## Install

1. Download this repository, then put `WingVIn.exe` from the [latest release](../../releases/latest) in the same folder.
2. In `config.toml`, set `game` to the folder of your own dump of the title. Nothing of the title is provided here.
3. Start `WingVIn.exe`. The first start prepares all shaders and takes a few minutes.

**To update**, replace everything except `saves` and `config.toml`, and take the new `WingVIn.exe` too. **Do not update from the launcher**: it would most likely put the original program back.

[README.txt](README.txt) has WingVIn's own requirements, [KEYBINDS.txt](KEYBINDS.txt) the keys.

## Performance

RX 6900 XT, Ryzen 9 5900X, 3440x1440, FSR 4 Quality, XeSS 2x, HDR on, mods off. Same settings for all, two runs each. Generated frames come on top.

| 30 seconds through the city | Rendered FPS | 1% low | Frames over 30 ms, of about 1,370 |
|---|---|---|---|
| Original 0.1.23 | 46.0, 46.2 | 35.4, 35.3 | 1, 1 |
| **This fork, r6** | **45.6, 45.7** | **34.7, 35.3** | **3, 0** |
| This fork, r5 (0.1.22) | 45.4, 45.1 | 29.8, 30.0 | 28, 20 |

- **This fork is not faster than the original**: what it brings is the picture. The far fewer slow frames since r5 come from WingVIn 0.1.23 itself.
- **The card's 16 GB are almost full** at 3440x1440, up to 15.5 GB in use, with the original program as well.

All measurements are in [BENCHMARKS.md](BENCHMARKS.md).

**Not played by hand yet.** r6 has only had automatic runs of a minute or two, without a crash. One question is open about the card itself: see [Stability](BENCHMARKS.md#stability). If something goes wrong, try the original WingVIn before you report it to WingVIn, or go back to [release `v0.1.22-r5`](../../releases/tag/v0.1.22-r5).

## The mod

"Aim, shadows and trees" ([details, costs and origins](mods/aim-shadows-trees/README.md), [source](mod-source/aim-shadows-trees)) is off because its finer models cost about 4% of the frame rate at the settings tried, and hardly showed on still pictures. To use it, switch it on in the launcher's Mods page, or write `aim-shadows-trees = true` in `mods\.pengvin\state.toml`.

The files of two mods bundled with the original, Villain Wear and Spotify Radio, are left out of this repository, but `WingVIn.exe` still contains both.

## Contributors

1. [Jarvis-69](https://github.com/Jarvis-69): owner of this fork, settings and play testing
2. Claude (Anthropic): port of the mod and the fixes, sharper picture far away, benchmarks and documentation

## License

GPL-3.0-or-later, like WingVIn: see [LICENSE.txt](LICENSE.txt) and [CREDITS.txt](CREDITS.txt). The program is built from commit `8c886d3b` of the [original source](https://seed.radicle.garden/z3LpR11DDTA6XyYrPfBAXGt4DGCho.git) with the patches in [engine-source](engine-source). The libraries in `deps` keep their own licenses.

This fork is not affiliated with the publisher of the title.
