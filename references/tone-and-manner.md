# Tone And Manner

This style came from the Samsung bonus calculator page. Preserve the feeling: a clever internal strategy deck, but interactive.

## Design Tokens

```css
:root {
  --ink: #151515;
  --muted: #63615c;
  --paper: #f7f2e8;
  --paper-2: #fffaf0;
  --line: #1b1b1b;
  --blue: #3157ff;
  --green: #148f68;
  --red: #e24b3b;
  --yellow: #f5c84b;
  --shadow: 7px 7px 0 #151515;
}
```

Use the grid-paper background:

```css
body {
  background:
    linear-gradient(rgba(21, 21, 21, .035) 1px, transparent 1px),
    linear-gradient(90deg, rgba(21, 21, 21, .035) 1px, transparent 1px),
    var(--paper);
  background-size: 22px 22px;
}
```

## Layout Heuristics

- Desktop: hero/source two-column top, then controls/results two-column body.
- Mobile: everything stacks, hero copy switches to a short variant, controls stay full-width.
- Cards should feel like objects on a table, not floating SaaS panels.
- Buttons should have hard shadows and move slightly when selected.
- Use result cards for numbers; avoid burying the important number in paragraphs.

## Copy Heuristics

- Labels should be concrete: “성과급 재원”, “메모리 기준 역산”, “다음해 건보료 증가”.
- Avoid abstract headings like “Explore Possibilities”.
- Show caveats compactly: “실제 원천징수/건보 정산은 개인 공제와 회사 산식에 따라 달라질 수 있습니다.”
- When a formula matters, show it directly in a dashed formula block.

## Common Components

```css
.slide {
  background: var(--paper-2);
  border: 2px solid var(--line);
  box-shadow: var(--shadow);
  border-radius: 8px;
  min-width: 0;
}

.tab {
  border: 2px solid var(--line);
  background: white;
  color: var(--ink);
  padding: 11px 14px;
  border-radius: 999px;
  cursor: pointer;
  font-weight: 850;
  box-shadow: 3px 3px 0 var(--line);
}

.tab[aria-selected="true"] {
  background: var(--blue);
  color: white;
  transform: translate(2px, 2px);
  box-shadow: 1px 1px 0 var(--line);
}

.card {
  border: 2px solid var(--line);
  background: white;
  border-radius: 8px;
  padding: 14px;
  min-width: 0;
}
```

## Quality Bar

A good page in this style:

- looks credible as a handcrafted operator/developer tool
- exposes assumptions and lets users edit them
- has a strong first result above the fold
- is readable in Korean on mobile
- has no horizontal scroll or clipped labels
- can be screenshotted and shared without feeling like a template

