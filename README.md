# 10 Lessons from 10 Years of Running an Unreal Engine XR Studio

Alex Coulombe's talk for the **EXR-TECH Community Webinar Series** (Monday, December 14, 2026, 7:30 a.m. New York / 8:30 p.m. Singapore). It is a [Spatial Deck](https://github.com/ibrews/spatial-deck) talk: one `index.html`, no build step, with animated slide modules, speaker notes and a 20-minute cut.

The ten lessons are the same ones from the Harvard XR keynote, rebuilt for an Unreal Engine audience with the best animations and project media from the PMRE "XR-chitect" talk. Slides carry a **Built in Unreal Engine** chip where the work shipped in UE.

**Live:** https://ibrews.github.io/exrtech-2026/ &nbsp;·&nbsp; **20-minute cut:** https://ibrews.github.io/exrtech-2026/?cut=20

## Quickstart

```bash
git clone https://github.com/ibrews/exrtech-2026.git
cd exrtech-2026
python3 -m http.server 8000      # any static server works
# open http://localhost:8000/
```

Keys: `→` / `Space` next step or slide, `←` back, `Home` / `End`, `N` (or `S`) opens the speaker-notes window, `Shift+N` toggles the notes drawer, `/` searches the slides. On a phone, swipe.

### Cuts

| URL | What you get |
|---|---|
| `?cut=20` | The 20-minute path: every lesson with its best case, the bonus lesson and the journey map |
| `?cut=30` | Adds the second-tier cases (Shed, Late Show, Ghosted, OnboardXR, the engine-bet clip, the helmet-to-glasses timeline and more) |
| `?cut=full` or no parameter | The full talk, every case. An unknown value such as `?cut=abc` falls back to the 20-minute path and logs a console warning |

Jump straight to a lesson with `#l1` … `#l10`, or use `#title`, `#agenda`, `#bonus`, `#map`, `#takeaways`, `#close`. Slide numbers also work (`#12`) and count the slides of the cut you opened.

## Things to Try

1. Open `?cut=20#title` and press `→` through the whole talk. It should run about 18 to 20 minutes at a relaxed pace.
2. Press `N` for the speaker-notes window, then jump to `#l5` (tool choices as business strategy) and click through the six-step Blueprint Immersive slide, built in Unreal Engine.
3. Open `#l4` and watch the "Pick a lane" animation play out, step by step.
4. Open the same deck without `?cut` and count the extra cases, then add `?cut=30` and compare.
5. Open `#map` at the end: two clicks build the journey map of all ten lessons.

## What is in here

| Path | What it is |
|---|---|
| `index.html` | The deck: config (`SECTIONS`, `BONUS`, `AGENDA`, `TAKEAWAYS`, `CLOSE`), engine and styles |
| `slides/pmre/` | Animated slide modules pulled from the PMRE 2026 deck (film language, lane traffic, Blueprint Immersive, Four Seasons, DBOX, journey map and others) |
| `slides/kit/` | Shared pixel sprites and scenes the modules draw with |
| `media/` | Project photos and clips; `media/qr/` holds the three closing-slide QR codes (made with `qrencode -m 2 -s 12 <url> -o <file>.png`) |
| `legacy/audience-v1.html` | The first audience-adapted draft (December 11), kept for reference |
| `tools/` | Spatial Deck tooling: `slide.py`, `lint_deck.py`, `check_branding.py`, export scripts |

## Working on it

```bash
python3 tools/slide.py sync          # refresh the module list in index.html
python3 tools/lint_deck.py           # structure and timing lint
python3 tools/check_branding.py      # custom social card and favicon present
```

Each case in `SECTIONS` carries `tier:1|2|3`; tier 1 is the 20-minute cut, tier 2 adds `?cut=30`, tier 3 is the full talk. Add `ue:true` to a case to show the Built in Unreal Engine chip, and `media:[...]` for a pixel-reveal photo cycler.

## Presenting on Zoom

- Press `N` to open the speaker-notes window first, then share **only the slide window**, so the notes never appear on the call.
- Turn on Zoom's *Optimize for video clip* option in the share dialog; several slides animate.
- Use a separate clock for pacing. The deck timer lives in the notes window and should not be relied on.
- Leave the settings slide's autoplay option off: the lessons are paced by clicks.
- Keep the cut and the slide numbers in your notes: `?cut=20` is the default path; `?cut=30` and the full talk exist for longer slots.

## Credits

Presented by Alex Coulombe. Slides by Alex Coulombe Presents. Engine: [Spatial Deck](https://github.com/ibrews/spatial-deck).
