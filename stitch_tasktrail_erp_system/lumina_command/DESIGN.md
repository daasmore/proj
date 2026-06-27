---
name: Lumina Command
colors:
  surface: '#11131c'
  surface-dim: '#11131c'
  surface-bright: '#373943'
  surface-container-lowest: '#0c0e17'
  surface-container-low: '#191b24'
  surface-container: '#1d1f29'
  surface-container-high: '#282933'
  surface-container-highest: '#32343e'
  on-surface: '#e1e1ef'
  on-surface-variant: '#bcc9cc'
  inverse-surface: '#e1e1ef'
  inverse-on-surface: '#2e303a'
  outline: '#869396'
  outline-variant: '#3d494c'
  surface-tint: '#58d7f0'
  primary: '#58d7f0'
  on-primary: '#00363f'
  primary-container: '#00a9c1'
  on-primary-container: '#003841'
  inverse-primary: '#006877'
  secondary: '#b6c4fd'
  on-secondary: '#1e2e5d'
  secondary-container: '#364475'
  on-secondary-container: '#a5b3eb'
  tertiary: '#c7c6c9'
  on-tertiary: '#303033'
  tertiary-container: '#9a999c'
  on-tertiary-container: '#313134'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#a5eeff'
  primary-fixed-dim: '#58d7f0'
  on-primary-fixed: '#001f25'
  on-primary-fixed-variant: '#004e5a'
  secondary-fixed: '#dce1ff'
  secondary-fixed-dim: '#b6c4fd'
  on-secondary-fixed: '#061847'
  on-secondary-fixed-variant: '#364475'
  tertiary-fixed: '#e4e2e5'
  tertiary-fixed-dim: '#c7c6c9'
  on-tertiary-fixed: '#1b1b1e'
  on-tertiary-fixed-variant: '#464649'
  background: '#11131c'
  on-background: '#e1e1ef'
  surface-variant: '#32343e'
typography:
  headline-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.02em
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Geist
    fontSize: 20px
    fontWeight: '500'
    lineHeight: 28px
    letterSpacing: 0em
  body-lg:
    fontFamily: Geist
    fontSize: 16px
    fontWeight: '400'
    lineHeight: 24px
    letterSpacing: 0em
  body-md:
    fontFamily: Geist
    fontSize: 14px
    fontWeight: '400'
    lineHeight: 20px
    letterSpacing: 0em
  label-md:
    fontFamily: JetBrains Mono
    fontSize: 12px
    fontWeight: '500'
    lineHeight: 16px
    letterSpacing: 0.05em
  label-sm:
    fontFamily: JetBrains Mono
    fontSize: 10px
    fontWeight: '500'
    lineHeight: 14px
    letterSpacing: 0.08em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: 32px
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 4px
  xs: 4px
  sm: 8px
  md: 16px
  lg: 24px
  xl: 32px
  gutter: 16px
  margin-mobile: 16px
  margin-desktop: 32px
---

## Brand & Style

This design system embodies the "Lumina Command" aesthetic: a high-precision, technical interface designed for mission-critical operations and technical support environments. The brand personality is authoritative, sophisticated, and hyper-functional. It is built for a target audience of technical operators, engineers, and support specialists who require clarity and rapid information processing.

The visual style is **Corporate Modern** with a **Technical** edge. It utilizes deep tonal layering and precise accents to create a sense of focused intelligence. By moving away from vibrant lime and adopting the IAS Support brand palette, the system feels more integrated, enterprise-ready, and calm under pressure. The overall emotional response is one of reliability, expertise, and silent efficiency.

## Colors

The palette is derived directly from the IAS Support brand identity, optimized for a high-performance dark mode environment.

- **Primary (Cyan - #00A9C1):** Used exclusively for high-priority actions, active states, and critical data highlights. It provides the "Lumina" glow against the dark backgrounds.
- **Secondary (Deep Navy - #132352):** Used for structural depth, such as sidebar backgrounds and header areas. It provides a richer, more sophisticated alternative to pure black.
- **Tertiary (Dark Grey - #424245):** Employed for borders, inactive icons, and secondary text, reflecting the industrial hardware feel of the logo.
- **Neutral (Midnight - #0F111A):** The primary canvas color. A deep, desaturated navy-black that reduces eye strain and provides maximum contrast for the cyan accents.

Success, Warning, and Error states should be desaturated to maintain the technical mood, ensuring they don't compete with the brand Cyan for visual attention.

## Typography

The typography system is engineered for maximum legibility in data-dense environments. 

**Geist** is the primary typeface for all UI elements and headlines. Its geometric, developer-friendly proportions ensure clarity at all sizes. **JetBrains Mono** is utilized for labels, metadata, and technical readouts to reinforce the system’s "Command" aesthetic and provide a clear visual distinction for system-generated data.

Text color follows a strict hierarchy:
- **High Emphasis:** #FFFFFF (Pure White) for headlines.
- **Medium Emphasis:** #A1A1AA (Zinc-400) for body text.
- **Low Emphasis:** #424245 (Tertiary) for captions and disabled states.

## Layout & Spacing

This design system uses a **Fluid Grid** based on a 4px baseline. 

- **Desktop:** 12-column grid with 16px gutters and 32px outer margins. Content is organized into modular "Command Tiles."
- **Tablet:** 8-column grid with 16px gutters.
- **Mobile:** 4-column grid with 16px margins. 

The spacing rhythm is tight and intentional, favoring information density over excessive whitespace. Components should utilize `md` (16px) padding for internal containers to maintain a structured, professional feel.

## Elevation & Depth

Hierarchy is achieved through **Tonal Layering** and **Low-Contrast Outlines**. Shadows are avoided to maintain a crisp, digital-first aesthetic.

- **Level 0 (Background):** #0F111A. The base canvas.
- **Level 1 (Surface):** #132352 (Deep Navy). For navigation sidebars or main containers.
- **Level 2 (Cards/Modules):** #1C1E26. A slightly lighter shade of the neutral base to indicate interactivity.
- **Outlines:** All containers use a subtle 1px border (#424245) with 20% opacity to define boundaries without adding visual noise.

Interactivity is signaled via the Primary Cyan (#00A9C1) through subtle inner glows or 2px left-accent borders on active states.

## Shapes

The shape language is "Soft" (0.25rem), leaning toward a more utilitarian and rigid structure. This minimal rounding avoids the playfulness of consumer apps, maintaining the technical "Lumina Command" persona.

- **Buttons & Inputs:** 4px (rounded-md)
- **Large Cards & Panels:** 8px (rounded-lg)
- **Status Indicators:** 2px (rounded-sm) or 0px for a purely industrial look.

## Components

### Buttons
- **Primary:** Solid #00A9C1 (Cyan) with white text. High-contrast, no shadow.
- **Secondary:** Outlined with #00A9C1 at 40% opacity, white text.
- **Ghost:** White text with a #424245 border on hover.

### Input Fields
- Dark background (#0F111A) with a 1px #424245 border.
- Focus state: Border changes to #00A9C1 with a 2px outer glow in the same color (20% opacity).
- Labels use **JetBrains Mono** in all-caps, 10px size.

### Cards & Modules
- Background: #1C1E26.
- Header: Subtle bottom border (1px, #424245).
- Title: Geist, Medium weight, white.

### Chips & Badges
- Small, rectangular with 2px corner radius.
- Use #132352 background with #00A9C1 text for high-visibility status updates.

### Progress Bars
- Track: #424245.
- Indicator: #00A9C1. For critical alerts, the indicator can utilize a subtle pulse animation.