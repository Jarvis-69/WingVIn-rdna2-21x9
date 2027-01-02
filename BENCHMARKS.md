# Benchmarks

Radeon RX 6900 XT, Ryzen 9 5900X, 32 GB, Windows 11, 3440x1440, HDR10, FSR 4 upscaling, 2x frame generation. "Rendered" leaves out generated frames. The tests below use different routes and settings, so compare figures only within one table. The runs of 1 January 2027 (all of 0.1.22, and the second one of 0.1.21) use the settings this fork had up to `v0.1.22-r3`: 3440x1440, HDR and motion blur at 0.5. The runs of 2 January 2027 (r6 and r5) had HDR on and no motion blur. HDR off, as published since r4, has not been benchmarked, nor has any 16:9 screen. The earlier runs had `display.fsr_sharpness` at 0.0 and `display.hdr_peak` at 400.

## Release r6 against the original 0.1.23

2 January 2027, the program of r6, the original 0.1.23 program and that of r5, all with the same settings and HDR on, Quality, XeSS. Each had one run to warm up, which is not counted.

**30 seconds through the city**, mods off (WingVIn switches them off for this benchmark). Order: r5, original, r6, r6, original, r5.

| | Rendered FPS | Rendered, 1% low | Frames over 30 ms, of about 1,370 | Most card memory kept for ray tracing |
|---|---|---|---|---|
| Original 0.1.23 | 46.0, 46.2 | 35.4, 35.3 | 1, 1 | 624, 672 MB |
| **r6** | **45.6, 45.7** | **34.7, 35.3** | **3, 0** | **464, 464 MB** |
| r5 (0.1.22) | 45.4, 45.1 | 29.8, 30.0 | 28, 20 | 688, 720 MB |

**The camera turns once at two places in the city**, at noon, without travelling: about 1,000 frames a run. Do not compare these figures with the table above.

| | Rendered FPS | Rendered, 1% low | Frames over 30 ms | Most card memory kept for ray tracing | Most card memory in use, all programs |
|---|---|---|---|---|---|
| Original 0.1.23, mod off | 46.3, 46.4 | 36.5, 37.0 | 0, 0 | 752, 752 MB | 15,039, 15,117 MB |
| **r6, mod off (as published)** | **46.2, 46.5** | **35.8, 36.3** | **1, 0** | **512, 512 MB** | **15,286, 15,237 MB** |
| Original 0.1.23, mod on | 44.9, 43.5 | 35.8, 34.7 | 0, 0 | 864, 880 MB | 15,295, 15,336 MB |
| r6, mod on | 44.5, 44.8 | 35.5, 35.2 | 0, 0 | 624, 624 MB | 15,402, 15,519 MB |

- **r6 is not faster than the original 0.1.23.** It costs about 1% on the route, and nothing that shows when the camera only turns.
- **The far fewer slow frames since r5 come from WingVIn 0.1.23 itself.** The original has them too.
- **Ray tracing takes 25 to 32% less card memory.** That did not change the frame rate here.
- **The card is almost full**: 15.0 to 15.5 GB of 16.3 in use at 3440x1440, with either program.
- **The mod costs about 4%**, with its finer models at 2x and real buildings at 1.5x, which is more than its own defaults. Two equal runs differ by 0.1 to 0.7%, and once by 3.1%.

**The picture**, compared on still views of a street, a beach and a road, and on two taken while the camera turned:

- **Sharper far away.** Buildings on the horizon have clear edges instead of being blurred by the haze, distant fronts in the street show 9 to 15% more fine detail, and power lines stay whole while the camera turns, where the original breaks them into dashes.
- **Near by there is no difference**, and over the whole picture the median gain is only 0 to 3%.
- **Power lines are a little paler** than in the original.
- **The mod hardly shows** on these views: one thing, a metal hut, was clearly more detailed. What it does for aiming, moving shadows and tree transitions was not tested here.
- No halo and no missing texture was seen. Flicker cannot be judged on still pictures.

## Release r5 against the original program

