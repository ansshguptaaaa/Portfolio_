---
name: Crimson Protocol
colors:
  surface: '#121414'
  surface-dim: '#121414'
  surface-bright: '#38393a'
  surface-container-lowest: '#0d0e0f'
  surface-container-low: '#1a1c1c'
  surface-container: '#1e2020'
  surface-container-high: '#282a2b'
  surface-container-highest: '#333535'
  on-surface: '#e2e2e2'
  on-surface-variant: '#e9bcb9'
  inverse-surface: '#e2e2e2'
  inverse-on-surface: '#2f3131'
  outline: '#b08784'
  outline-variant: '#5f3e3d'
  surface-tint: '#ffb3af'
  primary: '#ffb3af'
  on-primary: '#68000e'
  primary-container: '#ff5357'
  on-primary-container: '#5c000b'
  inverse-primary: '#bf0024'
  secondary: '#e5bcc3'
  on-secondary: '#43292e'
  secondary-container: '#5f4146'
  on-secondary-container: '#d6aeb5'
  tertiary: '#dac0c6'
  on-tertiary: '#3d2c30'
  tertiary-container: '#a28b90'
  on-tertiary-container: '#36252a'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#ffdad8'
  primary-fixed-dim: '#ffb3af'
  on-primary-fixed: '#410006'
  on-primary-fixed-variant: '#930019'
  secondary-fixed: '#ffd9df'
  secondary-fixed-dim: '#e5bcc3'
  on-secondary-fixed: '#2c151a'
  on-secondary-fixed-variant: '#5c3f44'
  tertiary-fixed: '#f7dce2'
  tertiary-fixed-dim: '#dac0c6'
  on-tertiary-fixed: '#26171c'
  on-tertiary-fixed-variant: '#554247'
  background: '#121414'
  on-background: '#e2e2e2'
  surface-variant: '#333535'
typography:
  display-lg:
    fontFamily: Sora
    fontSize: 72px
    fontWeight: '800'
    lineHeight: 80px
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Sora
    fontSize: 48px
    fontWeight: '700'
    lineHeight: 56px
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '700'
    lineHeight: 40px
  headline-md:
    fontFamily: Sora
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
  body-lg:
    fontFamily: Geist
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
  label-mono:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '500'
    lineHeight: 20px
    letterSpacing: 0.05em
  button-text:
    fontFamily: Sora
    fontSize: 16px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.02em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  unit: 8px
  container-max: 1280px
  gutter: 24px
  margin-mobile: 20px
  margin-desktop: 64px
  stack-sm: 12px
  stack-md: 24px
  stack-lg: 48px
  stack-xl: 80px
---

## Brand & Style

The design system is a high-octane, developer-centric aesthetic that blends technical precision with a cinematic "Dark Crimson & Black Neon" atmosphere. It is designed to evoke feelings of elite performance, mystery, and modern craft.

The visual style is a hybrid of **Glassmorphism** and **High-Contrast Neon**. It utilizes deep, atmospheric layering where components appear to float over a dark void, anchored by vibrant crimson light-leaks and sharp, glowing edges. A subtle dot-grid background texture reinforces the technical, "engineered" nature of the portfolio.

**Core Principles:**
- **Atmospheric Depth:** Use transparency and blur to create a sense of three-dimensional space.
- **Electric Precision:** Neon accents should be used sparingly but with high impact to draw attention to interactive elements.
- **Developer-First:** Clean typography and logical layouts ensure the technical content remains the hero.

## Colors

This color palette is optimized for OLED displays and high-impact visual storytelling.

- **The Void (#0a0204):** The foundational background color. It is a near-pure black with a hint of red to maintain warmth.
- **Crimson Surface (#180509):** Used for base layers and cards. This deep maroon provides subtle contrast against the background.
- **Neon Crimson (#ff0033):** The primary action and highlight color. Used for borders, icons, and interactive states.
- **Silver Smoke (#e0e0e0):** The primary text color, providing high legibility without the harshness of pure white.
- **Deep Slate (#4a4a4a):** Used for secondary text and decorative lines to recede into the background.

## Typography

The typography system pairs the geometric, futuristic character of **Sora** for headings with the ultra-clean, technical precision of **Geist** for body copy. 

- **Display & Headlines:** Set in Sora with tight letter-spacing. Use "Neon Glow" text effects (subtle text-shadow) for primary hero statements.
- **Body:** Geist provides exceptional readability for project descriptions and technical resumes.
- **Technical Labels:** Use JetBrains Mono for tags, badges, and code snippets to reinforce the developer persona.
- **Hierarchy:** Maintain high contrast between headlines and body. Headlines should often be uppercase or bold to command attention.

## Layout & Spacing

The layout utilizes a **12-column fluid grid** for desktop and a **4-column grid** for mobile. The philosophy is "Technical Spacing," favoring generous vertical margins to let content breathe and highlight the glow effects.

- **Grid:** Use a fixed-width container for desktop content (1280px) centered in the viewport.
- **Safe Zones:** High-impact imagery or background glows can bleed into the margins, but text and UI controls must remain within the 64px (desktop) or 20px (mobile) safe zones.
- **Dot Grid:** A persistent 24px dot-grid background should be used as a global overlay at 5% opacity to provide a rhythmic anchor for the layout.

## Elevation & Depth

Depth is achieved through **Backdrop Blurs** and **Luminous Borders** rather than traditional shadows.

- **Level 1 (Background):** Pure #0a0204 with the dot-grid texture.
- **Level 2 (Cards/Surface):** Semi-transparent #180509 (70% opacity) with a `blur(12px)` backdrop filter. Borders are 1px wide, using a subtle gradient from #ff0033 (top-left) to transparent.
- **Level 3 (Interactive):** When hovered, cards should increase their backdrop blur and gain a soft crimson outer glow (`box-shadow: 0 0 20px rgba(255, 0, 51, 0.3)`).
- **Overlays:** Modals and tooltips use a more opaque dark surface with a sharp neon crimson stroke.

## Shapes

The design system favors a **Soft (0.25rem)** roundedness to maintain a sharp, professional edge while avoiding the clinical feel of perfectly square corners.

- **Buttons & Inputs:** Use the base 0.25rem (4px) radius.
- **Cards & Large Containers:** Use `rounded-lg` (8px) to soften the large blocks of glass.
- **Badges/Chips:** Use pill-shaped (1rem+) corners to contrast against the structural rigidity of the grid.

## Components

### Buttons
Primary buttons feature a solid Crimson (#ff0033) fill with black text. Secondary buttons are "Ghost" style: transparent fill, 1px crimson border, and a subtle inner glow on hover.

### Glass Pills (Badges)
Used for tech stacks and tags. 1px stroke of #e0e0e0 at 20% opacity, semi-transparent background, and Geist Mono text.

### Portfolio Cards
Cards should have no solid background. Instead, use the glass effect. On hover, the border weight remains 1px but the color shifts from a dim red to the vibrant neon crimson.

### Input Fields
Inputs are dark-themed with a bottom-only border by default. On focus, the border animates to a full surround with a neon glow effect.

### Interactive Form Fields
Labels should use the JetBrains Mono font at a small scale. Use custom crimson-styled radio buttons and checkboxes that "pulse" when selected.

### Scrollbar
Customized scrollbar: track is transparent, thumb is a thin 4px wide neon crimson line with rounded ends.