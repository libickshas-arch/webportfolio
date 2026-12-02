---
name: Curated Sketchbook
colors:
  surface: '#faf9f6'
  surface-dim: '#dbdad7'
  surface-bright: '#faf9f6'
  surface-container-lowest: '#ffffff'
  surface-container-low: '#f4f3f1'
  surface-container: '#efeeeb'
  surface-container-high: '#e9e8e5'
  surface-container-highest: '#e3e2e0'
  on-surface: '#1a1c1a'
  on-surface-variant: '#444748'
  inverse-surface: '#2f312f'
  inverse-on-surface: '#f2f1ee'
  outline: '#747878'
  outline-variant: '#c4c7c7'
  surface-tint: '#5f5e5e'
  primary: '#0b0c0c'
  on-primary: '#ffffff'
  primary-container: '#222222'
  on-primary-container: '#8a8989'
  inverse-primary: '#c8c6c5'
  secondary: '#715d00'
  on-secondary: '#ffffff'
  secondary-container: '#fcde74'
  on-secondary-container: '#766100'
  tertiary: '#220000'
  on-tertiary: '#ffffff'
  tertiary-container: '#43100a'
  on-tertiary-container: '#c27468'
  error: '#ba1a1a'
  on-error: '#ffffff'
  error-container: '#ffdad6'
  on-error-container: '#93000a'
  primary-fixed: '#e5e2e1'
  primary-fixed-dim: '#c8c6c5'
  on-primary-fixed: '#1b1c1c'
  on-primary-fixed-variant: '#474746'
  secondary-fixed: '#ffe178'
  secondary-fixed-dim: '#e2c55e'
  on-secondary-fixed: '#231b00'
  on-secondary-fixed-variant: '#554500'
  tertiary-fixed: '#ffdad5'
  tertiary-fixed-dim: '#ffb4a8'
  on-tertiary-fixed: '#3a0a05'
  on-tertiary-fixed-variant: '#72342b'
  background: '#faf9f6'
  on-background: '#1a1c1a'
  surface-variant: '#e3e2e0'
typography:
  display-lg:
    fontFamily: Syne
    fontSize: 56px
    fontWeight: '700'
    lineHeight: 64px
    letterSpacing: -0.03em
  display-lg-mobile:
    fontFamily: Syne
    fontSize: 36px
    fontWeight: '700'
    lineHeight: 44px
    letterSpacing: -0.02em
  display-md:
    fontFamily: Syne
    fontSize: 40px
    fontWeight: '600'
    lineHeight: 48px
    letterSpacing: -0.02em
  display-md-mobile:
    fontFamily: Syne
    fontSize: 28px
    fontWeight: '600'
    lineHeight: 36px
    letterSpacing: -0.01em
  headline-lg:
    fontFamily: Syne
    fontSize: 32px
    fontWeight: '600'
    lineHeight: 40px
    letterSpacing: -0.01em
  headline-sm:
    fontFamily: Syne
    fontSize: 22px
    fontWeight: '500'
    lineHeight: 30px
  body-lg:
    fontFamily: Plus Jakarta Sans
    fontSize: 18px
    fontWeight: '400'
    lineHeight: 28px
  body-md:
    fontFamily: Plus Jakarta Sans
    fontSize: 15px
    fontWeight: '400'
    lineHeight: 24px
  body-sm:
    fontFamily: Plus Jakarta Sans
    fontSize: 13px
    fontWeight: '400'
    lineHeight: 20px
  annotation-lg:
    fontFamily: Caveat
    fontSize: 26px
    fontWeight: '600'
    lineHeight: 30px
    letterSpacing: 0.01em
  annotation-md:
    fontFamily: Caveat
    fontSize: 20px
    fontWeight: '500'
    lineHeight: 24px
  label-ui:
    fontFamily: Plus Jakarta Sans
    fontSize: 12px
    fontWeight: '600'
    lineHeight: 16px
    letterSpacing: 0.05em
rounded:
  sm: 0.125rem
  DEFAULT: 0.25rem
  md: 0.375rem
  lg: 0.5rem
  xl: 0.75rem
  full: 9999px
