# HTML5 Semantic Structure & Accessibility Template

A lightweight, framework-free HTML5 boilerplate demonstrating semantic markup and accessibility (a11y) best practices. Use it as a starting point for any web page that needs a clean, screen-reader-friendly structure.

## Features

- **Semantic HTML5 elements** — `header`, `nav`, `main`, `section`, `article`, `aside`, `footer` for a clear, meaningful document outline.
- **Accessible navigation** — labeled with `aria-label` so assistive tech can distinguish multiple nav regions.
- **Skip link** — lets keyboard users bypass repetitive navigation and jump straight to main content.
- **Proper heading hierarchy** — `h1` → `h2` → `h3` with no skipped levels, aiding both SEO and screen-reader navigation.
- **Labeled form controls** — every `input` has an associated `label`, plus `aria-describedby` for helper text and `fieldset`/`legend` for grouping.
- **Landmark roles via native tags** — no redundant ARIA roles needed since semantic elements provide them implicitly.

## File Structure

```
├── index.html      # Main semantic/accessible HTML template
└── README.md       # This file
```

## Getting Started

1. Download or clone the `index.html` file.
2. Open it directly in a browser, or serve it locally:
   ```bash
   python3 -m http.server 8000
   ```
3. Navigate to `http://localhost:8000` in your browser.

## Accessibility Checklist

- [x] `lang` attribute set on `<html>`
- [x] Viewport meta tag for responsive scaling
- [x] Skip-to-content link
- [x] Landmark elements (`header`, `nav`, `main`, `footer`)
- [x] `aria-label` / `aria-labelledby` on sections and nav
- [x] Form inputs paired with `<label for="">`
- [x] Logical, non-skipping heading order
- [x] Descriptive link text (avoid "click here")

## Testing Recommendations

- Run [axe DevTools](https://www.deque.com/axe/devtools/) or Lighthouse's Accessibility audit in Chrome DevTools.
- Test keyboard-only navigation (Tab, Shift+Tab, Enter).
- Test with a screen reader (VoiceOver on macOS, NVDA on Windows).

## License

Free to use and modify for personal or commercial projects.
