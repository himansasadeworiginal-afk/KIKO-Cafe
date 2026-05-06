---
name: Serene Zen Modernism
colors:
  surface: '#f9f9f9'
  surface-dim: '#dadada'
  surface-bright: '#f9f9f9'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f3f3f3'
  surface-container: '#eeeeee'
  surface-container-high: '#e8e8e8'
  surface-container-highest: '#e2e2e2'
  on-surface: '#1a1c1c'
  on-surface-variant: '#4f4445'
  inverse-surface: '#2f3131'
  inverse-on-surface: '#f0f1f1'
  outline: '#817475'
  outline-variant: '#d2c3c4'
  surface-tint: '#71585b'
  primary: '#71585b'
  on-primary: '#ffffff'
  primary-container: '#f8d7da'
  on-primary-container: '#755c5f'
  inverse-primary: '#debfc2'
  secondary: '#51625d'
  on-secondary: '#ffffff'
  secondary-container: '#d2e4de'
  on-secondary-container: '#556661'
  tertiary: '#52625b'
  on-tertiary: '#ffffff'
  tertiary-container: '#d1e3da'
  on-tertiary-container: '#55665e'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#fcdbde'
  primary-fixed-dim: '#debfc2'
  on-primary-fixed: '#281719'
  on-primary-fixed-variant: '#584144'
  secondary-fixed: '#d4e6e0'
  secondary-fixed-dim: '#b9cac5'
  on-secondary-fixed: '#0f1e1b'
  on-secondary-fixed-variant: '#3a4a46'
  tertiary-fixed: '#d5e7dd'
  tertiary-fixed-dim: '#b9cbc2'
  on-tertiary-fixed: '#0f1e19'
  on-tertiary-fixed-variant: '#3a4a43'
  background: '#f9f9f9'
  on-background: '#1a1c1c'
  surface-variant: '#e2e2e2'
typography:
  headline-xl:
    fontFamily: Plus Jakarta Sans
    fontSize: 48px
    fontWeight: '300'
    lineHeight: '1.2'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 32px
    fontWeight: '400'
    lineHeight: '1.3'
  headline-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 24px
    fontWeight: '500'
    lineHeight: '1.4'
  body-lg:
    fontFamily: Be Vietnam Pro
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Be Vietnam Pro
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  label-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 14px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: 0.05em
rounded:
  sm: 0.25rem
  DEFAULT: 0.5rem
  md: 0.75rem
  lg: 1rem
  xl: 1.5rem
  full: 9999px
spacing:
  unit: 8px
  container-padding: 32px
  gutter: 24px
  section-gap: 80px
  element-gap: 16px
---

## Brand & Style

The brand personality is rooted in the concept of "Zen-like serenity"—a peaceful, airy sanctuary that bridges traditional Chinese aesthetics with contemporary minimalism. This design system targets an urban audience seeking a momentary escape through a refined tea and cafe experience.

The visual direction utilizes **Glassmorphism** as its primary structural driver, creating a sense of ethereal layers and lightness. By combining high-transparency "tiles" with significant white space, the interface feels weightless and breathable. Subtle brush-stroke motifs inspired by the provided brand mark are used sparingly as decorative accents or "stamps" to reinforce the heritage without cluttering the modern interface.

## Colors

The palette is anchored by **Soft White (#FDFDFD)** to provide a clean, high-key canvas. The **Cherry Blossom Pink (#F8D7DA)** serves as the primary brand color, used for meaningful highlights and key interactions. 

**Light Accents** are introduced via a muted sage green (#D1E3DD) to represent tea leaves and natural elements, providing a cooling contrast to the warmth of the pink. For text and structural lines, a deep charcoal-green (#7C8D85) is used instead of pure black to maintain a softer, more organic feel.

## Typography

This design system uses **Plus Jakarta Sans** for headlines to provide a soft, rounded, and welcoming character that aligns with the "KIKO" brand mark's geometry. **Be Vietnam Pro** is selected for body copy for its contemporary clarity and slightly wider stance, which aids readability in airy layouts.

To incorporate the "brush-stroke" requirement, specific typographic elements (like the first letter of a section or a signature "stamped" label) should use an SVG mask that applies a subtle distressed edge, mimicking ink on paper without sacrificing the legibility of the modern sans-serif typefaces.

## Layout & Spacing

The layout philosophy follows a **Fixed Grid** model with generous outer margins to create a "contained sanctuary" effect. On desktop, content is centered within a 1200px container.

Rhythm is defined by "The Breathable Gap"—using significantly larger vertical spacing (80px+) between major sections to ensure the Zen aesthetic is maintained. Elements within cards use an 8px base unit, but the overall composition favors asymmetrical balance to reflect traditional Chinese landscape compositions.

## Elevation & Depth

Hierarchy is achieved through **Glassmorphism** and soft environmental shadows. 

1.  **Base Layer:** Solid soft white background.
2.  **Mid Layer (Glass Tiles):** 60% opacity white background with a 20px backdrop-blur. These tiles feature a 1px solid white border at 40% opacity to define the edge.
3.  **Floating Elements:** Buttons and active cards use a very large, diffused shadow (`0px 20px 40px rgba(0, 0, 0, 0.04)`) to create a sense of hovering rather than sitting heavily on the surface.

Avoid hard black shadows; always tint shadows with a touch of the secondary tea-green or cherry pink color to maintain the ethereal atmosphere.

## Shapes

The shape language is primarily **Rounded (0.5rem base)**, creating a "smooth pebble" feel. 

- Large glass tiles use `rounded-xl` (1.5rem) to emphasize the soft, modern aesthetic.
- Interactive elements like buttons utilize a "Squircle" approach rather than a standard geometric radius where possible, blending the organic and the digital.
- Accents may occasionally use a perfectly circular "moon gate" shape for image masks, referencing traditional Chinese architecture.

## Components

### Buttons
Primary buttons are solid Cherry Blossom Pink with white text, using high roundedness. Secondary buttons utilize the glassmorphism style: a transparent blurred background with a subtle border.

### Transparent Tiles (Cards)
The core component of this design system. Used for product displays and menu categories. They must have a backdrop-blur effect and a soft inner glow. Content within should be center-aligned to maintain the Zen balance.

### Input Fields
Minimalist underlines or very soft-tinted containers with no heavy borders. Focus states should be indicated by a gentle color shift to the primary pink rather than a thick outline.

### Brush Accents
A "Stamp" component used as a decorative watermark. It features the brand mark in a low-opacity cherry pink, appearing behind text or in the corner of a glass tile, mimicking a traditional seal.

### Zen Progress Indicators
Instead of standard loaders, use a fading blossom or a slow-pulsing circular ring to maintain the serene user experience during transitions.