2 January 2027, the program of r5 and the original 0.1.22 program, both with the settings of r5 and HDR on, Quality, XeSS. Each program had one run to warm up, which is not counted, then the order was original, r5, r5, original. WingVIn switches mods off for both benchmarks.

| | Original 0.1.22 | r5 |
|---|---|---|
| **Rush hour**, rendered FPS | 46.5, 46.6 | 45.6, 45.9 |
| Rendered, 1% low | 33.5, 34.3 | 32.2, 31.7 |
| Frames over 30 ms, of about 6,900 | 22, 14 | 43, 38 |
| Longest frame | 41, 36 ms | 37, 55 ms |
| Most card memory used | 12,361, 12,411 MB | 12,580, 12,697 MB |
| **30 seconds through the city**, rendered FPS | 44.9, 45.0 | 44.8, 44.5 |
| Rendered, 1% low | 30.6, 30.2 | 29.8, 27.4 |
| Frames over 30 ms, of about 1,340 | 18, 18 | 28, 52 |
| Most card memory used | 12,268, 12,229 MB | 12,356, 12,386 MB |

- **r5 costs 1.7% of the frame rate in Rush hour and 0.7% on the short route.** Its 1% low is about 6% lower in both, and it has about twice as many slow frames.
- The settings are the same on both sides, so this is the cost of the program alone. What the settings of r5 cost is in the next section.
- One more Rush hour run of the original is left out: the car hit another one after 116 seconds, which ends the route. The second figure of the original comes from a repeat of it.
- No crash and no freeze in these eleven runs.

## Release r5 against r4

2 January 2027, the camera route the launcher tunes with (30 seconds through the city by day), Quality, XeSS. Two runs of each: first the rows r4, trees at 2 and program only, then the same backwards; after that the last row, r5 twice, and the last row again. WingVIn switches mods off for this benchmark.

| | Rendered FPS | Rendered, 1% low | Frames over 30 ms, of about 1,300 | Most card memory used |
|---|---|---|---|---|
| r4 | 45.3, 45.1 | 30.5, 29.5 | 29, 26 | 12,101, 12,156 MB |
| **r5** | **44.7, 44.0** | **29.5, 28.3** | **25, 47** | **12,272, 12,315 MB** |
| The program of r5 with the settings of r4 | 44.6, 44.4 | 29.7, 29.9 | 33, 35 | 12,547, 12,548 MB |
| r5 with `tree_lod_distance = 2` | 43.2, 43.6 | 26.5, 24.3 | 101, 88 | 12,222, 12,290 MB |
| r5 with `tree_lod_distance = 2` and `imposter_quality = "medium"` | 43.6, 43.3 | 26.4, 25.0 | 71, 111 | 12,551, 12,553 MB |

- **r5 costs about 2% of the frame rate** on this route. Its slow frames stay close to those of r4: the two runs of r5 differ more from each other than from r4.
- The program itself costs about 1.5%, with slow frames about as rare as in r4.
- With the trees kept twice as far out, it costs about 4% and has about three times as many slow frames. That is why they are left as in the original. The sharper flat pictures cost nothing that shows here.
- The mod's finer models come on top: about 0.5% as published, 1.8% at 2x. These were measured on still views, with the mod on.

## Versions and settings
`benchmark --allow-fg` (Rush hour), one run for each figure. WingVIn switches mods off for this benchmark.

| WingVIn | Upscaling quality | Frame generation | Rendered FPS | Rendered, 1% low | Shown FPS |
|---|---|---|---|---|---|
| **0.1.22 with the four fixes (this fork, r2)** | **Quality (2288x960)** | **XeSS** | **46.5, 45.7** | **34.3, 33.6** | **93.1, 91.4** |
| 0.1.22, original program | Quality (2288x960) | XeSS | 46.5, 46.5, 46.2, 45.6 | 33.2, 33.5, 33.8, 32.4 | 93.0, 93.0, 92.5, 91.3 |
| 0.1.21 with the four fixes | Quality (2288x960) | XeSS | 46.1, 45.4 | 30.2, 29.7 | 92.2, 90.8 |
| 0.1.17 | Quality (2288x960) | XeSS | 45.9 | 29.4 | 91.8 |
| 0.1.17 | Quality (2288x960) | FSR | 47.4 | not measured | 94.9 |
| 0.1.16 | Ultra Quality (2640x1104) | XeSS | 41.6 | 30.1 | 83.3 |
| 0.1.16 | Ultra Quality (2640x1104) | FSR | 42.5 | not measured | 84.9 |

