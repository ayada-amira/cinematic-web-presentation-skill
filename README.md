# Cinematic Web Presentation (a Claude skill)

A skill that teaches Claude to build a **cinematic, clicker-driven presentation as a web page**, instead of conventional slides. The result feels like a short film: one continuous world where shapes morph and elements arrive on each click, with very little text on screen. It is driven by a standard presentation clicker, exactly as PowerPoint would be, and it runs **fully offline** by double-clicking `index.html` in Chrome or Edge.

The skill is subject-independent. The topic, audience, length and mood are supplied at the start of each project, and the visual language (the shapes formed by the animated background) is chosen to fit the subject.

![Demo: from a basic slideshow to a cinematic presentation](docs/demo.gif)

## What it builds

- **A single animated background**: a WebGL point cloud of about 30,000 glowing dots that morphs from one meaningful shape to the next (a 3D dotted model, a network, a map, a mathematical surface).
- **A timeline-based engine** (GSAP 3): each click plays to the next stopping point; Back reverses the animation; jumping to any page gives the same picture as clicking through to it.
- **Full presenting tools**:
  - Presenter view with live preview, next-click preview, large speaker notes and a timer
  - Overview of every click, with snapshots
  - Page numbers with jump-to-page
  - Black and white screens
  - Key tester for checking what your clicker sends
  - Progress line
  - Help screen
  - Snapshot maker (Node.js 22+, no npm packages)
- **Animated SVG charts** with labelled axes and cited sources.
- **Optional motion comic mode**: a virtual camera that flies through a supplied comic or storyboard.

## Design principles

- Offline and dependency-light: no server, no build step, no frameworks, no CDN links. Only GSAP 3 (core) and three open-licence fonts are bundled at build time.
- One idea per click. Speaker notes carry what you will say; the screen carries only a short kicker, a headline and big numbers.
- No invented facts. Every claim comes from the author or from cited research, with sources recorded in `docs/sources.md`. Illustrative charts are labelled "illustrative" and placeholder values "demo data".
- Back and jump-to-page are always exact, because every animated element is driven from the timeline state.

## How to use the skill

1. Add the `cinematic-web-presentation` folder to Claude as a skill (through Claude's skills settings). Alternatively, paste the contents of `SKILL.md` into a conversation as a prompt.
2. Ask Claude to build a cinematic presentation, and give it:
   - Title and topic
   - Audience and occasion
   - Length
   - Look and mood (default: dark, cinematic, calm)
   - Your computer (Windows or Mac)
   - Any material you will supply (images, data, a script, a comic or storyboard)
3. Claude first explains how it will build the show and waits for your go-ahead. It then builds the engine and tools, and adds slides gradually as you send material.
4. Open `index.html` in Chrome or Edge. Press `F` for full screen and `P` for the presenter view.

## Default controls

| Keys | Action |
|---|---|
| Right, Down, PageDown, Space, N, Enter, left-click | Next |
| Left, Up, PageUp, Backspace, right-click | Back |
| F or F5 | Full screen |
| B or . | Black screen |
| W or , | White screen |
| P | Presenter view |
| G or O | Overview |
| Digits, then Enter | Jump to page |
| Home / End | First / last click |
| H or ? | Help |
| D | Key tester |
| L | Progress line |
| Esc | Close overlay |

## Project structure of a generated presentation

```
index.html          the stage, scenes and overlays
presenter.html      presenter view
css/                styles
js/engine.js        beats, navigation, keys, overlays, presenter link
js/particles.js     WebGL point cloud
js/deck.js          choreography: every beat, transition and note
js/scenes-*.js      extra scene files
vendor/             GSAP
assets/             fonts, thumbnails, your images
tools/              snapshot maker and check scripts
docs/sources.md     where every fact comes from
```

## Requirements

- Chrome or Edge to present.
- Node.js 22 or later, only for the optional snapshot maker.

## Third-party components

- [GSAP 3](https://gsap.com/) is used under its own licence terms.
- Default fonts: Inter Tight, Instrument Serif and JetBrains Mono (open licences).

## Licence

Choose a licence for this repository (for example MIT) and state it here.

## Contributing

Issues and suggestions are welcome, especially new ideas for subject-specific shapes and transitions.
