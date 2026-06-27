# Mendoza & Santiago — Design System Reference

> **For Claude Design:** This repo is the M&S brand and design reference. Use it when building any UI, page, or component for Mendoza & Santiago. The `ms-hero-slides.html` file contains all design tokens, typography, color palette, and live visual components as working HTML/CSS.

---

## Brand Overview

**Client:** Mendoza & Santiago — multidisciplinary tax, legal, and wealth advisory firm  
**Locations:** Del Valle, CDMX · Los Cabos, BCS  
**Experience:** 25 years  
**Site:** [mendozasantiago.netlify.app](https://mendozasantiago.netlify.app)

### Voice & Copy

- **Core headline:** *"Blindamos tu patrimonio como si fuera el nuestro."*
- **Sub:** *"Asesoría fiscal, legal y patrimonial para empresas y familias con visión de largo plazo."*
- **Key verb:** *blindar* — to shield/protect. This is the brand's core differentiator.
- **Tone:** Authoritative, protective, institutional, long-term, familial. Premium without being cold.
- **Language:** Spanish primary. English secondary.
- **CTA primary:** *"Conoce nuestros servicios"*
- **CTA secondary:** *"Habla con nosotros"*
- **Footer tagline:** *"25 años blindando lo que más importa."*

---

## Color Tokens

```css
:root {
  /* Brand */
  --terracotta:     #CE603E;  /* PRIMARY accent — the M&S orange */
  --terra-mid:      #9B5B3A;  /* darker terracotta for hover/depth */
  --taupe:          #73625B;  /* secondary warm neutral */

  /* Dark surfaces (primary aesthetic) */
  --charcoal:       #0e0e0e;
  --warm-dark:      #14120f;
  --dark-surface:   #111111;
  --dark-surface-2: #1a1a1a;

  /* Light/warm surfaces */
  --bone:           #f4f0e8;  /* primary light text / light bg */
  --bone-dim:       #e8e3d8;
  --warm-off-white: #faf6f0;
  --cream-text:     rgba(244,240,232,0.88);

  /* Neutral */
  --sand:           #8b7d6b;
  --warm-gray:      #a89f91;
  --slate:          #424751;
  --sage-gray:      #828E8B;
  --powder:         #D1DBE5;
  --light-gray:     #E2E2E2;
}
```

**Default aesthetic:** Dark-first — `#0e0e0e` or `#111` backgrounds, `#CE603E` terracotta accent, `#f4f0e8` bone text.  
**Light variant:** `#faf6f0` warm off-white background + `#111111` text (used in editorial/service sections).

---

## Typography

| Role | Font | Weights |
|---|---|---|
| Headlines / Display | **Cormorant Garamond** (also: Garamond self-hosted on live site) | 300, 400, 500, 600, italic |
| Body / UI / Nav / Labels | **Inter** (also: Lato self-hosted on live site) | 300, 400, 500 |

```css
--serif: 'Cormorant Garamond', 'Libre Baskerville', Georgia, serif;
--sans:  'Inter', system-ui, sans-serif;
```

**Pattern:**
- `--serif` for all display headlines, large editorial copy, hero text
- `--sans` for nav, body paragraphs, labels, tags, CTAs, UI chrome
- Headlines are typically `font-weight: 300–400` (light/regular) for elegance — NOT bold
- Uppercase labels use `letter-spacing: 0.14–0.2em`

---

## Core UI Patterns

### Tag / Eyebrow Label
```css
.ms-tag {
  font-family: var(--sans);
  font-size: 10px;
  font-weight: 400;
  letter-spacing: 0.16em;
  text-transform: uppercase;
  color: var(--terracotta);
  margin-bottom: 20px;
}
```

### Headline
```css
.ms-headline {
  font-family: var(--serif);
  font-weight: 300;
  line-height: 1.05–1.1;
  color: var(--bone);
  font-size: clamp(48px, 6vw, 96px); /* scale to context */
}
```

### Subtext / Body
```css
.ms-sub {
  font-family: var(--sans);
  font-size: 15–17px;
  line-height: 1.7;
  color: var(--cream-text); /* rgba(244,240,232,0.88) */
  max-width: 480–540px;
}
```

### Divider Accent
```css
.divider-terra {
  width: 32px;
  height: 2px;
  background: var(--terracotta);
  margin-bottom: 24px;
}
```

### CTA Buttons
```css
/* Primary */
.cta-primary {
  background: var(--terracotta);
  color: var(--bone);
  font-family: var(--sans);
  font-size: 12–13px;
  font-weight: 500;
  letter-spacing: 0.1em;
  text-transform: uppercase;
  padding: 15–18px 36–44px;
  border: none;
  cursor: pointer;
}

/* Ghost */
.cta-ghost {
  background: transparent;
  color: var(--bone);
  border: 1px solid rgba(244,240,232,0.25);
  /* same font/sizing as primary */
}
```

---

## Services (9)

| Service | Image |
|---|---|
| Fiscal | `fiscal.webp` |
| Legal & Litigio | `legal-litigio.webp` |
| Auditoría | `auditoria.webp` |
| Impuestos | `impuestos.webp` |
| Patrimonial | `patrimonial.webp` |
| Patrimonio & Family Office | `family-office.webp` |
| Estructura Empresarial | `estructura-empresarial.webp` |
| Consultoría de Negocios | `consultoria-negocios.webp` |
| Administración Operativa | `administracion-operativa.webp` |

Base URL: `https://mendozasantiago.netlify.app/public/images/services/<filename>`

---

## Logo Assets

Base URL: `https://mendozasantiago.netlify.app/public/images/logos/`

- `ms-wordmark-white.webp` — full wordmark, white (for dark surfaces)
- `ms-wordmark-black.webp` — full wordmark, black (for light surfaces)
- `ms-monogram-white.webp` — M&S monogram mark, white
- `ms-monogram-black.webp` — M&S monogram mark, black

---

## Hero Slide Deck (`ms-hero-slides.html`)

7-slide presentation showing hero direction options. Each slide uses the full M&S design language with live WebGL backgrounds. Open in browser — keyboard arrows to navigate.

| Slide | Name | Effect |
|---|---|---|
| 1 | Strands | Animated silk strands, terracotta palette, WebGL |
| 2 | Diagonal Slash | Split image layout, dark/editorial |
| 3 | Cinematic Center | Full-bleed photo, centered glass card |
| 4 | Magazine Light | White editorial split, image right |
| 5 | Top Float — GradientBlinds | WebGL gradient blinds, cursor-interactive spotlight |
| 6 | SideRays | WebGL light rays, headline left / service image right |
| 7 | Beams | Three.js light beams, dark cinematic |

---

## Design Rules

1. **Terracotta is the only color accent** — never introduce secondary accent colors
2. **Headlines are light weight** — `font-weight: 300` is more M&S than `700`
3. **Dark-first** — default to dark surfaces; light only for editorial contrast sections
4. **No emoji, no playful language** — tone is institutional and trust-building
5. **Spacing is generous** — section padding `80–120px`, content max-width `540–620px`
6. **The divider (`--terracotta`, 32×2px) always precedes the headline** — it's the brand's visual breath
