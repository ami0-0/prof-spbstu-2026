# AGENTS.md

## What this repo is
Single-file marketing page: «Итоги года» for ПРОФ СПбПУ. All HTML, CSS and JS live inline in `index.html` (~1700 lines). There is no `package.json`, build step, bundler, test runner, linter, or CI. Do not introduce one or split the file into assets unless explicitly asked.

## Run / verify
- Open `index.html` directly (`file://`) — no server needed. Logo and favicon are base64 data URIs, so the page must stay self-contained and offline-safe.
- No automated tests. Verify by opening the page in a browser and exercising slides, pause, keyboard, and resize.
- Lighthouse on `file://` reports SEO 0.83 because `robots.txt` is unreachable; that is expected, not a regression.

## Slides (the part that breaks silently)
- Each slide is `<section class="slide" data-theme data-duration data-num aria-label>` inside `#deck`.
- `data-theme` must be one of `mint`, `aqua`, `lime`, `emerald`, `cream`, `teal` — these set `--accent`/`--accent2`; an unknown value falls back to mint.
- `data-duration` is seconds of autoplay; the timer reads it on every frame.
- Progress segments in `#stories` are generated from the number of `.slide` elements at runtime. Never hardcode segments in HTML — adding/removing a slide updates the bar automatically.
- `data-num` is not displayed in markup: it renders through `.slide::after { content:attr(data-num) }` as the oversized ghost number. The hero slide intentionally has no `data-num`.

## Layout rules
- Inside the phone, sizes use container-query units (`cqw`), because `.phone-screen` is the `container-type:inline-size`. Do not replace them with `vw`/`rem` — it breaks scaling.
- Desktop chrome (side panels, header) uses `vw`/`clamp()`; that is intentional.
- Breakpoints: 1199px (side panel drops), 980px, 640px, plus short-viewport rules. Test at 270×582, 320×568, 360×640, 390×844, 816×766, 1000×700, 1180×800, 1440×900.

## Interaction model (deliberate, do not "fix")
- Tap zones: left 30% = previous, right 30% = next, middle = pause/resume. There are intentionally no bottom buttons, counters, or chips.
- `#intro` gates the deck and stories via `inert`; it auto-finishes after 3200 ms and on any key/click. Browser automation must wait ~3.5 s (or dismiss intro) before touching slides.
- `prefers-reduced-motion: reduce` skips the intro, starts paused, and disables autoplay/counters. Keep new animations behind that check.
- Progress is animated with `transform: scaleX()` on `.seg-fill`, never `width` — keep it that way for frame rate.
- The pause marker `.seg-mark` sits at the fill edge and derives its position from `--p`, which is only set while paused. This positioning is intentional; the "Смотреть снова" button intentionally returns to slide 1 via `goTo(0)` without reloading.

## Code structure
- One IIFE at the bottom of `index.html`; all state (`index`, `userPaused`, `tElapsed`, `started`, `introActive`) lives there. Add logic inside it — no frameworks, modules, or external scripts.
- Slide transitions go through `goTo(n)`; user actions go through `navigate(n)` so pause is reset. Don't call `startTimer` directly from new handlers.
- UI copy is Russian, mobile-first, VK green palette. Keep new text Russian and match the existing tone.

## Git
- Branch `main`, no CI hooks or commit conventions defined. Keep the working tree clean of temp test files (layout harnesses, screenshots).
