# PaperNest – Quick-Commerce Stationery & Gifts

**Capstone – Web Dev I Lab Assignment 5**
**Student:** YOUR NAME HERE
**Theme:** E-commerce Store UI

## Description
PaperNest is a quick-commerce website for school supplies, art supplies and gift items, with a promise of 15-minute delivery. It is a static site built with only HTML5 and CSS3.

## Sections Implemented
- **Header:** logo, navigation links, cart button and a "Skip to main content" link
- **Hero banner:** heading, short tagline and a "Shop Now" button (fade-in animation)
- **Categories:** five category cards
- **Shop:** filter sidebar (visual only) and a grid of product cards with "Add to Cart" buttons
- **Featured product:** product detail layout with price, feature list, quantity box and Add to Cart
- **How it works:** three numbered steps
- **Testimonials:** three customer reviews
- **Contact form:** labelled fields with required validation and placeholders
- **Footer:** links, email and SVG social icons

## Breakpoints and Layout Techniques
| Screen | Width | What changes |
|---|---|---|
| Desktop | above 1024px | 5 category columns, 3 product columns |
| Tablet | up to 1024px | 3 category columns, 2 product columns |
| Small tablet | up to 768px | everything becomes one column, header stacks |
| Phone | up to 480px | single column, smaller base font |

- **Flexbox** is used for the header, footer, navigation and form.
- **CSS Grid** is used for categories, products, steps and testimonials.
- **CSS variables** in `:root` hold the colours and fonts.
- **Semantic HTML:** `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`.
- **Accessibility:** alt/aria labels on images, labels on all form fields, skip link.
- **Fonts:** Caveat and Nunito from Google Fonts.

## How to Open
1. Download or clone this repository.
2. Double-click `index.html` to open it in a browser.

Live site (GitHub Pages): *add your link here if you publish it*

## Files
- `index.html` – page structure
- `style.css` – all styling
- `README.md` – this file
- Screenshots of the site (desktop and mobile)
