# THE COLD WAR PIZZA · 33 s

A vertical 9:16 cat comedy short. Two cats share one pizza at the kitchen table — and neither wants to be the first to eat. Bean, the tabby, tells Mochi, the calico, "You first." Mochi asks if he poisoned it. They slice it, each finally takes a slice, and then Bean bites the pepperoni — "HOT! HOT! HOT!" — while Mochi laughs. In the end she only pretended the pizza was poisoned: "Scared you. Hmph!"

All images, voices and music are AI-generated or synthesized. The laugh is a real CC0 recording (see below). The end tag reads "a fictional cat comedy".

**▶ Watch online: https://quant202602.github.io/cold-war-pizza-30s/**

## How it works
| Piece | Role |
|---|---|
| `index.html` | Player page (pure HTML/CSS, no frameworks) served by GitHub Pages |
| `poster.jpg` | Poster frame — the new shot n9 (16.30 s): both cats eating their own slice |
| [Release asset `cold_war_pizza_master_v8.mp4`](https://github.com/quant202602/cold-war-pizza-30s/releases/latest/download/cold_war_pizza_master_v8.mp4) | 720×1280 H.264/AAC master (32.83 s, 15.05 MB), streamed with HTTP Range requests from GitHub's release CDN |

The video lives as a GitHub **Release asset** instead of inside the repository, so the repo stays tiny while the CDN serves the stream. The page uses `preload="metadata"` and the MP4 has its `moov` atom at the front (`+faststart`), so playback starts quickly and seeking works.

## Spec
| Picture | 720×1280 (9:16), H.264 High yuv420p, 30 fps, 985 frames, 32.833 s, ~3.67 Mbit/s, `+faststart`, 15,053,391 bytes |
| Sound | AAC LC 320 kbit/s, 48 kHz stereo; master I −14.3 LUFS, TP −1.5 dBTP, LRA 3.8 LU (mix wav: I −14.0, TP −1.9) |
| Voice | Synthetic English (Edge TTS) pair: Bean = deadpan man (`en-US-GuyNeural`), Mochi = bright woman (`en-US-AriaNeural`). Six lines, times below |
| Laugh | Real CC0 recording: "Woman laugh" by Kalibrk, Freesound sound 433921 (48 kHz mono, trimmed to 1.66 s). Plays at 27.36 s (s09) and 29.35 s (n4) — only where Mochi laughs on screen |
| Music | Original pure-numpy comedy bed (intro, groove, build, hush, chaos, relief, ending) with foley and effects built to picture; no samples |
| Copy | English, burned in (post-only type layer). Title pill `THE COLD WAR PIZZA` on all frames; end tag `a fictional cat comedy` |
| This repo | master v8, `cold_war_pizza_master_v8.mp4` (SHA-256 `6651a405e9f2c4e360380148d9c84d6201b09aeecd857044eb07c3980aea5477`) |

## The voices
| Time (s) | Speaker | Spoken line |
|---|---|---|
| 3.93–4.77 | Bean | You first. |
| 5.53–7.20 | Mochi | What? Afraid I poisoned it? |
| 12.73–15.51 | Mochi | Just. Eat. It. |
| 17.60–18.54 | Bean | Not bad... |
| 20.97–23.53 | Bean | HOT! HOT! HOT! |
| 31.07–32.29 | Mochi | Scared you. Hmph! |

The voices are synthetic, not clones. The last take (v8) is edited from the same Mochi take: the pause between "Scared you." and "Hmph!" is cut from 0.78 s to 0.30 s, and "Hmph!" is 6 dB louder, so the punchline stays clear.

## On-screen copy
| Frames | Time (s) | Copy |
|---|---|---|
| 0–984 | 0.00–32.83 | THE COLD WAR PIZZA (title pill, all frames) |
| 116–161 | 3.87–5.37 | You first. |
| 167–217 | 5.57–7.23 | What? Afraid I poisoned it? |
| 381–467 | 12.70–15.57 | Just. Eat. It. |
| 525–569 | 17.50–18.97 | Not bad... |
| 627–711 | 20.90–23.70 | HOT! HOT! HOT! (shaking style) |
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
| 12.700–15.567 | s06 | Mochi: "Just. Eat. It." — she pushes a slice into Bean's mouth | 86 |
| 15.567–17.367 | **n9** | **Both cats each hold their own slice and bite into it, eyes closed, enjoying it** | 54 |
| 17.367–19.167 | s07 | Bean: "Not bad..." then alarm | 54 |
| 19.167–20.900 | n2 | The slice falls on the table | 52 |
| 20.900–23.700 | s08 | Bean: "HOT! HOT! HOT!" | 84 |
| 23.700–25.500 | n3 | Bean paws at the slice on the table | 54 |
| 25.500–27.300 | n5 | Bean licks the slice off the table | 54 |
| 27.300–29.167 | s09 | Mochi drinks milk (real laugh starts at 27.36 s) | 56 |
| 29.167–30.967 | n4 | Bean's messy sauce face; Mochi points and laughs (laugh 29.35–31.01 s) | 54 |
| 30.967–32.833 | s10 | Mochi: "Scared you. Hmph!" + end tag | 56 |

17 shots, 16 hard cuts, 985 frames. Cut frames: 0, 55, 109, 165, 219, 273, 327, 381, 467, 521, 575, 627, 711, 765, 819, 875, 929, 985.

## Production
* **Look.** One warm kitchen for the whole film: cream table, wooden chairs, white fridge with flower magnets, walnut cabinet. Bean is a tabby with a white muzzle and chest, orange patch on the forehead, white front paws, green eyes. Mochi is an orange-and-white cat with white chest and paws. Both wear no clothes. All text is added in post only.
* **Picture.** AI-generated stills (`generate_image`, 9:16) and HunYuan 1.5 480p image-to-video takes (480×848, 41 frames, 8 steps, seed 6181, ComfyUI), upscaled and conformed to 720×1280 at 30 fps. The new insert n9 ("both cats eat their own slice") was rendered twice; the second, stronger take is used.
* **Type.** Frozen v1 type layer untouched; the v8 caption layer is a separate wrapper (`post/typelayer_v5.py` in the project folder).
* **Sound.** Original mix (`audio/cold_war_pizza_mix_v8.wav`): 7 music sections, foley, six TTS lines, and the real laugh. The old synthetic "Ha ha ha ha ha!" clip is removed. There is no laugh in n3, n5 (Mochi does not laugh on screen there) or s08 (it hid the "HOT! HOT! HOT!" line).
* **Encode.** H.264 yuv420p, 30 fps, 985 frames, `+faststart`, AAC 48 kHz stereo 320 kbit/s.

## Checks
* QC gates on the decoded master: 13/13 pass (format, 985 frames, title on every frame, 6 captions, no captions in clean frames, end tag, loudness −14.3 LUFS, true peak −1.5 dBTP, cut jumps, no dead shot).
* Speech check (faster-whisper medium): all 6 lines recognized in 3 of 3 runs; "Hot, hot, hot." 3/3; "Scared you. Hmph." 3/3 via a tail pass. The full pass adds words after "Hot, hot, hot." in the music gap (e.g. "Thanks for watching!"); the line hits are not affected.
* Frame sheets, caption strip, n9 takes strip and audio timeline plot were viewed.

## Notes
* This repo is master v8. Earlier masters v1–v7 and the animatic are kept in the project folder; they are not uploaded.
* v8 adds the new insert n9 after s06 (+1.8 s for all later shots; film 31.03 s → 32.83 s) and replaces the synthetic giggle with the real CC0 laugh.
* The n9 take is a 480×848 render scaled up to 720×1280, like the other HunYuan takes.
* Nobody watched or listened to the master in full playback. Checks are measurement-based (decoded frames and audio), board and frame inspection, and speech-to-text. Nobody listened to the real laugh or the new last line.
