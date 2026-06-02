---
name: Cloud Native Technical System
colors:
  surface: '#0e1418'
  surface-dim: '#0e1418'
  surface-bright: '#343a3f'
  surface-container-lowest: '#090f13'
  surface-container-low: '#161c21'
  surface-container: '#1a2025'
  surface-container-high: '#242b2f'
  surface-container-highest: '#2f363a'
  on-surface: '#dde3e9'
  on-surface-variant: '#c3c6d6'
  inverse-surface: '#dde3e9'
  inverse-on-surface: '#2b3136'
  outline: '#8d909f'
  outline-variant: '#434654'
  surface-tint: '#b2c5ff'
  primary: '#b2c5ff'
  on-primary: '#002b73'
  primary-container: '#326ce5'
  on-primary-container: '#faf9ff'
  inverse-primary: '#0b56cf'
  secondary: '#c2c7d0'
  on-secondary: '#2c3138'
  secondary-container: '#42474f'
  on-secondary-container: '#b1b5bf'
  tertiary: '#c3c6cf'
  on-tertiary: '#2d3137'
  tertiary-container: '#6f737b'
  on-tertiary-container: '#f9f9ff'
  error: '#ffb4ab'
  on-error: '#690005'
  error-container: '#93000a'
  on-error-container: '#ffdad6'
  primary-fixed: '#dae2ff'
  primary-fixed-dim: '#b2c5ff'
  on-primary-fixed: '#001848'
  on-primary-fixed-variant: '#0040a1'
  secondary-fixed: '#dee2ec'
  secondary-fixed-dim: '#c2c7d0'
  on-secondary-fixed: '#171c23'
  on-secondary-fixed-variant: '#42474f'
  tertiary-fixed: '#dfe2eb'
  tertiary-fixed-dim: '#c3c6cf'
  on-tertiary-fixed: '#181c22'
  on-tertiary-fixed-variant: '#43474e'
  background: '#0e1418'
  on-background: '#dde3e9'
  surface-variant: '#2f363a'
typography:
  headline-xl:
    fontFamily: Geist
    fontSize: 48px
    fontWeight: '700'
    lineHeight: '1.1'
    letterSpacing: -0.02em
  headline-lg:
    fontFamily: Geist
    fontSize: 32px
    fontWeight: '600'
    lineHeight: '1.2'
    letterSpacing: -0.01em
  headline-lg-mobile:
    fontFamily: Geist
    fontSize: 28px
    fontWeight: '600'
    lineHeight: '1.2'
  headline-md:
    fontFamily: Geist
    fontSize: 24px
    fontWeight: '600'
    lineHeight: '1.3'
  body-lg:
    fontFamily: Inter
    fontSize: 18px
    fontWeight: '400'
    lineHeight: '1.6'
  body-md:
    fontFamily: Inter
    fontSize: 16px
    fontWeight: '400'
    lineHeight: '1.6'
  code-sm:
    fontFamily: JetBrains Mono
    fontSize: 14px
    fontWeight: '400'
    lineHeight: '1.5'
  label-caps:
    fontFamily: Geist
    fontSize: 12px
    fontWeight: '700'
    lineHeight: '1'
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  base: 8px
  xs: 4px
  sm: 12px
  md: 24px
  lg: 48px
  xl: 80px
  container-max: 1200px
  gutter: 24px
---

## Brand & Style
The design system is engineered for a technical, educational environment focused on orchestration and containerization. The brand personality is precise, authoritative, and sophisticated, aiming to reduce the cognitive load of complex technical concepts.

The visual style follows a **Modern Corporate** aesthetic with **Minimalist** and **Developer-centric** influences. It utilizes a "Dark Mode First" philosophy to align with developer environments, featuring clean lines, purposeful whitespace, and subtle atmospheric gradients that suggest the vastness of cloud infrastructure. The interface should feel like a high-end command center: reliable, structured, and performant.

