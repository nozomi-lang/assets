<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/nozomi-wordmark-dark.svg">
  <img src="logo/nozomi-wordmark.svg" width="360" alt="Nozomi">
</picture>

# Nozomi brand assets

**Ascending Kawasemi** is Nozomi’s kingfisher in flight. Use the horizontal wordmark where the name needs to appear and the standalone bird where space is tight. All artwork is self-contained SVG, including the lettering.

| Light | Dark | Pitch black |
| :---: | :---: | :---: |
| <img src="icons/avatar-light.svg" width="160" alt="Indigo on mist"> | <img src="icons/avatar-dark.svg" width="160" alt="Blue on navy"> | <img src="icons/avatar-black.svg" width="160" alt="Ice blue on black"> |
| [Mark](logo/nozomi-mark.svg) · [Wordmark](logo/nozomi-wordmark.svg) · [Avatar](icons/avatar-light.svg) | [Mark](logo/nozomi-mark-dark.svg) · [Wordmark](logo/nozomi-wordmark-dark.svg) · [Avatar](icons/avatar-dark.svg) | [Mark](logo/nozomi-mark-black.svg) · [Avatar](icons/avatar-black.svg) |

## Palette

Nozomi’s colours are built around **Aizome Indigo** and **Sunrise Vermilion**, tying together three parts of the language’s identity:

- **Aizome Indigo (`#1B365D`) & Shinkansen Blue (`#2E5A94`):** Inspired by traditional Japanese *aizome* indigo dye and the signature blue livery of the Tokaido Shinkansen. It feels calm, fast, and deliberate—and stays clear of the oranges (Rust, OCaml, Zig, Swift), reds (Ruby), purples (Elixir), and bright corporate tech-blues already crowded across developer tools.
- **Sunrise Vermilion (`#E05A47`):** Drawn from the real *kawasemi* kingfisher’s vivid chest and the warmth of *Nozomi* (“hope”). Used as a single restrained accent so it gives the cool indigo warmth and energy without turning noisy.
- **Lifted Dark & Pitch-Black Variants (`#508AD1` / `#599AFF`):** Deep indigo loses its beak and tail silhouette against dark editors (`#0B1120`) and pitch-black OLED terminals (`#000000`). The dark and pitch-black marks step up body luminance and add bright sky-ice leading-edge highlights (`#D5ECFF` / `#EAF9FF`) with a warmer coral-vermilion breast (`#FF8168` / `#FF9177`) so the full bird stays sharp on every surface.
- **Mist (`#F8FAFC`) & Ink (`#0F172A`):** Neutral paper and ink tones for light-mode backgrounds and lettering.

| Role | Light | Dark | Pitch black | Monochrome |
| --- | --- | --- | --- | --- |
| Surface | `#F8FAFC` | `#0B1120` or `#111827` | `#000000` | Contrasting paper or screen |
| Body | `#1B365D` | `#508AD1` | `#599AFF` | `#000000` or `#FFFFFF` |
| Wing gradient | `#528CCE` → `#2E5A94` | `#A1D3FF` → `#649FE3` | `#B3E4FF` → `#6FB1FF` | Same as body |
| Leading edge | `#74A8DF` | `#D5ECFF` | `#EAF9FF` | Same as body |
| Vermilion breast | `#E05A47` | `#FF8168` | `#FF9177` | Same as body |
| Lettering | `#0F172A` | `#F8FAFC` | Use dark wordmark | Same as body |

## One-colour artwork

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="logo/nozomi-wordmark-mono-white.svg">
  <img src="logo/nozomi-wordmark-mono-black.svg" width="240" alt="Nozomi in one colour">
</picture>

Use [black](logo/nozomi-mark-mono-black.svg) on light surfaces and [white](logo/nozomi-mark-mono-white.svg) on dark ones. Matching wordmarks are available in [black](logo/nozomi-wordmark-mono-black.svg) and [white](logo/nozomi-wordmark-mono-white.svg). The [ink stamp](logo/nozomi-mark-mono-ink.svg) matches the light wordmark’s `#0F172A` lettering.

## Small icons

| Preview | Asset | Use |
| --- | --- | --- |
| <img src="icons/nz-file.svg" width="16" alt=""> | [Source](icons/nz-file.svg) | Filled bird for `.nz` files |
| <img src="icons/nzi-file.svg" width="16" alt=""> | [Interface](icons/nzi-file.svg) | Outlined bird for `.nzi` files |
| <img src="icons/favicon.svg" width="16" alt=""> | [Favicon](icons/favicon.svg) | Adapts to the browser’s colour scheme |

Serve the favicon as SVG to preserve its dark-mode rule.

```html
<link rel="icon" type="image/svg+xml" href="/icons/favicon.svg">
```

## Placement

- Choose the artwork for the surface directly behind it. Use the pitch-black mark on OLED and terminal backgrounds.
- Leave at least one eighth of the mark’s width clear on every side. Keep the original proportions, colours and flight angle.
- Use the bird alone at 16 px. Give the horizontal wordmark at least 96 px of width for comfortable reading.
- Upload the full 512 × 512 avatar square. Its padding accommodates circular crops. For PNG-only services, export the full square without trimming.

## License

The Nozomi name and artwork are © Leon Mamić. You may use and share the unmodified artwork to refer to Nozomi, for example in articles, talks, videos, editor plugins and projects that use the language. You may resize it and convert it to other file formats.

Please don't change the artwork, use it as the logo of your own project or product, or suggest that Nozomi made or endorses your work. For anything else, ask first by opening an issue.
