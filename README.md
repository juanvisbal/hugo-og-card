# hugo-og-card

Generate 1200×630 Open Graph preview cards at **Hugo build time** — no runtime API calls, no headless browser, no external service.

Uses Hugo's built-in `images.Filter` and `images.Text` to render text over a background PNG. The result is a fingerprinted card image served immutably.

## Why

Most static sites that want social preview cards (OG image) either:
- Use a placeholder or no card
- Generate one via a headless browser at deploy time (slow, brittle)
- Embed a browser-screenshot service at request time (slow, costs money, privacy leak)

This plugin generates the card during `hugo` itself, as a Hugo resource. The card is a static file with a content-hash URL.

## What comes out

```
1200×630 PNG with:
  ┌──────────────────────────────────────┐
  │  Site title                          │
  │                                      │
  │  Post title or excerpt text          │
  │                                      │
  │  (up to 4 lines, word-wrapped)       │
  │                                      │
  │  juanvisbal.com                      │
  └──────────────────────────────────────┘
```

## Usage

```hugo
{{- $ogImage := "" }}
{{- if $blog }}{{ $ogImage = partial "og-card/first-image.html" . }}{{ end }}
{{- if not $ogImage }}{{ $ogImage = partial "og-card/og-card.html" . }}{{ end }}
<meta property="og:image" content="{{ $ogImage | absURL }}" />
```

The card template automatically:
- Picks the post's first photo if available (from `first-image.html`)
- Falls back to the text card if no photo exists
- Handles `prefers-reduced-motion` (the template uses system fonts, so no animation is involved)

## Customization

| Variable | Location | Default |
|---|---|---|
| Background image | `assets/og/base.png` | 1200×630 PNG with Memoji |
| Primary font (bold) | `assets/fonts/JetBrainsMono-Bold.ttf` (SIL OFL) | JetBrains Mono Bold 56px |
| Secondary font (regular) | `assets/fonts/JetBrainsMono-Regular.ttf` (SIL OFL) | JetBrains Mono Regular 40px/46px |
| Title color | Hardcoded `#000000` in the template | Black |
| Domain color | Hardcoded `#6b6b6b` in the template | Gray |

Replace the background, fonts, and colors by editing `og-card.html`.

## Font license

JetBrains Mono is © 2020 JetBrains. Licensed under the [SIL Open Font License](https://scripts.sil.org/OFL). See `assets/fonts/OFL-JetBrainsMono.txt` in the [upstream repository](https://github.com/JetBrains/JetBrainsMono).

## Requirements

- Hugo ≥ 0.143.0 (for `images.Filter` and `images.Text`)
