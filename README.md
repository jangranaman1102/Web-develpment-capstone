# Web-develpment-capstone
# Foodie — Food Delivery App (Capstone Lab 5)

**Repository Name:** `capstone-NamanJangra-lab5`  
**Course:** Web Dev I — Lab Assignment 5 (Capstone Responsive Website Project)  
**Selected Theme:** Food Delivery App (`Foodie`)

## Project Overview & Sections Implemented

`Foodie` is a responsive, accessible static web interface built strictly with **semantic HTML5** and **modern CSS3** (Flexbox, CSS Grid, CSS custom properties, transitions, and keyframe animations):

1. **Header & Primary Navigation (`<header>`, `<nav>`)**: Includes an accessible `"Skip to main content"` link, brand logo, internal section links, and Login/Sign Up buttons.
2. **Hero Banner & Floating Search (`<section class="hero">`)**: Features the `"Delicious food, delivered to you"` headline, tagline, `"Order Now"` CTA, custom gourmet platter SVG illustration with a `@keyframes heroFadeSlide` animation, and a floating location + category search bar.
3. **Browse by Category (`<section id="categories">`)**: 6-column CSS Grid for quick cuisine navigation (`Pizza`, `Burgers`, `Sushi`, `Indian`, `Chinese`, `Desserts`).
4. **Featured Restaurants (`<section id="restaurants">`)**: 4-column card grid (`Pizza Palace`, `Burger Hub`, `Sushi World`, `Spice Route`) with delivery time badges and ratings.
5. **Popular Menu Items & Filter Sidebar (`<section id="menu">`, `<aside>`, `<article>`)**: Combines an `<aside>` visual cuisine/dietary filter sidebar with a 3-column CSS Grid of menu cards (`<article>`), prices, and `+ Add` actions.
6. **Promo Offers (`<section id="offers">`)**: 3-column highlight strip showcasing discount codes and free delivery thresholds.
7. **Customer Testimonials (`<section id="testimonials">`)**: 3-column grid of verified customer reviews with avatars and star ratings.
8. **Quick Order & Delivery Request Form (`<section id="order-form">`, `<form>`)**: Accessible inquiry form with explicit `<label>` pairings, `required` attributes, and placeholders.
9. **Footer (`<footer>`)**: Multi-column navigation links, inline SVG social icons, and copyright notice.

## Breakpoints & Layout Techniques

- **CSS Variables (`:root`)**: Defines palette colors, typography (`Plus Jakarta Sans`), spacing (`rem`), border radii, shadows, and `0.25s ease` transitions.
- **Layout Systems**:
  - **Flexbox**: Used for the sticky header, navigation links, floating search bar, card footers, and offer strips.
  - **CSS Grid**: Used for the hero split, category grid, restaurant cards, menu layout (`<aside>` + dish grid), promo offers, testimonials, inquiry section, and footer.
- **Responsive Breakpoints**:
  - **Desktop (`>= 1024px`)**: Multi-column desktop layout (`6-col` categories, `4-col` restaurants, `aside + 3-col` menu).
  - **Tablet (`<= 1023px`)**: Adapts to `3-col` categories and `2-col` restaurant, menu, and testimonial grids.
  - **Mobile (`<= 768px`)**: Stacks header navigation items vertically and transitions all grids to a `1-column` layout.
  - **Small Mobile (`<= 480px`)**: Adjusts vertical padding and expands primary CTA buttons to full width.

## How to Open & View

1. **Locally**:
   - Place `index.html`, `style.css`, `README.md`, and the `images/` folder inside `capstone-NamanJangra-lab5` and open `index.html` in any web browser (or run VS Code **Live Server**).
2. **GitHub Pages (Optional)**:
   - Push `index.html`, `style.css`, `images/`, and `README.md` to your GitHub repository `capstone-NamanJangra-lab5` and enable Pages from **Settings → Pages**.
