---
name: rails-css-architecture
description: Write CSS following 37signals modern CSS architecture. Use when styling components, implementing dark mode, using CSS layers, design tokens, OKLCH colors, CSS nesting, or any styling decisions. No Sass, no Tailwind, no preprocessors.
---

# Rails CSS Architecture - 37signals Patterns

Use this skill when writing CSS in applications following 37signals conventions.

## Reference Documentation

For complete patterns and examples, see:
[REFERENCE.md](REFERENCE.md)

## Quick Reference

### CSS Cascade Layers
```css
@layer reset, base, components, modules, utilities;
```
Ensures predictable specificity without `!important` abuse.

### OKLCH Color System
```css
:root {
  --lch-blue-dark: 57.02% 0.1895 260.46;
  --color-link: oklch(var(--lch-blue-dark));
}

/* Dark mode flips lightness values */
html[data-theme="dark"] {
  --lch-ink-darkest: 96.02% 0.0034 260;
}
```

### Native CSS Nesting (No Preprocessor)
```css
.btn {
  background-color: var(--btn-background);

  &:hover {
    filter: brightness(var(--btn-hover-brightness));
  }

  &[disabled] {
    opacity: 0.3;
  }
}
```

### Component Pattern
```css
/* Base component */
.card { }
/* Sub-elements with __ */
.card__header { }
/* Variants with -- */
.card--closed { }
```

### What's NOT Used
- No Sass/SCSS
- No PostCSS
- No Tailwind
- No CSS-in-JS
- No CSS Modules
