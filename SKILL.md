---
name: handcrafted-tech-deck-webpage
description: "Build static webpages, calculators, dashboards, explainers, and seminar boards with a handcrafted IT-tech company PPT tone: paper grid background, thick ink borders, offset shadows, dense data cards, tabbed panels, and practical screenshot-verified responsive layouts."
---

# Handcrafted Tech Deck Webpage

Use this skill when a user wants a small web app, calculator, board, memo site, or explainer that should feel like a sharp internal IT-company deck turned into a webpage.

The target vibe is not a polished SaaS landing page. It is a useful, handcrafted, slightly tactile work surface: bold headings, paper/grid texture, black strokes, offset shadows, compact controls, and data-first cards.

## Core Pattern

1. Build the actual tool or board as the first screen.
2. Use a slide-like shell: constrained max-width, grid/paper background, thick borders, small radius, offset shadows.
3. Keep content dense but scannable: tabs, two-column tool/result layouts, compact cards, and short labels.
4. Make every number/control editable when assumptions matter.
5. Verify with screenshots on desktop and mobile before claiming done.

## Visual Rules

- Background: warm paper or off-white with subtle grid lines.
- Borders: 2px dark ink strokes.
- Shadows: hard offset shadows, usually 5-8px, not soft card shadows.
- Radius: 6-8px max unless using pill buttons.
- Palette: off-white base, black ink, one assertive blue, one green, one red, one yellow.
- Typography: system sans, very heavy display headlines, no negative letter spacing.
- Layout: slide panels, sticky-feeling controls, result cards, segmented tabs.
- Tone: practical, crisp, slightly handmade, never generic marketing.

Avoid gradients, decorative blobs, glassmorphism, oversized empty hero sections, nested cards, and text that explains how to use the UI instead of making the UI obvious.

## Implementation Defaults

- Prefer a static `index.html` with embedded CSS/JS for small tools.
- Use semantic HTML and plain JavaScript unless the repo already uses a framework.
- Put assumptions beside inputs, not hidden in prose.
- Use `Intl.NumberFormat` or locale-aware formatting for money/dates.
- Keep mobile-specific copy shorter when desktop copy would overflow.
- Add `overflow-x: hidden`, `min-width: 0` on grid children, and mobile text variants where Korean or long labels may overflow.

## Reusable Structure

Use this structure for most outputs:

- Hero slide: label, sharp headline, one sentence explaining the decision surface.
- Source/assumption slide: 2-4 compact evidence or assumption cards.
- Tabs: e.g. personal result / structure / comparison.
- Left panel: editable controls.
- Right panel: hero result, supporting metric cards, comparison table or detail panel.
- Footer note: calculation caveats or source limitations.

## Validation

Before finishing:

1. Run a local browser render or static server check.
2. Capture desktop and mobile screenshots with headless Chrome/Playwright.
3. Inspect screenshots for overflow, clipped text, blank panels, bad wrapping, and mobile horizontal scroll.
4. If deployed, fetch the production URL and verify the new labels/formula/content are live, not only cached locally.

For more detailed tone guidance and copy/layout examples, read `references/tone-and-manner.md`.
