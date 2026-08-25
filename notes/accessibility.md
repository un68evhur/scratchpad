# Accessibility notes

Date: 2026-08-25

## Landmarks

- Use `<header>`, `<nav>`, `<main>`, `<footer>` once per page where possible.
- `<main>` should be unique and skip repetitive navigation.
- Group related links in `<nav>` with an `aria-label` if multiple nav elements exist.

## Focus management

- Visible focus indicators are non-negotiable: `outline: 2px solid` on `:focus-visible`.
- Avoid removing outlines without providing a replacement.
- For SPAs, move focus to the new page heading after route change.

## Color and contrast

- Aim for WCAG AA: 4.5:1 for normal text, 3:1 for large text and UI components.
- Don't rely on color alone; pair with icons, text, or patterns.

## Forms

- Every input needs a `<label>`.
- Associate helper text with `aria-describedby`.
- Use `aria-invalid` when validation fails, and provide a clear error message.
