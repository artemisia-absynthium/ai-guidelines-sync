---
paths:
  - "**/*.html"
  - "**/*.css"
---

# Every page declares its colour scheme

A page that declares nothing is treated as light only: the browser paints a white canvas, light
scrollbars and light form controls, whatever the page's own colours are. A dark page then shows
light scrollbars, and a light page opened where the reader's setting is dark (the system, or an
app's dark view embedding it) stays a white rectangle. So every page says which schemes it
supports, in two places that agree:

```html
<meta name="color-scheme" content="light dark">
```

```css
:root { color-scheme: light dark; }
```

- **The value is what the page really renders.** `dark` for a page designed dark only, `light`
  for one designed light only, `light dark` only when the page has both renderings. Declaring
  `light dark` over colours written for one scheme makes the browser's defaults (canvas, unstyled
  text, controls) switch while the page's own colours stay, which is worse than declaring nothing.
- **Both places, same value.** The `meta` lets the browser paint the right canvas before any
  stylesheet has loaded (the HTML standard gives this as its purpose), so a dark page does not
  flash white. The property on `:root` is what CSS Color Adjustment defines for the canvas,
  scrollbars and form controls. The property goes in the stylesheet the pages share, once.
- **A page with both renderings follows the reader's setting** through
  `@media (prefers-color-scheme: dark)`. No script and no stored preference are needed for that; a
  toggle is a product decision, added only when asked for.
- **Colours live once, as custom properties**, with the dark values overriding them inside the
  media query. A colour written directly in a rule, an inline `<style>` block or a `style`
  attribute does not switch and is the usual cause of unreadable text in one scheme.

  ```css
  :root {
    color-scheme: light dark;
    --page: #f9f9f9;
    --text: #222;
  }
  @media (prefers-color-scheme: dark) {
    :root {
      --page: #111315;
      --text: #dcdfe3;
    }
  }
  body { background: var(--page); color: var(--text); }
  ```

- **The second rendering is designed and checked, not inverted:** text and links meet WCAG AA
  contrast in each scheme, and every page is looked at in both, at a phone and a desktop width.
