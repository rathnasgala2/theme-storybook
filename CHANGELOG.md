# Changelog

All notable changes to `@rathnasgala2/theme-storybook` are documented here.

## Unreleased

## 4.2.2 - 2026-12-23

- A playing video is no longer grey. The picture rule filtered containers
  (`figure` and the article text), and a filter on a container greys the
  YouTube or Vimeo player inside it. The theme now filters leaves: pictures,
  paragraphs, preformatted text and summaries (plus cards, the hero and the
  article head, which hold no video). Post pictures still follow the
  `media-filter` token; the template keeps the video poster in colour.

## 4.2.1 - 2026-12-23

- Pictures follow the `media-filter` token. Post pictures, covers, frames and
  video posters were greyed by a fixed rule; they now take
  `var(--gala-media-filter)`, which is still grey in this theme, so nothing
  changes for a site that sets nothing. A site whose appearance asks for
  pictures in their own colours (`mediaColor: "original"`, renderer support
  required) gets that token set to none by the template; emoji in post text
  then keep their colour too. Headings, avatars, brand marks, icons and the
  footer stay grey always.

## 4.2.0 - 2026-12-22

- Published to npm for the first time on 2026-12-22 by hand (a package must
  exist before its trusted publisher can be set); every later release
  publishes from the Release workflow.
- First release. The Storybook theme: an e-reader look with the Reader
  composition (library home and listings, book article, biography author page,
  compact header and footer, landscape media, spacious density).
- Paper and ink in light mode, a black screen in dark mode, greys only. State
  colours are ink; words and icons carry state.
- Literata first in the body and display font stacks; the template ships the
  font on reader pages.
- Every radius 0, every shadow none, every duration 0ms, no card border, media
  divider, section rule or page decoration.
- Pictures, frames, emoji, avatars and brand marks render greyscale, also on
  hover (`media-filter`, `media-filter-hover` and a skin rule).
- The `palette` block binds the three seed tokens with follow lists that
  follow no role, so a writer's picked colours change nothing.
- Built against template 4.4.0's styling contract 4.1.0 (`contractVersion`
  `4.1.0`, `templateRange` `^4.4.0`). Needs schemas 3.69.0 and a template that
  renders the Reader layouts.
