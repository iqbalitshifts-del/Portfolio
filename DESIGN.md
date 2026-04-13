# Design System Specification: The Architectural Strategist

## 1. Overview & Creative North Star
**Creative North Star: "The Editorial Blueprint"**
This design system rejects the "template" aesthetic in favor of a high-end editorial experience. For a Digital Growth Strategist, the UI must communicate two things: absolute structural clarity and premium intentionality. We achieve this through "The Editorial Blueprint" approach—using generous whitespace as a functional element rather than a void, and employing a strict typographic hierarchy that mirrors a high-end business journal. 

The layout should break the rigid 12-column grid through intentional asymmetry. Overlap elements slightly (e.g., a high-contrast image overlapping a surface-container) to create a sense of bespoke craftsmanship. The goal is to feel "global" and "calm," where every pixel serves a strategic purpose.

---

## 2. Colors & Tonal Depth
The palette is rooted in pure whites and deep near-blacks, utilizing a sophisticated Material Design tonal scale to create depth without visual noise.

### The Palette (Core Tokens)
- **Background:** `#fcf8f8` (Base canvas)
- **Primary:** `#004ac6` (Strategic action)
- **Primary Container:** `#2563eb` (Interactive vibrancy)
- **On-Surface:** `#1c1b1b` (Primary text contrast)
- **On-Surface Variant:** `#434655` (Secondary/Muted text)
- **Surface Container Lowest:** `#ffffff` (Elevated elements/Cards)
- **Surface Container Low:** `#f6f3f2` (Section subtle shifts)

### The "No-Line" Rule
Explicitly prohibit the use of 1px solid borders for sectioning or containment. Traditional lines clutter the "Architectural" feel. Boundaries must be defined solely through:
1. **Background Color Shifts:** A `surface-container-low` section sitting against a `surface` background.
2. **Generous Padding:** Using white space as a structural divider.

### Surface Hierarchy & Nesting
Treat the UI as a series of physical layers. To create depth:
- **Base Layer:** `surface`
- **Section Layer:** `surface-container-low`
- **Component Layer (Cards/Modals):** `surface-container-lowest` (#FFFFFF)
This nesting creates a soft, natural lift that feels architectural rather than digital.

### The "Glass & Gradient" Rule
To add "soul" to the minimalism:
- **Glassmorphism:** Use `surface_container_lowest` at 80% opacity with a `20px` backdrop-blur for floating navigation bars or sticky headers.
- **Signature Gradients:** For primary CTAs, use a subtle linear gradient from `primary` (#004ac6) to `primary_container` (#2563eb) at a 135-degree angle. This prevents the "flat" look and adds professional polish.

---

## 3. Typography
The system utilizes **Inter** exclusively. The character of this system comes from extreme scale contrast and generous letter-spacing.

- **Display (Large/Medium):** 3.5rem / 2.75rem. Set with `-0.02em` letter-spacing and `1.1` line-height. These are your "hooks."
- **Headlines:** 2rem to 1.5rem. Set with `+0.05em` letter-spacing in All Caps for sub-headers to create an authoritative, global feel.
- **Body (Large/Medium):** 1rem / 0.875rem. Use `on-surface-variant` (#434655) for long-form reading to reduce eye strain and maintain the "calm" aesthetic.
- **Labels:** 0.75rem. Always bold or medium weight with `+0.1em` letter-spacing.

---

## 4. Elevation & Depth
We convey hierarchy through **Tonal Layering** rather than traditional structural lines or heavy shadows.

- **The Layering Principle:** Depth is achieved by stacking. Place a `surface-container-lowest` card on a `surface-container-low` background. This creates a "paper-on-desk" effect.
- **Ambient Shadows:** When a float is required (e.g., a primary dropdown), use a "Strategic Glow":
    - Blur: 32px | Opacity: 4% | Color: `on-surface` (#1c1b1b).
    - This mimics natural light, avoiding the dated "drop shadow" look.
- **The "Ghost Border" Fallback:** If a border is required for accessibility (e.g., input fields), use the `outline-variant` token at **15% opacity**. High-contrast borders are strictly forbidden.

---

## 5. Components

### Buttons
- **Primary:** Background: `primary_container` (#2563eb); Text: `on_primary` (#ffffff). Shape: `0.25rem` (Subtle radius). Padding: `12px 24px`. 
- **Tertiary (Ghost):** No background. `primary` text. Use a `+0.05em` letter-spacing on the label.

### Cards
- **Construction:** No borders. Background: `surface-container-lowest`. 
- **Separation:** Use the Spacing Scale (minimum `32px` internal padding) to separate content. Forbid horizontal divider lines; use vertical white space.

### Input Fields
- **Style:** Underline only or "Ghost Border." 
- **Focus State:** Transition the underline to `primary` (#2563eb) with a `2px` thickness. 

### Strategy Chips
- **Style:** `surface-container-high` background with `on-surface-variant` text. 
- **Radius:** `full` (pill shape) to contrast against the sharp structural layout of the rest of the site.

### Data Visualization (Signature Component)
- Use `primary` (#004ac6) for growth metrics.
- Background grids for charts should use `outline_variant` at 10% opacity.

---

## 6. Do's and Don'ts

### Do:
- **Do** use asymmetrical layouts (e.g., a 7-column wide text block offset to the right).
- **Do** use "Editorial Spacing"—double the standard margin between sections to emphasize a "Global" and "Calm" scale.
- **Do** use `surface-container` tiers to group related content.

### Don't:
- **Don't** use 100% black (#000). Always use `on-surface` (#1c1b1b) for a softer, premium feel.
- **Don't** use 1px solid dividers to separate portfolio items. Use a background shift to `surface-container-low`.
- **Don't** use standard "out-of-the-box" blue for links. Use the `primary` token with a `2px` offset underline.
- **Don't** crowd the interface. If a section feels busy, increase the white space by 50%.