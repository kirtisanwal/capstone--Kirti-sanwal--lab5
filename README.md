# Dabba – Food Delivery Website

**Course:** Web Dev I – Lab Assignment 5 (Capstone: Responsive Website Project)
**Theme:** Food Delivery App
**Student:** Kirti Sanwal, B.Tech CSE, K.R. Mangalam University
**Tech:** HTML5 and CSS3 only (Flexbox and Grid). No JavaScript.

## Description
Dabba is a static, fully responsive food delivery landing page. Visitors can search by location and cuisine, browse categories and featured restaurants, read offers and reviews, check the FAQ and send a message through the contact form.

## Project structure
```
capstone-lab5/
├── index.html
├── style.css
├── README.md
├── images/
├── screenshot-desktop.png
└── screenshot-mobile.png
```

## Sections implemented
| Section | Layout | Semantic tags |
|---|---|---|
| Skip link and header with logo, navigation, Log in and Sign up | Flexbox | `<header>`, `<nav>` |
| Hero with title, tagline, search form and photo | Grid | `<section>`, `<form>` |
| Browse by category | Grid | `<ul>` |
| Featured restaurants with visual filters | Grid | `<article>` |
| Today's offers | Flexbox | `<ul>` |
| Customer reviews | Grid | `<article>`, `<blockquote>` |
| FAQ accordion | Grid | `<details>` |
| Contact form | Grid | `<aside>`, `<form>` |
| Footer with contact links and SVG social icons | Flexbox | `<footer>` |

## Responsive design
| Breakpoint | Behaviour |
|---|---|
| 1400px and above | Larger root font size |
| 1024px and below | Restaurants in 2 columns, categories in 3 |
| 768px and below | Single-column grids, stacked header, CSS-only hamburger menu |
| 480px and below | Restaurants in 1 column, categories in 2, full-width buttons |

## Styling highlights
- CSS variables in `:root` for colours, fonts, spacing, radius and shadow
- Fonts: Fraunces (headings) and Work Sans (body) from Google Fonts
- Hover effects with `transition: all 0.25s ease`
- Keyframe animations: hero `rise` entrance and `float` on the hero photo
- Visible keyboard focus, `prefers-reduced-motion` support, and meaningful `alt` text on images
- Every form field has an associated `<label>`; the hero search labels are visually hidden

## How to run
1. Download or clone this repository.
2. Open `index.html` in any modern browser.

GitHub Pages: _add your link here, e.g. https://username.github.io/repo-name/_

## Image credits
Photos are from [Unsplash](https://unsplash.com). Replace or credit them as needed.

