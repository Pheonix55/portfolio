# Design System Document: High-End Editorial Dark Tech

## 1. Overview & Creative North Star: "The Neon Architect"

This design system is built to reflect the precision of high-level backend engineering (Laravel) through the lens of a premium, high-fashion digital editorial. The "Creative North Star" is **The Neon Architect**: a philosophy where structural integrity meets ethereal light. 

We are moving away from the "template" look characterized by rigid boxes and heavy borders. Instead, we embrace **intentional asymmetry**, where content floats in a deep, atmospheric space. We use extreme typographic scales and "light-as-matter" to guide the eye. The interface shouldn't feel like a website; it should feel like a high-end IDE or a luxury automotive dashboard—precise, moody, and powerful.

---

## 2. Colors: Atmospheric Depth

The palette is rooted in the void (`#0a0e17`), utilizing the purple and green accents not as mere decorations, but as functional light sources.

### Core Tokens
- **Background**: `surface` (#0a0e17) – The deep canvas.
- **Primary (Electric Purple)**: `primary` (#ba9eff) – Used for core actions and "active" light.
- **Secondary (Neon Green)**: `secondary` (#69f6b8) – Used for success states, code snippets, and "system-ready" indicators.
- **Tertiary (Deep Tech Blue)**: `tertiary` (#699cff) – Subtle accents for secondary information.

### The "No-Line" Rule
**Explicit Instruction:** Do not use 1px solid borders to define sections. Traditional dividers are prohibited. 
- Boundaries must be created through background shifts. For example, a project card should be `surface-container-low` sitting on a `surface` background. 
- Use the **Surface Hierarchy**: Nest `surface-container-highest` (#202633) elements inside `surface-container` (#151925) wrappers to create organic depth without mechanical lines.

### The "Glass & Gradient" Rule
To achieve a "signature" feel, interactive elements should utilize **Glassmorphism**. Apply `surface-variant` with a 40-60% opacity and a `backdrop-blur` of 12px–20px. 
- **Signature Texture:** CTAs should never be flat. Use a linear gradient from `primary` (#ba9eff) to `primary_dim` (#8455ef) at a 135-degree angle to provide a "machined" metallic sheen.

---

## 3. Typography: Editorial Authority

We use a dual-typeface system to balance technical precision with premium aesthetics.

- **Display & Headlines (Plus Jakarta Sans):** These are your "Hero" elements. Use `display-lg` (3.5rem) with tight letter-spacing (-0.02em) to create an authoritative, editorial impact.
- **Body (Inter):** Used for readability. The `body-lg` (1rem) provides a clean, neutral balance to the aggressive headlines.
- **Labels (Space Grotesk):** For technical data, "Laravel" tags, or timestamps, use Space Grotesk (`label-md`). Its monospaced feel reinforces the "Developer" identity.

**Hierarchy Tip:** Contrast is your best friend. Pair a `display-lg` headline in `on_surface` with a `label-sm` eyebrow in `secondary` (#69f6b8) for an instant high-end look.

---

## 4. Elevation & Depth: Tonal Layering

Traditional drop shadows are too "web 2.0." In this system, we use light and tone.

- **The Layering Principle:** Stack surfaces. 
    - *Base:* `surface` (#0a0e17)
    - *Section:* `surface-container-low` (#0f131d)
    - *Component:* `surface-container-high` (#1a1f2c)
- **Ambient Glows:** Instead of shadows, use "Glows." If a card needs to feel elevated, apply a drop shadow with a 40px blur, 0px offset, and a 5% opacity of the `primary` color (#ba9eff). This mimics the light emitted from a neon source.
- **The Ghost Border:** If a container needs more definition (e.g., an input field), use `outline_variant` (#444852) at **15% opacity**. It should be felt, not seen.

---

## 5. Components: Precision Utilitarianism

### Buttons
- **Primary:** Gradient (`primary` to `primary_dim`), `xl` (0.75rem) corner radius. Use a subtle `primary` outer glow on hover.
- **Secondary:** Transparent background with a "Ghost Border" (15% opacity `outline`). Text in `on_surface`.
- **Tertiary:** Text-only in `secondary` (#69f6b8) with a 2px underline that expands on hover.

### Cards (Project/Service)
- **Rule:** Forbid divider lines. 
- **Structure:** Use `surface-container-low`. Apply a subtle `0.25rem` radius. 
- **Visual:** Use a "Light Leak"—a 1px-wide gradient stroke only on the top and left edges to simulate a light source hitting the card from the top-left.

### Input Fields (The "Terminal" Look)
- Background: `surface-container-lowest` (#000000).
- Border: "Ghost Border" that transitions to a solid `secondary` (#69f6b8) 1px border only when focused.
- Typography: Use `label-md` (Space Grotesk) for the input text to give it a "code" feel.

### Selection Chips
- Use `full` (pill) rounding. 
- Unselected: `surface-container-high` background.
- Selected: `secondary` (#69f6b8) background with `on_secondary` text.

### Custom Component: The "Code Fragment"
For a Laravel developer, showcase code snippets in a glassmorphic container with `surface-variant` background and a `primary` (#ba9eff) vertical accent bar on the left edge.

---

## 6. Do's and Don'ts

### Do
- **Use "Dead Space":** Leave more room than you think you need. High-end design breathes.
- **Asymmetric Grids:** Align your headlines to the left, but perhaps your body text is offset to a center-right column. 
- **Subtle Motion:** Use `ease-in-out` transitions (300ms) for all hover states. Elements should feel like they are fading in from the shadows.

### Don't
- **Don't use 100% White:** Always use `on_surface` (#ebedfb). Pure white is too harsh for a premium dark mode.
- **Don't use standard icons:** Use thin-stroke (1.5pt) icons. Heavy, filled icons will break the "Minimalist" aesthetic.
- **Don't over-saturate:** Use the Neon Green and Electric Purple sparingly. They are the "spices," not the "main course." The main course is the deep navy/charcoal space.

### Accessibility Note
While we are using "Ghost Borders," ensure that active states and focus rings use the high-contrast `secondary` (#69f6b8) to meet WCAG standards for interactive elements.