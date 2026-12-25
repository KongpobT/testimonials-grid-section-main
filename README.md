# Frontend Mentor - Testimonials grid section solution

This is a solution to the [Testimonials grid section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Continued development](#continued-development)
  - [Useful resources](#useful-resources)
  - [AI Collaboration](#ai-collaboration)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout for the site depending on their device's screen size

### Screenshot

![Solution screenshot](./screenshot.jpg)

### Links

- Solution URL: [GitHub Repository](https://github.com/KongpobT/testimonials-grid-section-main)
- Live Site URL: [GitHub Pages](https://kongpobt.github.io/testimonials-grid-section-main/)

## My process

### Built with

- Semantic HTML5 markup (`<main>`, `<article>`, `<blockquote>`)
- CSS custom properties
- CSS Grid (`grid-template-areas`)
- Responsive layout with fluid sizing and media queries
- Google Fonts ([Barlow Semi Condensed](https://fonts.google.com/specimen/Barlow+Semi+Condensed))

### What I learned

In this project, I focused on getting more comfortable with CSS Grid for multi-column, multi-row layouts while keeping my HTML and CSS cleaner and easier to read. Key takeaways included:

- Mapping out asymmetric card layouts by name with `grid-template-areas` instead of counting grid line numbers.
- Wrapping each self-contained testimonial in `<article>` and using a `<blockquote>` for the quote text, while clearing default browser margins in the CSS reset.
- Using a visually hidden `<h1 class="sr-only">` (`position: absolute` instead of `display: none`) to preserve proper heading hierarchy (`h1` → `h2`) for screen readers without taking up a Grid cell.
- Simplifying class names (`.cards`, `.card`, `.profile`, `.headline`, `.quote`) and adding exception styles only where needed—such as putting avatar borders on Daniel's and Patrick's cards rather than overriding a default border on the other three (or grouping overrides with `:is()`).

```css
/* Visually hidden heading kept accessible and out of Grid flow */
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip-path: inset(50%);
  white-space: nowrap;
  border: 0;
}

/* Naming desktop grid zones */
grid-template-areas:
  "daniel   daniel  jonathan kira"
  "jeanette patrick patrick  kira";

/* Adding borders only where needed instead of overriding defaults */
.profile img {
  border-radius: 50%;
}

.daniel .profile img {
  border: 2px solid var(--color-purple-light);
}

.patrick .profile img {
  border: 2px solid var(--color-purple);
}
```

### Continued development

In future projects, I want to continue practicing:
- Combining CSS Grid for outer 2D page layouts with Flexbox inside individual cards.
- Keeping CSS rules additive (styling exceptions directly) instead of setting broad defaults and undoing them later.
- Using concise, consistent class names and checking DevTools (Console, Inspector, and Network tabs) quickly when debugging styles.

### Useful resources

- [Google Fonts - Barlow Semi Condensed](https://fonts.google.com/specimen/Barlow+Semi+Condensed) - Primary sans-serif typeface used (`500`, `600`).
- [MDN Web Docs](https://developer.mozilla.org/) - Reference for CSS Grid (`grid-template-areas`), `:is()`, semantic HTML (`<article>`, `<blockquote>`), and accessibility patterns.

### AI Collaboration

- **Tools used:** Gemini
- **How it helped:** Used to scaffold and simplify the semantic HTML markup, set up the CSS reset and custom properties, explain `.sr-only` and `<article>` usage, troubleshoot stylesheet loading in DevTools, refactor avatar border selectors, and draft this `README.md`.

## Author

- GitHub - [@KongpobT](https://github.com/KongpobT)
- Frontend Mentor - [@KongpobT](https://www.frontendmentor.io/profile/KongpobT)