- The runs with the four fixes were made with the program of `v0.1.22-r2`. For r5 in Rush hour, see [Release r5 against the original program](#release-r5-against-the-original-program).
- r2 is level with the original 0.1.22: the four fixes cost nothing, and bring no gain in this benchmark. It is started without the launcher, so it does not show what the snow costs.
- It renders about as many frames as 0.1.21 and 0.1.17, and is steadier: the 1% low is about 13% higher than in 0.1.21 with the four fixes.
- The fourth run of the original program came right after a freeze of 5 seconds, see [Stability](#stability).
- WingVIn with its original default settings has not been benchmarked.
- Quality is about 10% faster than Ultra Quality with XeSS. The WingVIn version changed too, so part of that may come from 0.1.17.
- FSR frame generation is 2 to 3% faster than XeSS. Image quality was not compared.
- Avoid Native AA on a 16 GB card at this resolution: with 0.1.17 it ran out of video memory, froze for 11 seconds, and stayed slow until the game was restarted.

## The launcher's snow

This is about 0.1.22. WingVIn 0.1.23 stops the snow by itself while the title runs.

The launcher of WingVIn 0.1.22 has a Christmas theme with falling snow, on by default. The original keeps drawing it behind the running title. Measured on 1 January 2027 on the camera route the launcher tunes with (30 seconds through the city by day), Quality, XeSS:

| | Snow behind the title (1 run) | Without it (3 runs) |
|---|---|---|
| Rendered FPS | 42.5 | **44.8, 45.0, 45.1** |
| Rendered, 1% low | 28.1 | **29.9, 31.5, 30.9** |
| Frames over 30 ms | 51 | **29, 14, 20** |
| What the launcher itself uses | 3.7% of the card, 95% of one processor core | no launcher open |

Since `v0.1.22-r3`, a title started with Play leaves the launcher at 0% of the card and 1% of one core. The snow comes back when the title closes.

With the original program, switch the snow off in Settings, Appearance, for the same effect.

## On the screen, and card memory

From the same runs. The waits are measured at the screen, generated frames included.

| | 0.1.22 with the four fixes (this fork, r2) | 0.1.22, original program | 0.1.21 with the four fixes |
|---|---|---|---|
| Longest wait for a new picture in 5 seconds, median | **15.7, 16.3 ms** | 16.1, 16.5, 16.1, 16.6 ms | 23.4, 24.9 ms |
| Longest wait of the whole run | 27, 33 ms | 40, 34, 30, 32 ms | 51, 63 ms |
| Most card memory used | 12,443, 12,432 MB | 12,871, 12,427, 12,459, 12,436 MB | 13,385, 13,336 MB |

## How the program is built

The first 0.1.22 release of this fork had the original program, without the fixes: every program built here had lower 1% lows than the original, even from the unchanged source. The way it was built was the cause. The original seems to be built with a profile recorded in the title (PGO), which the project's own `build-windows.ps1` does not do. Since `v0.1.22-r2` the program is built with such a profile, and the difference is gone. r5 still uses the profile of `v0.1.22-r2`. The compiler dropped it for 834 functions that changed since, but with the settings of r4 its 1% low is level with r4 (29.7 and 29.9 against 30.5 and 29.5), so it was not recorded again. For r6 the profile was recorded again, on 0.1.23.

Same PC, settings and benchmark, all on 1 January 2027:

| Program | Runs | Rendered FPS | Rendered, 1% low | Frames over 30 ms |
|---|---|---|---|---|
| **Built here with a profile, the four fixes (this fork, r2)** | 2 | 45.7 and 46.5 | **33.6 and 34.3** | **18 and 25** |
| Original 0.1.22 | 4 | 45.6 to 46.5 | 32.4 to 33.8 | 20 to 39 |
| Built here without a profile, source unchanged | 1 | 46.3 | 31.3 | 51 |
| Built here without a profile, all or some of the changes | 5 | 45.4 to 46.4 | 29.7 to 31.4 | 46 to 87 |

- Three runs that were cut short are left out.
- The first run of this fork's program used an earlier build of the same source and profile. The released file differs only in the folder names of the build PC, which were taken out.
- The program in v0.1.21 of this fork was built without a profile, so it probably had the same weakness. The original 0.1.21 was never measured.

## Textures for the size shown

`run --bench aim` (52 aims at seven places), WingVIn 0.1.21 with the four fixes, mod 1.1.0, Quality, XeSS. Two runs each, in the order off, on, on, off. The mod's other three fixes are on in all four.

| | Switched off | Switched on |
|---|---|---|
| Rendered FPS while aiming | 48.8 and 48.7 | 48.4 and 48.7 |
| 1% low | 35.0 and 34.8 | 33.6 and 34.2 |
| Most card memory used by the program | 12,832 and 12,864 MB | 12,744 and 12,775 MB |

It costs about 0.4%, less than the difference between two equal runs. Small writing and worn surfaces are sharper in places; the rest of the picture hardly changes. Sharpness was compared on two still views only, not in motion.

## Smooth aiming

`run --bench aim`, WingVIn 0.1.17, mod 1.0.0, Ultra Quality, XeSS. Same settings on both sides; only the mod changes.

| | Original, no mod | With the mod |
|---|---|---|
| Rendered FPS, average | 44.2 (3 runs) | **44.8** (4 runs) |
| Frames slower than 33 ms | 15 of 3,469 | **2 of 3,500** |
| Slowest frame | 92 ms | **36 ms** |

The gain is in stutter when taking aim, not in average speed. Slow frames were counted on one run without the mod and two with it (2 of 3,500 and 2 of 3,515). With the mod but its aiming fix switched off, there were 10 of 3,502. The effect on shadows and trees has not been measured.

## Stability

**r6 has not been played by hand yet.** On 2 January 2027 its program had only automatic runs of a minute or two: the two tests of [r6 against the original](#release-r6-against-the-original-0123), their warm-ups and a few still views. No crash, and Windows noted nothing about the card. There was one pause, of about nine seconds: on the first start of a fresh copy with the preparation of shaders switched off for the test (`--precompile off`), while the program made more than 1,600 of them at once. With the normal preparation the same test ran without it, so let the first start finish preparing them. Long sessions, the night and other cards have not been tried.

**Open question: a hang of the card during development.** A test that ran without the title compacted very large ray tracing structures on a separate compute queue, and hung the RX 6900 XT. The cause is not known. The released program compacts them only on the queue that also draws the pictures, where the same test passes, and not at all while separate compute queues are in use, as with FSR frame generation. To switch it off altogether, set `gpu.rt_compact_loaded = false` under `[dev]` in `config.toml`.

Earlier releases:

Four automatic runs of `v0.1.22-r2`, without a crash: three of Rush hour, one of them cut short by the freeze below, and one of 52 aims with the mod, whose four fixes were all in place. The program of r3 and r4 had two runs of the short route and two starts into the title, without a crash or a freeze.

The program of r5 had eleven runs of the short route and two of Rush hour on 2 January 2027, and a session of 10 minutes played by hand, on foot and by car through the city, with the trees at 2. No crash and no freeze; after loading, the longest frame of that session took 42 ms. Longer sessions, the night and other cards have not been tried.

**Known: freezes of about 5 seconds.** WingVIn 0.1.22 can stand still for about 5 seconds and then go on, with the original program as well. It happened in 2 of 19 automatic runs here, once with each program, 40 seconds after the start. The driver turns down a block of 16 MB although 2 GB of card memory is free, and the program waits before it takes another place. Players with RX 9000 and RX 7000 cards have reported such freezes to WingVIn (issue 15), some of them longer. WingVIn 0.1.23 lists several fixed freezes, and none happened in the runs of r6, which are too few to say that this one is gone.
