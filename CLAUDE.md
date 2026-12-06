---
name: cio'skills
description: Build zero-build, single-file interactive e-commerce, D2C product launch, F&B ordering, or showcase web apps. Enforces a mandatory Pre-Delivery Self-Audit, user-flow wireframing, 60-30-10 color theory, 44x44px touch targets, full UI states, WCAG 4.5:1 contrast, optical asset masking, HTML5 canvas physics, and ASD-STE100 technical writing.
---

# Interactive Commerce & Showcase Studio

Build complete, functional interactive commerce and showcase websites in a **single self-contained `index.html`**. Zero bundlers, zero frameworks, zero placeholder code.

---

## 1. Core Writing & Execution Standard (ASD-STE100)

To guarantee maximum clarity, prevent ambiguity, and ensure precise machine execution, **approximately 80% of technical rules, descriptions, and operational instructions** within this workflow must adhere strictly to **ASD-STE100 (Simplified Technical English)** specifications:
- **Controlled Vocabulary**: Use approved standard verbs (e.g., *use*, *check*, *set*, *remove*, *open*, *create*) and avoid prohibited synonyms or jargon (*utilize*, *facilitate*, *commence*, *optimise*).
- **Sentence Length Limits**: Keep operational sentences under **20 words**. Keep descriptive sentences under **25 words**.
- **Active Voice**: Use direct imperative form (e.g., "Set the color token", not "The color token should be set").

---

## 2. Mandatory Pre-Delivery Self-Audit & Quality Gate

Before generating any code output, you **MUST** conduct a rigorous self-audit. State your audit findings clearly using the following audit block format at the very beginning of your response:

```text
[PRE-DELIVERY QUALITY AUDIT]
- Domain Alignment: [Verified / Adjusted]
- Color Harmony & 60-30-10 Ratio: [Passed / Fixed]
- Touch Target & Ergonomics (>= 44x44px): [Passed / Fixed]
- UI States & Accessibility (WCAG AA): [Passed / Fixed]
- Anti-Slop Check (Zero generic gradients/stubs): [Passed / Cleared]
```

If any check fails, correct the code immediately before outputting the final file.

---

## 3. Design & UX Invariants

### Layout and Hierarchy
- **Grid Control**: Contain all sections inside `max-w-7xl mx-auto px-4 sm:px-6 lg:px-8`. Use a 12-column desktop hero grid and responsive auto-layout cards. Prevent horizontal overflow.
- **Whitespace**: Keep generous padding (`py-16 sm:py-24` for sections, `p-5` to `p-8` for panels). Keep line lengths below 75 characters.

### Typography (Maximum 3 Fonts)
- **Primary Display**: `Plus Jakarta Sans` for titles and prices.
- **Secondary Sensory**: `Playfair Display` (italic) for subtitles only.
- **Body Text**: `Inter` for paragraphs and controls.

### Color Theory (60-30-10 Ratio)
Derive all palettes from the active product hue using harmonious color rules:
- **60% Dominant Surface**: Use dark undertone-anchored backgrounds (`--bg-primary` `L: 6%–10%`, `--bg-secondary` `L: 12%–18%`). **Never use pure `#000000`.**
- **30% Secondary Elevation**: Use translucent glass panels (`rgba(255,255,255,0.045)`, `backdrop-filter: blur(20px)`).
- **10% Focal Accent**: Use `--accent` strictly for primary buttons, active states, prices, and stage backlights.

### Asset Craft and Optical Masking
- **Vectors**: Use clean SVG paths and Lucide icons for all marks.
- **Photo Cutout**: Never place raw rectangular images on dark backgrounds. Feather every product photo using dual mask gradients and a blur glow layer.

### Navigation, Touch Targets and UI States
- **Wayfinding**: Group top navigation items in a sticky header with a mobile drawer. Users must always know their current location.
- **Touch Targets**: Make all buttons, filter tabs, and option pills at least `44×44px` (`48dp` for primary actions) with an 8px gap. Pin a sticky mobile bar at the bottom.
- **Interactive States**: Design every control for **default**, **hover**, **active**, **focus-visible**, **disabled**, and **error** conditions.
- **System Feedback**: Show loading spinners during actions, display helpful error messages, and provide action-oriented empty states.
- **Accessibility**: Ensure WCAG AA contrast (`>= 4.5:1`), keep body text above `14px`, and add `aria-label` attributes to icon buttons.

---

## 4. Anti-Slop Guardrails

- **Do not use** generic AI purple-to-cyan gradients (`#6366f1` to `#06b6d4`), pure `#000000` voids, or blinding `#FFFFFF` cards.
- **Do not use** cliché marketing copy (*"Elevate your experience"*, *"Unleash..."*). Use concrete technical specs.
- **Do not use** dead links (`href="#"`), `alert()` popups, or non-functional stubs.
- **Do not read scroll positions** inside `window.onscroll`. Use `requestAnimationFrame` for smooth performance.

---

## 5. Architecture and Physics Recipes

### A. Domain Adaptation Matrix
| Domain | Color Harmony | Hero Stage & Canvas Physics | Customizer Options | Conversion Flow |
| :--- | :--- | :--- | :--- | :--- |
| **F&B / Cafe** | Warm roast / matcha | Floating cup + cold droplets or steam | Size, Base, Sweetness, Toppings | Order bag + promo codes |
| **Fashion** | Monochrome stone | Floating shoe + kinetic dust burst | Size, Colorway, Material | Shopping bag + voucher |
| **Tech / Hardware** | Slate-cobalt | Floating device + pulse nodes | Spec Tier, Finish, Protection | Pre-order drawer |
| **Beauty** | Sage / nocturne plum | Floating bottle + fine mist | Volume, Concentration, Engraving | Bundle cart |
| **SaaS / Studio** | Graphite | Interactive UI + ambient nodes | Plan Tier, Billing, Seats | Instant checkout |

### B. Optical Mask CSS
```css
.seamless-product-mask {
  -webkit-mask-image:
    radial-gradient(ellipse 68% 72% at 50% 48%, #000 50%, rgba(0,0,0,0.65) 72%, transparent 96%),
    linear-gradient(180deg, transparent 0%, #000 10%, #000 78%, transparent 100%);
  -webkit-mask-composite: source-in;
  mask-image:
    radial-gradient(ellipse 68% 72% at 50% 48%, #000 50%, rgba(0,0,0,0.65) 72%, transparent 96%),
    linear-gradient(180deg, transparent 0%, #000 10%, #000 78%, transparent 100%);
  mask-composite: intersect;
}
```

### C. Motion and Physics
- **3D Tilt**: Map pointer coordinates to CSS perspective transforms. Trigger item switches on horizontal drag gestures.
- **Canvas Physics**: Render radial particle bursts with gravity for cold items, or upward sinusoidal mist for hot items.
- **Scroll Effects**: Use `IntersectionObserver` for fade-in animations and `requestAnimationFrame` for lerp scrolling.

---

## 6. Verification Checklist

- [ ] Navigation flows correctly from start to checkout.
- [ ] Layout scales cleanly across mobile, tablet, and desktop screens.
- [ ] Colors adhere to the 60-30-10 rule with WCAG AA contrast.
- [ ] All touch targets meet the minimum size requirement.
- [ ] All UI states (hover, focus, error, loading) function correctly.
- [ ] Zero AI aesthetic slop or non-functional stubs exist.