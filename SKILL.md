---
name: "cinematic-web-presentation"
description: "Build a cinematic, clicker-driven offline web presentation (HTML, GSAP, WebGL particle background, presenter view) instead of PowerPoint slides. Use when asked for an animated, film-like talk."
---

# Cinematic clicker-driven web presentation

Build a presentation that is a web page, not PowerPoint, driven by a presentation clicker exactly like PowerPoint. It must not look like slides. It should feel like a film: one continuous world where things move, morph and arrive on each click, with very little text on screen. It should be fresh and beyond what people have seen before. Use everything known about the best presentations and motion design.

Besides the show itself, build the full set of presenting tools: help screen, presenter view with notes and timer, overview of every click, page numbers with jump-to-page, black and white screens, key tester, progress line, and snapshot maker.

## Step 1: Intake (ask only what is missing)

Collect these details from the user. If any are missing, ask briefly:
- Title and topic
- Audience and occasion
- Length (for example, 20 minutes)
- Look and mood (default: dark, cinematic, calm)
- Computer: Windows or Mac
- What they will supply: images, a comic or storyboard, data, a script, or nothing yet
- First slides wanted (or "none yet, build the tools first")

## Step 2: How we work

1. First explain, briefly and in plain language, how you will build it and what you need from the user. Then wait for their go-ahead.
2. Build the engine and all presenting tools first, with a quiet Start screen (only the drifting background until the first click). If no slides were given, add one short page clearly labelled "Test" so the user can try their clicker, and delete it when the first real slide goes in.
3. Then add slides gradually as material arrives. Build only the slides asked for. No filler, title, agenda or thank-you slides of your own; suggest them in chat instead.
4. When the user sends a screenshot and says something looks bad, redo that part properly. Do not nudge it.

## Hard rules