## Colors
This design system uses a high-contrast dark palette optimized for long-form technical reading and code inspection. 

- **Primary (Kubernetes Blue):** Used for primary actions, active states, and brand-critical highlights.
- **Secondary & Tertiary (Deep Blues):** These define the surface hierarchy. Tertiary (#0d1117) is the canvas background, while Secondary (#161b22) is used for elevated containers like cards and sidebars.
- **Neutral:** A range of cool whites and grays used for typography and icons to ensure AA/AAA accessibility.
- **Accents:** Subtle blue glows and gradients are used sparingly to indicate "connectedness" or "cloud flow" within diagrams and headers.

## Typography
The typography strategy prioritizes legibility and technical precision.

- **Headlines:** Use **Geist** for its modern, geometric construction and "tech-native" feel. It should be used for all major section headers and UI labels.
- **Body:** Use **Inter** for all prose and educational content. Its high x-height and systematic design make it ideal for reading technical documentation.
- **Code Snippets:** All technical explanations and terminal examples must use **JetBrains Mono**. This font provides clear distinction between similar characters (e.g., 0 and O, l and 1), which is vital for YAML and CLI examples.

## Layout & Spacing
The layout follows a **12-column fluid grid** for desktop, transitioning to a **4-column grid** for mobile. 

- **Vertical Rhythm:** Use an 8px-based spacing system to ensure consistency. 
- **Content Width:** Technical documentation should be constrained to a max-width of 800px within the main container to maintain an optimal line length for readability.
- **Breakpoints:** 
  - Mobile: < 768px (Sidebars collapse into a hamburger menu).
  - Tablet: 768px - 1024px (Sidebars become narrow or icon-only).
  - Desktop: > 1024px (Standard 12-column layout).

## Elevation & Depth
In this dark-themed environment, depth is communicated through **Tonal Layering** rather than traditional shadows.

1.  **Level 0 (Canvas):** `#0d1117` — The lowest background layer.
2.  **Level 1 (Card/Section):** `#161b22` — Used for content blocks, feature cards, and code editors. These should feature a 1px border of `#30363d`.
3.  **Level 2 (Popovers/Modals):** `#1c2128` — The highest tier, featuring a subtle outer glow of the primary color (opacity 10%) to suggest it is floating above the infrastructure.

Avoid heavy drop shadows. Instead, use thin, high-contrast borders and slightly lighter background fills to create separation.

## Shapes
The shape language is **Soft (Level 1)**. 

Elements use a consistent 4px (`0.25rem`) corner radius. This choice maintains a "precision-engineered" look that feels professional and technical, avoiding the playfulness of large radii while feeling more modern than sharp 0px corners. 

- **Buttons & Inputs:** 4px radius.
- **Feature Cards & Code Blocks:** 8px (`rounded-lg`) for a slightly more defined container feel.
- **Status Indicators:** Icons and small badges remain circular to contrast against the rectangular grid.

## Components
- **Buttons:** Primary buttons use the accent gradient with white text. Secondary buttons use a ghost style (transparent fill, `#30363d` border) with a blue hover state.
- **Feature Cards:** Use the `#161b22` background. Features an icon in the top-left (Primary Blue) and a subtle 1px top-border gradient to draw the eye.
- **Code Snippets:** Housed in a dark container with a "copy" button in the top right. Syntax highlighting should follow a "Night Owl" or "GitHub Dark" color scheme. Line numbers are recommended for educational clarity.
- **Status Chips:** Small, low-saturation badges (e.g., "Stable", "Beta", "v1.28") using a subtle background tint of the status color (Green for stable, Yellow for beta).
- **In-line Alerts:** Used for "Notes" or "Warnings" in technical text. Use a vertical left-border accent rather than a full background fill to keep the layout clean.
- **Progress Steps:** Used for tutorials; a vertical line connecting circular nodes to represent a deployment pipeline or a learning path.