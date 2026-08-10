---
name: xhs-figma-card-maker
description: Use when turning Chinese draft content, notes, articles, or Markdown into editable Xiaohongshu/XHS image-text card series in Figma, especially when the user asks to write cards into Figma, continue making numbered pages, use the github tutorial reference style, preserve their text, or create cover/summary/table/Tips/placeholder/process cards.
---

# XHS Figma Card Maker

## Overview

Create editable Xiaohongshu card series in Figma from user-provided Chinese content. Preserve the user's wording while applying the user's approved card language: clean XHS tutorial layouts, the `github实战教程` reference, controlled Markdown styling, and strict post-write validation.

**REQUIRED SUB-SKILLS:** Use `figma:figma-use` before every `use_figma` call. Use `figma:figma-generate-design` when creating or updating full card pages.

## Default Reference

Use the Figma file `github实战教程` as the default visual reference unless the user gives a different reference.

## Workflow

1. Parse the user's content into pages. Default to one card/page for one continuous user-provided draft unless the user explicitly requests multiple cards/pages, gives page breaks, or asks for numbered pages. Do not split one draft into multiple pages merely because it has multiple natural paragraphs. If the user says "第 N 页" or "继续做第 N 页", create/update that numbered card only.
2. Classify each page: plain text, titled text, provided-image, image-placeholder, Tips/quote, table, process/steps, summary, or cover.
3. Write editable Figma layers, not flattened images.
4. Validate after each page with a read-back script:
   - all user text is present,
   - missing parts are empty,
   - missing fonts are empty,
   - body paragraphs are split into separate editable text nodes instead of one large body text node,
   - no unrequested image/placeholder nodes exist,
   - provided image markers such as `图片1` are replaced with the matching attached image,
   - body text is not blue or auto-bolded unless the user explicitly asks for emphasis styling,
   - provided image containers use a pure white background,
   - text stays inside the 1080x1440 frame,
   - page number is correct when present.
5. Report the frame name plus validation result. Keep the report short.

## Figma Rules

Always return created/mutated node IDs from `use_figma` scripts.

Position new pages horizontally to the right of the previous page. Put a cover page at the far left.

Prefer these page names:

- `XHS｜<series-name>｜封面`
- `XHS｜<series-name>｜01｜<short-topic>`
- `XHS｜<series-name>｜02｜<short-topic>`

## Page Type Defaults

- Plain text page: no forced title box, no decorative image, no automatic bold/color.
- Markdown heading page: convert `##` to the light GitHub-reference title block; convert `###` to a smaller subheading.
- Provided-image page: when the user attaches images and marks positions as `图片1`, `图片2`, etc., place those images at the matching marker positions and do not render the marker text. Use a pure white image container/background.
- Image placeholder page: create a real placeholder rectangle only where the content says `图片占位`, `图片占位1`, etc.
- Table page: build a Figma table with editable text cells.
- Tips page: convert `>` content into a Tips/quote frame with a left blue bar.
- Process page: use vertical flow line + circular numbered nodes + arrows. Avoid large rectangular step cards unless the reference or user asks for cards.
- Cover page: use the warm cream/orange editorial card style when appropriate.

## Hard Constraints

- Do not rewrite, summarize, polish, expand, or translate the user's copy unless explicitly asked.
- Do not generate images. Use user-provided images when the content marks an image position; use image placeholders only when the user's text explicitly includes image placeholder language.
- Do not add a title box to a page that has no title or Markdown heading.
- Do not put multiple body paragraphs into one large text node. Split natural paragraphs into separate editable `TEXT` nodes so paragraph spacing can be adjusted manually in Figma.
- Do not interpret the paragraph-node rule as a pagination rule. Natural paragraphs should become separate editable text nodes within the same card unless the user explicitly asks to split them across cards/pages.
- Do not color body text blue or make body text bold by default. The user will choose emphasis manually unless they explicitly ask you to apply emphasis styling.
- Do not automatically style Markdown `**text**` as bold in body copy. Remove the Markdown markers and preserve the emphasized text as normal body text unless the user explicitly asks for bold/emphasis styling.
- For `##` heading title blocks, use the lightweight `github实战教程` standard: short pale-blue rectangle sized to the title, 62px high, near `x=38 y=52`; 8px-wide blue strip about 46px high at `x=50 y=60`; title text near `x=68 y=61`, about 36px with 46px line-height. Do not use a full-width or thick title banner.
- Do not invent extra captions, feature descriptions, or instructional text inside the card.
- Do not hardcode previous run's Figma node IDs into reusable logic.