- Runs offline by double-clicking index.html (a file:// page) in Chrome or Edge. No server, no build step, no frameworks, no CDN links.
- Classic <script> tags only. No ES modules, no fetch or XHR, no WebGL textures loaded from image files (file:// blocks or taints them). Drawing images on a 2D canvas is fine.
- Download GSAP 3 (core only) once into vendor/ and the fonts into assets/fonts/ as .woff2. Everything else is hand-written HTML, CSS and JavaScript.
- Never invent facts or statistics. Use what the user gives, or research and cite it: a small source line on the slide, details in docs/sources.md, caveats in the speaker notes. Label illustrative charts "illustrative" and placeholder numbers "demo data".
- Keep text minimal. One idea per click: a short kicker, a headline, big numbers. What the user will say goes in speaker notes, not on screen.
- Plain language in everything the user reads: help, notes, README.

## The engine

- Fixed 1920x1080 stage, centred and scaled to fit any screen.
- The whole show is one paused GSAP master timeline. A beat is a point where the show stops and waits for a click. A scene is one page and can hold several beats.
- Next plays the timeline forward to the next beat (tween the timeline's time, linear ease). Back plays in reverse, about 1.8x faster. A click during animation finishes it instantly, then moves on. A jump of more than one beat is instant, hidden by a quick black flash.
- Authoring API used by js/deck.js: `Deck.start(function (B) { ... })` builds the show. `B.scene(title)` starts a new page. `B.beat(name, notes)` marks a click stop; notes are the speaker notes for that moment. `B.t()` returns the current end of the timeline. Whatever is added between two beats plays on that click.

Rules that keep Back and jumping correct:
- Set every initial state up front with gsap.set. On the master timeline use only .to() and .set(), never .from() or .fromTo().
- Anything drawn by code (canvas, SVG, counters, typed text) is driven by watchers: the timeline tweens a plain state object, and `Deck.watch(obj, drawFn)` redraws whenever its values change, checked once per frame. No effect may depend on having been played forward.
- Each scene hides its own elements when it ends.

Helpers: `Deck.split(el)` (wraps words and characters for staggered text), `Deck.typer(el)` (typewriter that never shifts layout), `Deck.decode(el)` (random glyphs resolve into text), `Deck.counter(el, format)` (animated numbers).

Extensibility: `Deck.extras` (functions in other js/scenes-*.js files that add scenes) and named `Deck.slots` hooks that deck.js calls at chosen points, so scene files can insert pages mid-show.

Start-up: wait for fonts (5 s max) and images (8 s max) behind a small loader, then begin. A slow file must never block the show.

The current beat is kept in the URL hash, so refreshing reopens on the same beat. `index.html?lite` uses far fewer particles for weak laptops.

## Controls: keyboard, clicker and mouse

A clicker behaves like a keyboard: PageDown/PageUp or arrows, often F5 or Esc for "start slideshow", and B or "." for black screen. Map all of them.

| Keys | Action |
|---|---|
| Right, Down, PageDown, Space, N, Enter, left-click | Next beat |
| Left, Up, PageUp, Backspace, right-click | Back |
| F, F5 | Full screen on/off (F5 must not reload the page) |
| B or . | Black screen |
| W or , | White screen |
| P | Open presenter view |
| G or O | Overview |
| digits, then Enter | Jump to that page number |
| Home / End | First / last beat |
| H or ? | Help |
| D | Key tester on/off |
| L | Progress line on/off |
| Esc | Close any overlay |

Also:
- While the screen is black or white, the next Next, Back or mouse click only brings the picture back; it does not change the slide.
- Ignore key presses with Ctrl, Alt or Cmd held.
- Suppress the right-click menu.
- Hide the mouse pointer after two seconds without movement.

## Presenting tools

**Help (H or ?).** Overlay with a table of every control above.

**Page numbers.** Each scene is one page. Numbers come from scene order, so they update by themselves when pages are added, removed or moved. The Start screen is page 0 and shows no number; the first real page is page 1. Show the number small at bottom right. Typing a number and pressing Enter jumps to that page.

**Overview (G or O).** Full-screen grid with a snapshot of every click, grouped by page, each group headed with page number, title and number of clicks. The current click is highlighted. Arrow keys and clicker move the selection; Enter or Space jumps there; a mouse click jumps there; Esc closes. A click with no snapshot yet shows its name and a note on how to refresh snapshots.

**Presenter view (P).** A second window, presenter.html, kept on the laptop screen while the show is full screen on the projector. The two copies of the show are iframes of `index.html?mode=mirror` and `index.html?mode=preview`. Windows talk through window.postMessage (works on file://). The presenter window says hello every few seconds so the link recovers if the show is reloaded. Embedded copies ignore keyboard and mouse, hide the key tester and progress line, and use fewer particles. It shows:
- A top bar: "click n / total", page number, page title, click name, time of day, and a timer that starts on the first click.
- Now: a live copy of what the audience sees, with a progress bar under it.
- Next click: a second copy parked on the next beat, with its name.
- Speaker notes for the current click, in large type readable at arm's length.
- Buttons: Back, Next, Black, Reset timer. Next, Back and black-screen keys also work in this window and drive the show.

**Black and white screens (B, W).** Fade to black or white to pull attention back to the speaker.

**Key tester (D).** Small box at bottom right showing each key's name and what it did ("next", "back", "not mapped"), to check what the clicker sends. Off by default.

**Progress line (L).** Thin line along the bottom edge showing progress. Off by default.

**Snapshot maker.** `tools/make-thumbnails.js` with a double-click launcher for the user's computer makes the overview pictures. It drives a hidden Edge or Chrome window through the DevTools protocol using only built-in Node.js 22+ (no npm packages). It opens `index.html?mode=thumb` at 1920x1080, jumps to every beat, lets it settle, and saves a small JPEG of each to assets/thumbs/. It also writes assets/thumbs/thumbs.js (a script file listing which beat each picture shows; not JSON, because the page cannot fetch). Match pictures to beats by name so they survive pages being added.

**Check scripts for you.** In tools/dev/, same hidden-browser approach: one script that lists every page and beat and prints console errors, and one that plays a click and saves frames part-way through so you can inspect your own animation before showing the user.

## The look

- **One living background.** A single plain-WebGL point cloud (no libraries) of about 30,000 soft glowing dots behind every slide; fewer in lite mode and presenter copies. It never cuts. It morphs from shape to shape, each dot leaving at its own moment and swirling in flight.
- **Shapes that mean something.** For each slide the dots form something related to its subject: a 3D dotted model of the thing, a mathematical object, a network, a map. Build 3D models by scattering dots across surfaces in proportion to area (boxes, cones, ellipsoids, surfaces of revolution, curves). No generic spheres or rings unless meaningful.
- **Dials the timeline can animate:** position, scale, tilt, spin speed, a lock that stops the spin, gentle sway, opacity, dot size, breathing noise, a wave, a burst outward, two colours, and how much the dots swirl during a morph. Write the camera maths in a comment so labels can be pinned to the dots.
- **Composition.** Put the cloud beside the text, not behind it, and dim it when the text needs attention.
- **Continuity.** Scenes do not cut. Elements leave and arrive while the cloud morphs and the background gradient shifts colour. Add faint film grain and a vignette over everything.
- **Type.** Three bundled fonts: a tight display sans for headlines, an italic serif for emphasis, a monospace for kickers, labels and source lines. Defaults: Inter Tight, Instrument Serif, JetBrains Mono.
- **Charts.** Draw in SVG so they animate: lines draw themselves, bars grow, numbers count up. Label axes and give the source.
- **Bespoke moments.** Where a slide deserves its own animation, use a canvas overlay driven by a watcher.
- **Smoothness.** Animate transforms and opacity; keep 60 fps on an ordinary laptop.

## If the user supplies a comic or storyboard

Turn it into a motion comic: treat each page as a world and fly a virtual camera through it (js/comic.js).
- Dive into a panel, glide across gutters, whip-pan, push through a window. Interpolate zoom on a logarithmic scale so it feels even.
- Spotlight the active panel and dim the rest.
- Pin effects to the art in the image's own pixel coordinates: rain, sparks, light blooms, flowing light, ripples, scans, camera shake.
- One panel or moment per click, with the user's script as the speaker notes for that click.
- Use the images as they are. If too small for deep zooms, tell the user what size to export.

## Files

- index.html: stage, scenes' markup, overlays
- presenter.html: presenter view
- css/: styles
- js/engine.js: beats, navigation, keys, overlays, presenter link
- js/particles.js: WebGL point cloud
- js/comic.js: motion-comic camera (only if a comic is supplied)
- js/deck.js: the choreography: every beat, transition and note
- js/scenes-*.js: extra scene files
- vendor/: GSAP
- assets/fonts, assets/thumbs, assets/...: fonts, snapshots, user images
- tools/: snapshot maker and launcher; tools/dev/ check scripts
- docs/sources.md: where every fact on the slides comes from
- README.md: how to present, controls table, what is on each page
- CLAUDE.md or AGENTS.md: briefing for a future AI session on how it is built and the user's rules

## Before saying something is done

1. Load the show in the hidden browser and confirm no console errors.
2. Check that Back from every new beat restores the previous picture exactly, and that jumping straight to a beat gives the same picture as clicking through to it.
3. Look at frames from the middle of animations, not only end states.
4. Refresh the overview snapshots.
5. Update the README and the sources sheet.
6. Tell the user plainly what was tested and what could not be, such as their real clicker or a projector.