spacing:
  gutter: 1.5rem
  gutter-mobile: 1rem
  margin: 3rem
  margin-mobile: 1.25rem
  space-xs: 0.25rem
  space-sm: 0.5rem
  space-md: 1rem
  space-lg: 1.75rem
  space-xl: 3rem
---

## Brand & Style

This design system bridges high-end contemporary editorial curation with the intimate, tactile atmosphere of an artist's personal studio sketchbook. It serves visionary visual artists, creative directors, illustrators, and design studios seeking to present completed masterpieces alongside raw process, thumbnails, and personal musings without descending into clutter.

The aesthetic philosophy is **Editorial Tactile Minimalism**:
- **Atmospheric Canvas:** Clean, intentional whitespace serves as textured museum-grade paper, framing work with dignity.
- **Physical Authenticity:** Structural discipline is offset by expressive studio artifacts—subtle deckled edges, semi-translucent washi tape tabs, organic stroke flourishes, and spontaneous hand-noted marginalia.
- **Controlled Playfulness:** Micro-interactions evoke physical exploration (smooth page turns, organic hover tilts, sketch reveal toggles), grounded by strict underlying typographic alignment.

## Colors

The palette balances foundational archival neutrals with expressive pigment accents reminiscent of studio gouache, colored pencil, and masking tape:

- **Ink Black (`#222222`):** Primary ink for high-contrast typographic hierarchy, architectural dividing rules, and vector iconography.
- **Paper White (`#FAF9F6`):** Foundational canvas tone, offering a warm, tactile cotton-rag alternative to stark digital white.
- **Warm Grey (`#D8D5CE`):** Secondary structural neutral for borders, empty states, ruled gridlines, and inactive surface backing.
- **Butter Yellow (`#F5D76E`):** Accent tone designated for washi tape tabs, marker highlights, alert notes, and tactile primary interaction cues.
- **Muted Coral (`#F29C8F`):** Expressive warmth used for studio comments, critique callouts, tags, and interactive hover states.
- **Soft Sky Blue (`#A9D6E5`):** Calming tint for sketch draft overlays, technical process annotations, and secondary chips.
- **Pastel Lavender (`#C8B8E8`):** Editorial nuance reserved for conceptual tags, archival category badges, and experimental project anchors.

Apply color through intentional spot placement—reserve vibrant pastels for tactile details while keeping 85% of the viewport anchored in Paper White, Warm Grey, and Ink Black.

## Typography

The typographic tension relies on the interplay between three distinct voices:

1. **Structural Headings (Syne):** Architectural, sculptured, and forward-looking. Syne establishes high-end gallery confidence with distinct modernist character cuts in Display and Headline levels.
2. **Editorial Body (Plus Jakarta Sans):** Highly legible, humanistic geometric sans-serif that ensures long-form project case studies and artist statements remain effortless to read across all display densities.
3. **Studio Marginalia (Caveat):** Organic handwritten script dedicated strictly to human notes, process observations, dimension marks, doodle captions, and directional arrows. Never use Caveat for functional UI buttons, form inputs, or navigational links.

## Layout & Spacing

The layout model pairs a disciplined 12-column dynamic grid with organic asymmetrical offset modules:

- **Desktop (1200px+):** 12-column grid, `margin: 3rem`, `gutter: 1.5rem`. Portfolio hero grids leverage alternating 7-column feature plates paired with 5-column sketchbook notes and thumbnail process strips.
- **Tablet (768px - 1199px):** 8-column grid, `margin: 2rem`, `gutter: 1.25rem`. Annotation overlays collapse from absolute lateral margins into integrated contextual callout blocks.
- **Mobile (Under 768px):** 4-column fluid stack, `margin: 1.25rem`, `gutter: 1rem`. Generous vertical spacing (`space-xl`) prevents visual collision between handwritten accents and artwork images.

Rhythm is maintained via consistent four-point increments, allowing negative space around featured artwork to breathe like wide physical matte board borders.

## Elevation & Depth

Visual depth avoids generic drop shadows, deriving dimension instead from physical paper layering and studio mechanics:

