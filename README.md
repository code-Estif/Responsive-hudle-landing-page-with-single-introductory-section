# Frontend Mentor - Huddle landing page with single introductory section solution

This is a solution to the [Huddle landing page with single introductory section challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/huddle-landing-page-with-a-single-introductory-section-B_2Wvxgi0). Frontend Mentor challenges help you improve your coding skills by building realistic projects.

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

- View the optimal layout for the page depending on their device's screen size
- See hover states for all interactive elements on the page

### Screenshot

![Huddle Landing Page](./preview.jpg)

### Links

- Solution URL: [Frontend Mentor Solution](https://www.frontendmentor.io/solutions/huddle-landing-page-responsive-design-with-hover-effects)
- Live Site URL: [Live Demo](https://your-live-site-url.com)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox
- Mobile-first responsive workflow
- CSS Grid (for layout structure)
- Google Fonts integration
- Font Awesome icons
- CSS transitions and animations

### What I learned

This project helped me strengthen my understanding of responsive design principles and CSS best practices. Here are some key learnings:

**Responsive Design with CSS:**

```css
/* Mobile-first approach with progressive enhancement */
.hero {
    display: flex;
    flex-direction: column;
    gap: 40px;
    align-items: center;
    text-align: center;
}

@media (min-width: 768px) {
    .hero {
        flex-direction: row;
        gap: 60px;
        text-align: left;
        align-items: center;
    }
}
```

**CSS Pseudo-elements for Background Images:**

```css
body::before {
    content: '';
    position: absolute;
    top: 0;
    left: 0;
    right: 0;
    bottom: 0;
    background-image: url('./images/bg-mobile.svg');
    background-size: cover;
    background-position: center;
    background-repeat: no-repeat;
    z-index: -1;
}
```

**Interactive Hover Effects:**

```css
.cta-button:hover {
    background: hsl(300, 69%, 71%);
    color: white;
    transform: translateY(-2px);
    box-shadow: 0 6px 20px rgba(0, 0, 0, 0.3);
}
```

### Continued development

Moving forward, I'd like to focus on:

- **CSS Grid**: While I used Flexbox extensively, I want to explore CSS Grid for more complex layouts
- **CSS Animations**: Adding more sophisticated animations and micro-interactions
- **Accessibility**: Improving keyboard navigation and screen reader compatibility
- **Performance**: Optimizing images and CSS for faster loading times
- **CSS Preprocessors**: Learning SASS/SCSS for more maintainable stylesheets

### Useful resources

- [CSS Flexbox Complete Guide](https://css-tricks.com/snippets/css/a-guide-to-flexbox/) - This helped me understand Flexbox layout thoroughly
- [CSS Grid Complete Guide](https://css-tricks.com/snippets/css/complete-guide-grid/) - Great resource for CSS Grid concepts
- [Google Fonts](https://fonts.google.com/) - Easy integration of web fonts
- [Font Awesome](https://fontawesome.com/) - Comprehensive icon library
- [CSS Color Picker](https://www.w3schools.com/colors/colors_picker.asp) - Helpful for color selection and HSL values

## Author

- Frontend Mentor - [@yourusername](https://www.frontendmentor.io/profile/yourusername)
- GitHub - [@yourusername](https://github.com/yourusername)

---

This project was completed as part of the Frontend Mentor challenges to improve HTML and CSS skills. The design is fully responsive and includes interactive hover effects as specified in the challenge requirements.
