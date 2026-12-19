# THE COLD WAR PIZZA · 33 s

A vertical 9:16 cat comedy short. Two cats share one pizza at the kitchen table — and neither wants to be the first to eat. Bean, the tabby, tells Mochi, the orange-and-white cat, "You first." Mochi asks if he poisoned it. They open the box, slice it, lift a slice — and the first bite is burning hot: both yell "HOT! HOT! HOT!" Mochi has had enough ("Just. Eat. It."), both eat, Bean says "Not bad...", the slice falls, he paws at it, chugs milk and ends up with sauce all over his face. In the end she only pretended the pizza was poisoned: "Scared you. Hmph!"

All images, voices and music are AI-generated or synthesized. The laugh is a real CC0 recording (see below). The end tag reads "a fictional cat comedy".

**▶ Watch online: https://quant202602.github.io/cold-war-pizza-30s/**

## How it works
| Piece | Role |
|---|---|
| `index.html` | Player page (pure HTML/CSS, no frameworks) served by GitHub Pages |
| `poster.jpg` | Poster frame — the new shot n11 (15.90 s): both cats feel the heat, "HOT! HOT! HOT!" |
| [Release asset `cold_war_pizza_master_v9.mp4`](https://github.com/quant202602/cold-war-pizza-30s/releases/latest/download/cold_war_pizza_master_v9.mp4) | 720×1280 H.264/AAC master (32.83 s, 15.28 MB), streamed with HTTP Range requests from GitHub's release CDN |

The video lives as a GitHub **Release asset** instead of inside the repository, so the repo stays tiny while the CDN serves the stream. The page uses `preload="metadata"` and the MP4 has its `moov` atom at the front (`+faststart`), so playback starts quickly and seeking works.

## Spec
| Picture | 720×1280 (9:16), H.264 High yuv420p, 30 fps, 985 frames, 32.833 s, ~3.72 Mbit/s, `+faststart`, 15,277,669 bytes |
| Sound | AAC LC 320 kbit/s, 48 kHz stereo; master I −14.4 LUFS, TP −1.9 dBTP, LRA 5.2 LU (mix wav: I −14.1, TP −1.7) |
| Voice | Synthetic English (Edge TTS) pair: Bean = deadpan man (`en-US-GuyNeural`), Mochi = bright woman (`en-US-AriaNeural`). Six lines, times below |
| Laugh | Real CC0 recording: "Woman laugh" by Kalibrk, Freesound sound 433921 (48 kHz mono, trimmed to 1.66 s). Plays at 27.36 s (s09) and 29.35 s (n4) — only where Mochi laughs on screen |
| Music | Original pure-numpy comedy bed (intro, groove, build, chaos, groove 2, hush, chaos 2, relief, ending) with foley and effects built to picture; no samples |
| Copy | English, burned in (post-only type layer). Title pill `THE COLD WAR PIZZA` on all frames; end tag `a fictional cat comedy` |
| This repo | master v9, `cold_war_pizza_master_v9.mp4` (SHA-256 `bd50d4e92d3c6cde4de011561c7ad54ea7cd89ee8e847601c017093132c01229`) |

## The voices
| Time (s) | Speaker | Spoken line | Shot |
|---|---|---|---|
| 3.93–4.77 | Bean | You first. | s03 |
| 5.53–7.20 | Mochi | What? Afraid I poisoned it? | s04 |
| 14.57–17.13 | Bean | HOT! HOT! HOT! | n11 |
| 17.33–20.11 | Mochi | Just. Eat. It. | s06 |
| 22.20–23.14 | Bean | Not bad... | s07 |
| 31.07–32.29 | Mochi | Scared you. Hmph! | s10 |

The voices are synthetic, not clones. The last take (from v8) is edited from the same Mochi take: the pause between "Scared you." and "Hmph!" is cut from 0.78 s to 0.30 s, and "Hmph!" is 6 dB louder, so the punchline stays clear.

## On-screen copy
| Frames | Time (s) | Copy |
|---|---|---|
| 0–984 | 0.00–32.83 | THE COLD WAR PIZZA (title pill, all frames) |
| 116–161 | 3.87–5.37 | You first. |
| 167–217 | 5.57–7.23 | What? Afraid I poisoned it? |
| 435–518 | 14.50–17.27 | HOT! HOT! HOT! (shaking style) |
| 519–604 | 17.30–20.13 | Just. Eat. It. |
| 663–707 | 22.10–23.57 | Not bad... |
| 931–983 | 31.03–32.77 | Scared you. Hmph! |
| 944–984 | 31.47–32.80 | a fictional cat comedy (end tag) |

The type layer was drawn separately and composited over the clean picture with alpha, one event at a time. The video model never sees the text, so the copy stays crisp.

## Structure
| Time (s) | Shot | What | Frames |
|---|---|---|---|
| 0.000–1.833 | s01 | Two-shot: box slides across the table, cats stare | 55 |
| 1.833–3.633 | s02 | Bean pushes the box; Mochi's paw taps it | 54 |
| 3.633–5.500 | s03 | Bean: "You first." | 56 |
| 5.500–7.300 | s04 | Mochi: "What? Afraid I poisoned it?" | 54 |
| 7.300–9.100 | n6 | The cats open the box | 54 |
| 9.100–10.900 | n7 | Bean slices the pizza with a cutter | 54 |
| 10.900–12.700 | n8 | Bean lifts a slice (cheese strings), Mochi reaches | 54 |
| 12.700–14.500 | **n10** | **New: both cats hold their own slice and move it into their open mouths, bite** | 54 |
| 14.500–17.300 | **n11** | **New: both cats feel the heat, mouths wide open, steam — "HOT! HOT! HOT!"** | 84 |
| 17.300–20.167 | s06 | Mochi: "Just. Eat. It." — she pushes a slice into Bean's mouth | 86 |
| 20.167–21.967 | n9 | Both cats each hold their own slice and eat it | 54 |
| 21.967–23.767 | s07 | Bean: "Not bad..." then alarm | 54 |
| 23.767–25.500 | n2 | The slice lies on the table | 52 |
| 25.500–27.300 | n3 | Bean paws at the fallen slice | 54 |
| 27.300–29.167 | s09 | Bean drinks milk; Mochi points and laughs (real laugh 27.36–29.02 s) | 56 |
| 29.167–30.967 | n4 | Bean's messy sauce face; Mochi laughs (laugh 29.35–31.01 s) | 54 |
| 30.967–32.833 | s10 | Mochi: "Scared you. Hmph!" + end tag | 56 |

17 shots, 16 hard cuts, 985 frames. Cut frames: 0, 55, 109, 165, 219, 273, 327, 381, 435, 519, 605, 659, 713, 765, 819, 875, 929, 985.

## What changed in v9
* **"HOT! HOT! HOT!" moved from 0:21 to the first bite.** The old s08 hot shot (20.90–23.70 s) is cut; in its place two new shots follow n8: **n10** (both cats pick up their own slice and are about to eat it) and **n11** (both cats feel the heat — wide shot, mouths wide open, tongues out, paws fanning, steam — the "HOT! HOT! HOT!" line is now here at 14.50–17.30 s).
* **The n5 licking shot at 0:26 is cut** (no replacement): n3 now cuts straight to s09 (Bean drinks milk, Mochi laughs).
* Same length as v8: 17 shots, 985 frames, 32.833 s (+54+84 new frames = −84−54 cut frames).
* Audio re-cut to the new order: new n10 foley with a kettle riser into a boom at 14.5 s, n11 sizzle puffs, a quiet hush for s07/n2 with an "uh-oh" marimba, laughs unchanged at 27.36 s and 29.35 s.
* New plates `n10_about_to_eat.jpg`, `n11_hot_yell.jpg` (the first n11 try was rejected: 2-slice box and cheek paint that read as makeup) and HunYuan 1.5 takes (n10 v2, n11 v1; the calm n10 v1 was not used).

## Production
* **Look.** One warm kitchen for the whole film: cream table, wooden chairs, white fridge with flower magnets, walnut cabinet. Bean is a tabby with a white muzzle and chest, orange patch on the forehead, white front paws, green eyes. Mochi is an orange-and-white cat with white chest and paws. Both wear no clothes. All text is added in post only.
* **Picture.** AI-generated stills (`generate_image`, 9:16) and HunYuan 1.5 480p image-to-video takes (480×848, 41 or 81 frames, 8 steps, seed 6181, ComfyUI), upscaled and conformed to 720×1280 at 30 fps. The two new inserts n10/n11 were rendered for v9 (n10 twice; the stronger second take is used).
* **Type.** Frozen v1 type layer untouched; the v9 caption layer is a separate wrapper (`post/typelayer_v6.py` in the project folder).
* **Sound.** Original mix (`audio/cold_war_pizza_mix_v9.wav`): 9 music sections, foley, six TTS lines, and the real laugh. There is no laugh at n11 (both cats yell there) or in n2/n3 (Mochi does not laugh on screen there).
* **Encode.** H.264 yuv420p, 30 fps, 985 frames, `+faststart`, AAC 48 kHz stereo 320 kbit/s.

## Checks
* QC gates on the decoded master: 13/13 pass (format, 985 frames, title on every frame, 6 captions, no captions in clean frames, end tag, loudness −14.4 LUFS, true peak −1.9 dBTP, cut jumps, no dead shot — n10 body motion 1.24, n11 4.09).
* Speech check (faster-whisper medium): all 6 lines recognized in 3 of 3 runs; "Hot. Hot. Hot." 3/3 at 14.60–17.12 s; "Just. Eat. It." 3/3 at 17.36–20.26 s; "Not bad." 3/3; "Scared you. Hmph." 3/3 via a tail pass. No hallucinated words in the music gaps in these runs.
* Frame sheets, caption strip, n10/n11 take strips and the audio timeline plot were viewed.

## Notes
* This repo is master v9. The v8 asset is still on the v8 release. Earlier masters v1–v7 and the animatic are kept in the project folder; they are not uploaded.
* n10 and n11 are 480×848 renders scaled up to 720×1280, like the other HunYuan takes.
* n10 is the calmest shot in the film (two cats nibbling/chewing slices held at the mouth); n11 is the loudest and most dynamic.
* Nobody watched or listened to the master in full playback. Checks are measurement-based (decoded frames and audio), board and frame inspection, and speech-to-text. Nobody listened to the new riser/boom or the re-timed mix.
