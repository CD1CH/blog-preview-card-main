# Frontend Mentor - Blog preview card solution

This is a solution to the [Blog preview card challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/blog-preview-card-ckPaj01IcS). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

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
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- See hover and focus states for all interactive elements on the page

### Screenshot

![](./design/desktop-design.jpg)

This is the static design the challenge was based on.

### Links

- Solution URL: [Add solution URL here](https://your-solution-url.com)
- Live Site URL: [Add live site URL here](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Desktop-first workflow
- Pure CSS styling

### What I learned

This challenge reinforced my understanding of creating accurate design implementations using pure CSS and HTML. It specifically helped me practice "neo-brutalism" styling techniques:

```css
.card {
  border: 1px solid var(--gray-950);
  box-shadow: 8px 8px 0px 0px var(--gray-950);
  transition: box-shadow 0.2s ease, transform 0.2s ease;
}

.card:hover {
  box-shadow: 16px 16px 0px 0px var(--gray-950);
}
```

This simple hover effect combined with solid borders creates a very distinct, modern static feel that "pops" out of the screen. I also gained practice in strictly following a prescribed design system (colors, typography) defined via CSS Custom Properties.

### Continued development

In future projects, I would like to focus on further optimizing responsive layouts to ensure they shift natively without relying solely on many fixed breakpoints, prioritizing fluid typographies and more advanced Grid layouts. I also plan to look deeper into creating more involved and performant micro-interactions.

### Useful resources

- [MDN Web Docs - CSS Flexbox](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Flexible_Box_Layout/Basic_Concepts_of_Flexbox) - Always a great resource for double-checking Flexbox properties and behavior.
- [Google Fonts - Figtree](https://fonts.google.com/specimen/Figtree) - The font used in this challenge, great for modern static designs.

## Author

- Website - [Your Name Here](https://www.your-site.com)
- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)
