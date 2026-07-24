# Fluid — Liquid Auth Form

A single-file, animation-driven login/signup form built with vanilla HTML, CSS, and JS. No frameworks, no build step, no dependencies beyond a Google Fonts import.

## Files

- `liquid-auth.html` — the entire component (markup + styles + script in one file)

## Run it

Open `liquid-auth.html` directly in any modern browser. No server or build tooling required.

## Signature feature: the liquid tab switcher

The Log in / Sign up toggle uses an SVG `feGaussianBlur` + `feColorMatrix` goo filter applied to two overlapping blob elements (`.blob-main`, `.blob-trail`). When you switch tabs, the trailing blob briefly lags behind the main one — the goo filter merges them into a single stretching, gooey shape before it snaps back to a pill. This replaces a typical "sliding pill" indicator.

## Other animated details

| Area              | Effect                                                                                                                             |
| ----------------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| Background        | 4 blurred, independently drifting gradient blobs (`mix-blend-mode: screen`) + an SVG fractal-noise grain overlay for texture       |
| Card              | Cursor-reactive 3D tilt (`rotateX`/`rotateY` on mousemove), periodic diagonal light sweep                                          |
| Bubbles           | Rising ambient particles with randomized size, drift, duration, and delay                                                          |
| Inputs            | Floating labels, animated gradient underline on focus, icon color shift on focus                                                   |
| Password field    | Morphing eye / eye-off icon toggle (cross-faded SVGs)                                                                              |
| Password strength | Three-segment bar that fills like rising liquid, colored by strength (weak → strong)                                               |
| Remember me       | Custom radio-style checkbox with a liquid "fill from bottom" animation                                                             |
| Submit button     | Morphs from a full-width pill → a circular loading spinner → a success state with a hand-drawn checkmark and a liquid splash burst |

## Structure

- **Background layer** (`.scene`, `.blob`, `.grain`, `.bubbles`) — fixed, `z-index: 0–1`, purely decorative
- **Card** (`.card-wrap > .card`) — glassmorphic container, `z-index: 2`
  - `.switcher` — the goo tab switcher
  - `.forms > #loginForm / #signupForm` — cross-faded, height-animated form panels
- **Script** — self-contained IIFE handling: tab switching + blob positioning, form cross-fade with dynamic height, password visibility toggle, password strength meter, submit morph sequence, card tilt, and bubble generation

## Customization

All colors, easings, and the gradient live in the `:root` CSS variables at the top of the `<style>` block:

```css
--violet: #7c5cff;
--cyan: #35e7d2;
--pink: #ff5ca8;
--amber: #ffb25c;
--ease-liquid: cubic-bezier(0.65, -0.28, 0.28, 1.28);
```

Swap these to reskin the whole component without touching layout code.

## Notes

- The submit flow is a front-end-only demo (setTimeout-based); wire the `submit` event handlers in the script to your actual auth endpoint.
- Respects `prefers-reduced-motion`: background drift, bubbles, the shine sweep, and the brand-mark pulse are disabled for users who request reduced motion.
- Fully responsive down to small mobile widths (`width: min(420px, 92vw)`).
