# Design System Document: The Ancestral Monolith

## 1. Overview & Creative North Star
**Creative North Star: "The Ancestral Monolith"**

This design system moves away from the ephemeral nature of standard web interfaces, leaning instead into a sense of permanence, weight, and history. It is designed to feel like an editorial spread carved into stone. By leveraging a strict 0px border-radius and high-contrast tonal shifts, we evoke the raw, architectural luxury of "The Last Tribe." 

We break the "template" look through **Intentional Asymmetry**. Large, cinematic food photography should frequently break the grid, overlapping with typography and nested containers to create depth. The interface does not sit "on" the screen; it is a series of layered environments—shadowy alcoves and illuminated gold accents—that guide the guest through a premium culinary journey.

## 2. Colors
The palette is a study in shadow and light. We use deep, earthy neutrals to create a sense of "The Void," allowing gold accents to feel like rare artifacts discovered in the dark.

*   **Primary (#e9c176):** Our "Liquid Gold." Use this sparingly for high-impact CTAs, active states, and signature iconography.
*   **Surface Hierarchy:**
    *   `surface` (#131313): The foundation. The base "stone" of the application.
    *   `surface-container-lowest` (#0e0e0e): Use for recessed areas or deep backgrounds to create a "carved out" effect.
    *   `surface-container-high` (#2a2a2a): Use for interactive elements or cards that need to "rise" toward the user.
*   **The "No-Line" Rule:** 1px solid borders are strictly prohibited for sectioning. Boundaries between content must be defined by shifts in background color (e.g., a `surface-container-low` section abutting a `surface` section) or by large spans of negative space.
*   **The "Glass & Gradient" Rule:** For floating navigation or modal overlays, use a semi-transparent `surface` with a 20px `backdrop-blur`. When a CTA needs extra "soul," apply a subtle linear gradient from `primary` (#e9c176) to `primary-container` (#c5a059) at a 135-degree angle.
*   **Signature Textures:** Incorporate subtle Afghani/tribal patterns as SVG masks on `surface-variant` layers at 5% opacity. These should feel like watermarks on stone, visible only upon close inspection.

## 3. Typography
The typography system is a dialogue between the ancient and the modern.

*   **Display & Headline (Noto Serif):** These are our "Editorial Anchors." Use `display-lg` for hero statements. The high-contrast serifs convey prestige and tradition. Letter-spacing for headlines should be slightly tightened (-0.02em) to feel cohesive and authoritative.
*   **Body & Title (Manrope):** The "Modernist Guide." Manrope provides a clean, geometric counterpoint to the ornate serifs. Use `body-lg` for menu descriptions to ensure legibility against dark backgrounds.
*   **Hierarchy as Brand:** Use extreme scale differences. A `display-lg` headline should often be paired with a much smaller `label-md` in all-caps (gold color) to create a sophisticated, high-end fashion magazine aesthetic.

## 4. Elevation & Depth
In this system, depth is geological, not digital. We reject standard drop shadows in favor of **Tonal Layering**.

*   **The Layering Principle:** To lift a card, do not add a shadow. Instead, place a `surface-container-highest` card on a `surface` background. The slight shift in lightness creates a natural, sophisticated lift.
*   **Ambient Shadows:** If a "floating" element (like a mobile nav) is required, use a shadow with a 40px blur and 6% opacity, tinted with the `on-surface` color. It should feel like an object blocking ambient light, not a "glow."
*   **The "Ghost Border" Fallback:** If a container requires a boundary for accessibility, use the `outline-variant` token at 15% opacity. It must be barely perceptible—a "ghost" of a line.
*   **Glassmorphism:** Use `surface-container-low` at 80% opacity with a heavy blur for interactive overlays. This mimics the look of dark, polished obsidian or frosted glass, allowing the cinematic photography underneath to bleed through softly.

## 5. Components

### Buttons
*   **Primary:** Sharp 0px corners. Background: `primary`. Text: `on-primary`. Hover state: Shift to `primary-container`.
*   **Secondary:** Sharp 0px corners. Background: Transparent. Border: `outline-variant` at 20% (Ghost Border). Text: `primary`.
*   **Tertiary:** Text-only, `label-md`, all-caps with 0.1em letter spacing.

### Cards & Lists
*   **The "No-Divider" Rule:** Never use horizontal lines to separate list items. Use 24px-32px of vertical padding or alternate background shades (`surface` to `surface-container-low`).
*   **Cinematic Cards:** Images in cards should use a subtle `surface-container-lowest` overlay at the bottom to allow white text (`on-surface`) to remain legible while maintaining a moody, cinematic feel.

### Input Fields
*   **Style:** Minimalist. No bounding box. Use a background shift to `surface-container-low` and a 2px bottom border in `outline-variant`. On focus, the bottom border animates to `primary`.

### Navigation (Signature Component)
*   **The Tribal Header:** A full-width `surface` bar. Navigation links are `label-md`. The "Active" state is marked not by an underline, but by a small `primary` gold dot or a subtle Afghani geometric motif above the text.

### Tooltips & Overlays
*   Background: `surface-container-highest`.
*   Text: `on-surface-variant`.
*   Animation: A subtle 4px vertical slide-in with a 300ms ease-out.

## 6. Do's and Don'ts

### Do:
*   **Use Oversized Imagery:** Let food photography take up 50% to 100% of the viewport width.
*   **Embrace the Dark:** Ensure `background` (#131313) is the dominant color to maintain the luxury "underground" vibe.
*   **Align to the Edge:** With 0px roundedness, alignment must be perfect. Use a 12-column grid but break it intentionally with "floating" text elements.

### Don't:
*   **Don't Round Anything:** No circles, no rounded buttons. Everything is sharp, like cut stone.
*   **Don't Use Pure White:** Use `on-surface` (#e5e2e1) for text. Pure white (#FFFFFF) is too harsh and breaks the earthy, tribal tonal balance.
*   **Don't Use Standard Icons:** Avoid "bubbly" or rounded icon sets. Use thin-stroke, sharp-angled icons that match the `outline` token weight.