- **Surface Tiers:** Layer 0 is the Paper White canvas (`#FAF9F6`). Layer 1 comprises pinned sketch cards and sketchbook spreads (`#FFFFFF`). Layer 2 holds sticky notes, color swatches, and floating tool palettes.
- **Shadow Signature:** Shadows represent natural ambient raking light. Surfaces utilize soft, diffused double shadows tinted with ink undertones: `0 4px 20px -2px rgba(34, 34, 34, 0.06), 0 2px 6px -1px rgba(34, 34, 34, 0.04)`.
- **Washi & Tape Effects:** Floating cards, photos, and sketch sheets feature semi-opaque washi tape overlays (`rgba(245, 215, 110, 0.75)` or `#A9D6E5` at 70% opacity) positioned across corners with subtle 1-degree rotation offsets.
- **Torn & Raw Edges:** Section dividers and slide-in drawer containers utilize subtle torn-paper alpha mask contours rather than harsh hairline rules.

## Shapes

The design system embraces a **Soft (`1`)** shape base, mirroring traditional trimmed art boards and cold-press paper blocks:

- **Base Elements:** Buttons, text fields, and thumbnail containers utilize a disciplined `0.25rem` (4px) corner radius to retain clean editorial boundaries.
- **Interactive Sticky Cards:** `rounded-lg` (`0.5rem`) is applied to detached notes, sketch inspect windows, and dialog overlays.
- **Pill Exceptions:** Washi tape strips, tag chips, and audio/process indicator capsules utilize full-radius pills to contrast against rectilinear paper plates.
- **Organic Micro-Rotations:** Static sketches, tape accents, and hand-annotated stickers introduce subtle static rotations (`-1.5deg` to `+1.5deg`) to break digital sterility.

## Components

### Buttons
- **Primary:** Solid Ink Black (`#222222`) fill, Paper White text, `0.25rem` radius, bold `label-ui` typography. On hover, reveals a Butter Yellow (`#F5D76E`) marker underline stroke and shifts upward by `1px`.
- **Secondary (Tape Style):** Butter Yellow background with semi-sheer edges, dark ink label, slight `0.5deg` tilt on hover, micro-shadow.
- **Ghost / Text:** Ink Black text paired with an animated SVG hand-drawn bracket or arrow that extends on hover.

### Chips & Tags
- **Medium / Category:** Pill-shaped capsules filled with Soft Sky Blue (`#A9D6E5`), Pastel Lavender (`#C8B8E8`), or Muted Coral (`#F29C8F`) at 30% tint with a solid 1px border. Font set to uppercase `label-ui`.
- **Annotation Chips:** Hand-circled Caveat tags simulating pencil circles around project release years and client types.

### Cards (Artwork & Sketch Plates)
- **Portfolio Art Card:** Clean off-white surface with a Warm Grey (`#D8D5CE`) 1px border, 16px internal padding, and an offset washi tape accent centered on the top edge. Hover states subtly lift the card and reveal thumbnail study scribbles beneath the final rendering.
- **Process Sticky Note:** Square card styled in Butter Yellow or Muted Coral tint, utilizing `annotation-md` handwriting for studio notes, client feedback, or color formulas.

### Lists
- **Editorial Index:** Minimalist table-free layout separated by delicate dotted pencil rules (`#D8D5CE`).
- **Sketched Bulleted List:** Custom SVG bullet points consisting of hand-drawn asterisks, stars, checkmarks, and mini-smileys drawn in Ink Black stroke.

### Input Fields
- Understated notebook-inspired design: 1.5px baseline border in Warm Grey that transforms to Ink Black with a subtle hand-drawn marker highlight on focus. Placeholder copy is styled in `Plus Jakarta Sans`, while user input appears crisp and high-contrast.

### Checkboxes & Radio Buttons
- Stylized as hand-drawn ink squares and circles. When active, checkboxes display an organic pen checkmark (`✓`) drawn in Ink Black; radio buttons fill with a hand-scribbled inner core.

### Curatorial Embellishments (Custom System Components)
- **Vector Hand-Drawn Flourishes:** Curated SVG library of dynamic connector arrows, margin scribbles, starbursts, and underline waves used to bind case-study imagery directly to textual analysis.