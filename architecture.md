# Architecture and design

This is a CSS-only redesign of the supplied multi-page frontend. Existing HTML, DOM IDs, assets, JavaScript modules, authentication flow, API paths, event listeners, and pairing behavior remain unchanged. The shared stylesheet is the only application source modified.

## Design
- **Movement:** Neo-Brutalism with a utilitarian control-room feel.
- **Principles:** flat high-contrast surfaces, hard black outlines, offset shadows, visible hierarchy, and tactile controls.
- **Color philosophy:** warm paper background keeps the panel approachable; yellow, blue, green, red, and pink provide unmistakable status/action signals.
- **Layout:** compact 480px mobile-first panel with a dense command-center rhythm, while wider screens keep the panel centered.
- **Signature elements:** 28px paper grid, 3px ink borders, and 5px offset shadows.
- **Interaction:** pressed controls translate into their hard shadow; focus states use yellow/blue outlines rather than soft glows.
- **Animation:** short mechanical transitions only; no floating or glassmorphism effects.
- **Typography:** JetBrains Mono, heavy weights for labels and controls, readable regular weight for support copy.
- **Brand essence:** a loud, direct operations panel for owners who need status and actions visible immediately. Personality: bold, practical, unapologetic.
- **Voice:** concise command language. Examples: “START PAIRING” and “SERVER STATUS: ONLINE”.
- **Wordmark:** existing supplied wordmark and assets are preserved; CSS gives it a block label treatment.
- **Signature color:** #ffd60a yellow.
