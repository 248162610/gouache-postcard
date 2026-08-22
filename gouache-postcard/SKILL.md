---
name: gouache-postcard
description: Transform user-supplied photos into premium vertical watercolor-and-photography postcard posters using one of two fixed VESPER / RIVERLIGHT prompts. Use when the user asks for 水粉明信片、水彩明信片、VESPER、RIVERLIGHT、a coastal-town dusk poster, or a blue-hour river-city poster, including single-image and batch image editing.
---

# Watercolor Postcard

Create a vertical 2:3 editorial postcard poster from each supplied photo. Preserve the two bundled prompts exactly.

## Workflow

1. Inspect the source photo without modifying it.
2. Select exactly one prompt:
   - Use [coastal-town-at-dusk.md](references/coastal-town-at-dusk.md) for architecture-led scenes, layered rooftops, warm windows, towers, coastline, or warm dusk atmosphere.
   - Use [blue-hour-river-city.md](references/blue-hour-river-city.md) for rivers, promenades, bridges, reflections, skylines, street lights, flowering trees, or cool blue-hour atmosphere.
3. Read the selected prompt in full and pass its entire body verbatim as the image-edit prompt. Do not rewrite, translate, summarize, merge, polish, prepend, or append text.
4. Supply the user's image separately as the edit input. Request a vertical 2:3 output at the highest practical quality.
5. Process batches one image at a time unless the image tool explicitly supports reliable batch editing.
6. Save each result beside the source with a non-destructive suffix such as `_postcard.png`; never overwrite the source.
7. Provide a contact sheet for batches when practical.

## Selection Rules

- Honor an explicit `VESPER`, coastal, or warm-town request by selecting the coastal prompt.
- Honor an explicit `RIVERLIGHT`, river-city, or blue-hour request by selecting the river prompt.
- When neither is explicit, choose from the dominant scene structure, not the file name.
- If a scene fits both, prefer the river prompt when water and reflections dominate; otherwise prefer the coastal prompt.

## Prompt Integrity

Treat the bundled files as immutable prompt assets. Preserve wording, punctuation, capitalization, line breaks, and the original input-image references exactly. The source image is still supplied through the image tool's image-input parameter.

Follow the active image-generation tool's cost, retry, and unknown-request-state safeguards. Do not automatically retry a paid request whose completion state is unknown.
