# Design System Strategy: Clinical Innovation & Empathy

## 1. Overview & Creative North Star
The **Creative North Star** for this design system is **"The Clinical Sanctuary."** 

This is a bespoke visual framework that balances the cold, precise world of Virtual Reality technology with the warm, empathetic nature of psychological practice. We are moving beyond the "medical template" by adopting a high-end editorial approach. By leveraging intentional asymmetry, expansive white space, and a sophisticated layering of depth, we create an environment that feels innovative yet profoundly safe. This system rejects the rigid constraints of a traditional web grid in favor of a "living" layout that breathes, using photography as a structural pillar rather than just decoration.

---

## 2. Colors
Our palette is rooted in the "Deep Teal" of professionalism and the "Soft Gold" of human warmth.

### Token Specification
- **Primary (`#1C4B50`):** Deep Teal. Used for authoritative text and primary CTA backgrounds.
- **Secondary (`#F6D374`):** Soft Gold. Used exclusively for accentuation and high-conversion touchpoints.
- **Surface (`#F9F9F9`):** The canvas. A warm white that prevents eye strain.
- **Primary Container (`#1C4B50`):** Used for deep-tonal hero sections to create high contrast with white typography.

### The "No-Line" Rule
To achieve a premium, institutional feel, **1px solid borders are strictly prohibited** for sectioning or card definition. Boundaries must be defined through:
1. **Background Shifts:** Using `surface-container-low` adjacent to `surface` to create a logical break.
2. **Tonal Transitions:** Subtle, wide-area background changes that guide the eye without the "prison-bar" effect of lines.

### Surface Hierarchy & Nesting
Treat the UI as a physical desk of fine stationery.
- Place `surface-container-lowest` (pure white) cards on a `surface` (off-white) background to create a "natural lift."
- Use `surface-container-high` for interactive elements that need to sit "closer" to the user.

### The "Glass & Gradient" Rule
To represent the Virtual Reality (VR) aspect, use **Glassmorphism**. Floating elements (like navigation bars or hover states) should use semi-transparent surface colors with a `backdrop-blur` of 20px. 
*Director's Tip: Use a subtle gradient on the Primary CTA from `#1C4B50` to `#1C4D52` to add a "lustrous" finish that feels more intentional than a flat color.*

---

## 3. Typography
We utilize a pairing of **Plus Jakarta Sans** (Display) and **Inter** (Body) to convey both modern innovation and clinical clarity.

- **Display (Plus Jakarta Sans):** Set with tight letter-spacing (-2%). Used for the "North Star" messaging. This font feels architectural and premium.
- **Headline (Plus Jakarta Sans):** High-contrast sizing. Don't be afraid to use `display-lg` for short, impactful phrases.
- **Body (Inter):** Chosen for its extreme legibility. Maintain a generous line-height (1.6) to provide "breathing room" for sensitive mental health content.
- **Label (Inter):** Used for metadata and micro-copy. Always uppercase with increased letter-spacing (+5%) for an "Apple-like" institutional look.

---

## 4. Elevation & Depth
Depth in this system is a result of light and layering, not artificial drop shadows.

- **The Layering Principle:** Stack `surface-container` tiers. A `surface-container-lowest` element on top of `surface-container-low` creates depth through value contrast, not shadow.
- **Ambient Shadows:** Only use shadows for floating components (e.g., Modals, WhatsApp FAB). Use `0px 20px 40px` blur with a 4% opacity of the `on-surface` color. It should feel like a soft glow, not a dark stain.
- **The "Ghost Border" Fallback:** If a container lacks sufficient contrast, use an `outline-variant` token at **10% opacity**. It should be felt, not seen.
- **VR Interactivity:** When showcasing VR features, use semi-transparent containers with a white inner-glow (0.5px) to mimic the lens-like quality of technology.

---

## 5. Components

### Buttons
- **Primary:** Deep Teal background (`primary`), white text. Fully rounded (`9999px`). 
- **Secondary/Accent:** Soft Gold (`secondary_container`) for the WhatsApp funnel. This is the "Emergency/Action" color.
- **Interaction:** On hover, the button should slightly scale (1.02) and increase its shadow diffusion, simulating a physical lift.

### Cards & Lists
- **Strict Rule:** No dividers. Use vertical spacing (Scale `8` or `10`) to separate thoughts.
- **Layout:** Use asymmetrical padding (e.g., more padding on the bottom than the top) to create an editorial, "high-fashion" feel for testimonials.

### Input Fields
- **Style:** Background-filled (`surface-container-highest`) rather than outlined. This makes the form feel "part of the page" rather than an obstacle.
- **Focus:** Transition the background to a light tint of the `primary` color.

### WhatsApp Funnel Floating Action Button (FAB)
- **Visuals:** Use the Soft Gold (`#F6D374`) background. It must be the only element on the screen using this high-chroma color to ensure it acts as a beacon.

---

## 6. Do's and Don'ts

### Do
- **Do use "The Breathing Grid":** Allow for massive margins (Spacing Scale `20` or `24`) around hero text.
- **Do use Overlapping Elements:** Let the photos of Juliana overlap section boundaries or background color shifts to break the "boxed-in" feel.
- **Do use High-Quality Imagery:** Ensure the VR headset photos are crisp. The technology must look sleek and premium to build trust in the innovation.
- **Do favor Asymmetry:** Place text on the left and imagery on the right, but allow the image to "bleed" off the edge of the screen.

### Don't
- **Don't use 100% Black:** Use `on-surface` (`#1A1C1C`) for text. Pure black is too harsh for a mental health context.
- **Don't use traditional "Cards":** Avoid the "Pinterest-grid" look. Every piece of content should feel like a curated exhibit in a gallery.
- **Don't use sharp corners:** Stick to the Roundedness Scale (`DEFAULT` or `lg`). Sharp corners evoke anxiety; rounded corners evoke safety.
- **Don't clutter:** If a section feels "full," it has too much content. Remove elements until the white space becomes a design feature itself.

---
*Director's Final Note: You are designing a sanctuary. Every pixel should contribute to a sense of calm, expertise, and future-forward care. If it looks like a typical WordPress theme, you haven't used enough white space.*