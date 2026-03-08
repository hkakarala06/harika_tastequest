# Taste Quest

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

### Page Load / Entrance
- **Hero** – Fade/slide + sequential reveal (title → subtitle → button)
- **Section reveal** – Categories, Featured, Recommendation, Progress fade-in with staggered delays
- **Section titles** – Fade/translateY reveal
- **Recipe cards** – Staggered card entrance (up to 17+ cards with incremental delays)
- **Recommendation cards** – Staggered entrance
- **Progress cards & bars** – Entrance + animated bar fill (scaleX)
- **Footer** – Fade-in

### Interactions
- **Nav links** – Animated underline on hover/focus
- **Nav logo** – Scale on hover (idle pulse when not hovered)
- **Category chips** – Bounce, scale, shadow on hover
- **Buttons** – Lift on hover, press (scale 0.98) on active
- **Recipe cards** – Lift + 3D tilt + image zoom (1.1×) + overlay reveal on hover
- **Related cards** – Stagger entrance + image zoom on hover
- **Tags/category filters** – Slide right on hover
- **Instruction steps** – Step number glow/scale on row hover
- **Ingredient list** – Subtle indent + background on row hover
- **Form inputs** – Border glow + slight lift on focus

### Continuous (Idle Motion)
- **Hero content float** – Gentle up/down drift (6s loop)
- **Hero title glow** – Subtle text-shadow pulse
- **Hero overlay shimmer** – Opacity pulse
- **Hero floating orbs** – Decorative circles drift (::before/::after)
- **Category chips breathe** – Staggered scale pulse (4s)
- **Nav logo idle** – Gentle scale pulse
- **Explore Recipes button** – Glow ring pulse on hover
- **Recipe cards** – 3D tilt (rotateX/Y) + "View Recipe" overlay slide-up on hover
- **Progress icons** – Pulse + soft box-shadow
- **Section titles** – Animated underline draw
- **Status pulse** – Recommendation badges pulse subtly
- **Hero background** – Slow Ken Burns zoom on hover (8s)

### Recipe Detail Page
- **Hero image** – Fade + scale reveal
- **Instructions** – Staggered step entrance
- **Related recipes** – Stagger + image zoom

### Blog & Contact
- **Blog header** – Section reveal
- **About/contact** – Staggered content + form entrance

All animations respect `prefers-reduced-motion: reduce`.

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
Konda_TasteQuest/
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

## AI Usage Disclosure

*If applicable:* Any significant use of AI tools (code generation, content creation, design assistance) during this project has been disclosed in version control commit messages and/or team documentation per course requirements.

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
