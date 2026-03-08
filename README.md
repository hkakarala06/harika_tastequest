# Zoro Recipe Blog

A portfolio-ready recipe website built with **HTML5 and CSS only** for CSC 4370/6370. No JavaScript.

## Project Overview

- **Track:** Recipe Studio (Track A)
- **Extension Pack:** Story Pack
- **Bonus Features:** Recommendation Engine UI, Predictive Progress Dashboard
- **Tech:** Semantic HTML5, External CSS, Flexbox, CSS Grid

## Pages

1. **Home** (`index.html`) – Hero, category chips, featured recipes, recommendation widget, progress dashboard  
2. **Recipes List** (`elements.html`) – Filterable card grid with category sidebar  
3. **Recipe Detail** (`receipe-post.html`) – Full Chocolate Gateau recipe with ingredients and steps  
4. **Blog** (`blog-post.html`) – Editorial content and cooking tips  
5. **Contact/About** (`contact.html`) – Project info and contact form

## Animations & Transitions

- **Hero entrance** – Fade/slide on load  
- **Recipe card stagger** – Cards animate in with delays  
- **Status pulse** – Recommendation badges pulse subtly  
- **Card hover** – Lift (`translateY`) + image scale  
- **Transitions** – 150–300ms on buttons, links, chips  
- **Reduced motion** – `prefers-reduced-motion` support

## Setup

1. Open `index.html` in a browser, or  
2. Serve with a local server:
   ```bash
   python -m http.server 8080
   # or
   npx serve
   ```
3. Visit `http://localhost:8080`

## File Structure

```
zoro-receipe-blog/
├── index.html
├── elements.html
├── receipe-post.html
├── blog-post.html
├── contact.html
├── main.css
├── normalize.css
├── README.md
├── favicon.ico
├── logo.svg
└── img/
    ├── recipe-1.jpeg ... recipe-4.jpeg
    ├── main.jpeg
    ├── about.jpeg
    ├── drinks-1.jpg, drinks-2.jpeg
    ├── bg-img/
    └── core-img/
```

## Accessibility

- Skip-to-content link for keyboard users
- Visible focus states on all interactive elements
- `prefers-reduced-motion` media query support
- Semantic HTML5 landmarks and heading hierarchy

## Credits

- Design inspired by Simple-Recipes-HTML-CSS and recipe-blog-example
- Images from TheMealDB (themealdb.com) and reference projects
- Fonts: DM Serif Display, Outfit (Google Fonts)

## License

MIT License - see LICENSE file.
