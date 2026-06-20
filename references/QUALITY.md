# HTML Presentation Quality Guide

Use this guide during implementation and final inspection.

## Slide Architecture

- Treat the deck as a sequence of arguments, not a stack of decorated pages.
- Give every slide a single communicative purpose.
- Start with context or tension, develop the evidence or idea, and end with a clear conclusion or action when the material supports that arc.
- Use section dividers only when they help the audience reset.
- Keep the number of slides proportional to the content. Do not pad a short idea into a long deck.

Useful slide patterns:

- Hero statement: one memorable claim with minimal support.
- Comparison: two or three aligned alternatives with a common basis.
- Metric: one key number, its meaning, and relevant context.
- Process: ordered stages with directional structure.
- Timeline: events positioned by actual sequence or time.
- Evidence: chart, image, quotation, or example plus interpretation.
- Synthesis: several ideas converging into one conclusion.
- Action: recommendation, decision, or next steps.

## Layout and Typography

- Use a 16:9 stage and keep important content inside safe margins.
- Make titles short enough to scan. Use line breaks intentionally rather than letting narrow containers wrap unpredictably.
- Keep body copy concise. If a slide needs sustained reading, split it or redesign it as an appendix/reference slide.
- Use no more than two type families unless brand rules require more.
- Keep alignment deliberate. A strong shared edge is usually more useful than another box.
- Use whitespace to group related elements; do not solve hierarchy solely with borders and backgrounds.
- Reserve the strongest color, largest type, and highest contrast for the most important information.

## Visual Selection

- Use charts only when the data relationship matters. Label them directly where possible.
- Use tables for exact lookup, not for making trends visible.
- Use diagrams when spatial relationships, flow, ownership, or hierarchy would be harder to understand in prose.
- Use images when they provide evidence, atmosphere, or subject identity. Crop deliberately and provide alt text.
- Use inline SVG for lightweight diagrams and icons when it keeps the deck self-contained.
- Never fabricate logos, screenshots, photographs, quotations, or quantitative evidence.

## Interaction

- Keep navigation deterministic: one action moves exactly one slide.
- Ignore navigation keys while the user is typing in an input or editable element.
- Clamp the active index between the first and last slide.
- Update the counter, progress, URL hash, document title, and `aria-hidden` state when the active slide changes.
- Move focus safely without causing the viewport to scroll.
- Make click zones subtle and ensure links remain clickable without advancing the deck.
- Support touch swipes with a movement threshold so ordinary taps do not trigger accidental navigation.
- Fullscreen failure must not break the deck.

## Responsive and Print Behavior

- Scale the complete stage uniformly; do not independently reflow every element like a normal webpage.
- Prevent body scrolling during presentation mode.
- Test a common laptop viewport and a smaller viewport. The stage may letterbox; it must not crop.
- In print, render each slide on a separate landscape page and remove progress, counters, click zones, and transient motion.
- Ensure backgrounds print when the browser option permits it.

## Accessibility

- Use semantic headings and readable DOM order.
- Maintain sufficient contrast for text and essential graphics.
- Provide meaningful alt text; use empty alt text for purely decorative images.
- Do not encode meaning by color alone.
- Provide visible keyboard focus for interactive content.
- Under `prefers-reduced-motion: reduce`, disable nonessential transitions and animations.

## Final Browser QA

Inspect every slide and verify:

- No horizontal or vertical overflow inside the 16:9 stage.
- No clipped descenders, orphaned headings, collisions, or content beneath controls.
- No unresolved placeholder text, broken asset paths, or empty visual containers.
- Slide count and progress are correct after Home, End, direct hash loading, and repeated boundary navigation.
- Arrow keys, Space, PageUp/PageDown, clicks, touch gestures, and fullscreen behave as intended.
- Links and buttons work without unintended slide changes.
- Print preview produces one complete slide per page.
- The browser console has no errors.
- The deck remains understandable with motion disabled.
