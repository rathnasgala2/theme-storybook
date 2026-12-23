# @rathnasgala2/theme-storybook

The Storybook presentation theme for Galascribe portable publications
(`@rathnasgala2/template@^4.4.0`): a site that reads like an e-reader. Paper and
ink, nothing in colour, nothing decorated. It is used only when a publication's
own `appearance.theme` names it; the build fallback is
`@rathnasgala2/theme-default`. This package is a **closed, passive file set**:
JSON and CSS only, no JavaScript, no build step, no runtime dependency, no
lifecycle script, no font file.

The template owns the layouts of the Reader composition (a library home and
listings, a book reading view with screen-sized pages) and ships the reading
font, Literata, on reader pages. This theme supplies the 116 tokens and a small
amount of skin CSS.

## Composition

`theme.json` embeds the complete generation-4 Reader composition:

- library home
- book article
- biography author page
- library listings
- compact header and footer
- landscape media
- spacious density

## Files

- `package.json`: exactly `name`, `version`, `license`, `repository`, `files`.
- `theme.json`: validated against `urn:gala:schema:theme-contract:2.0.0`. It
  carries the contract-4 identity and Reader composition, `templateRange`
  (`^4.4.0`), the stylesheet/layer/hook projection, both palettes for all 116
  tokens, asset digests, size budgets, and the generation-4
  `stylingContractDigest`.
- `tokens.css`: generated from `theme.json` by `tokens:generate`. Never edit it
  by hand; `tokens:check` fails if it drifts from `theme.json`.
- `components.css`: a small skin layer that turns pictures, frames, emoji,
  avatars and brand marks grey.
- `print.css`: print rules.
- `LICENSE`, `README.md`.

## Visual character

Light mode is paper (`#e8e6e0`) with near-black ink (`#111111`). Dark mode is a
black screen (`#000000`) with light grey ink (`#dcdcdc`). There is no accent
hue: links, focus, buttons and state colours are ink, and state is carried by
words and icons. Every radius is 0, every shadow is none, every duration is
0ms, and no card, media divider or section rule is drawn. Pictures, covers,
video frames and emoji render greyscale, also on hover. Body text sets in
Literata at 1.0625rem with 1.5 leading and a 34rem measure.

A writer has no colour to choose: the palette block binds the three seed tokens
with follow lists that follow no role, so picked colours change nothing.

## Commands

Node 24.18.0 (see `.nvmrc`). `tooling/` is private and never packed; every gate
lives in `@rathnasgala2/theme-tooling` and is reached through `tooling/run.mjs`.

```sh
GALA_THEME_TOOLING_DIR=../../theme-tooling npm --prefix tooling run tokens:generate
GALA_THEME_TOOLING_DIR=../../theme-tooling npm --prefix tooling run digest:generate
GALA_THEME_TOOLING_DIR=../../theme-tooling npm --prefix tooling run verify
```

Re-run `digest:generate` after editing `theme.json`, `tokens.css`,
`components.css` or `print.css`. It recomputes asset digests and the chain
`fixtureDigest`, `evidenceDigest`, `integrity`.

## Rules

CSS is limited to the root scope and the template's published styling hooks,
contains no `@import`, external `url()`, `outline: none` or script constructs,
and every stylesheet is one `@layer` block matching `theme.json`. Contrast
(WCAG 2.2 AA) is checked for both palettes by `contrast:check`. The shared
tooling README describes each gate.
