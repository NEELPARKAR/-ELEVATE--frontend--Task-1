# GameDock: Responsive Landing Page (HTML & CSS)

Task 1 of the ELEVATE Labs Web Development Internship: a clean, responsive landing page for a fictional PC game store called **GameDock**, styled in the dark-blue look of popular game stores. It uses only HTML5 and CSS3, with no JavaScript, frameworks or external libraries.

## Files
| File | Purpose |
|---|---|
| `index.html` | Home page |
| `store.html` | All games, with genre filter buttons |
| `genres.html` | Genre tiles that open the filtered store |
| `games/*.html` | One detail page for each of the 12 games |
| `support.html` | Help centre (FAQ), refund policy and contact form |
| `login.html` | Login and create-account forms |
| `install.html` | App downloads, install steps and system requirements |
| `thanks.html` | Demo confirmation page shown after a form or download |
| `images/` | Original SVG cover art for each game |
| `style.css` | All styling, layout and media queries |
| `screenshots/` | Desktop, tablet and mobile screenshots |

## What I built
- **Header:** logo and navigation links, plus Install App and Login buttons. On small screens the menu collapses into a hamburger button (done with CSS only, using a hidden checkbox).
- **Hero section:** heading, paragraph, two call-to-action buttons, quick stats and a featured game card.
- **Special offers:** six game cards in a responsive CSS Grid, each with a discount badge and price.
- **Genres:** a row of buttons laid out with Flexbox that wraps on small screens.
- **Why GameDock:** three feature cards in a CSS Grid.
- **Footer:** link columns and social links (X, YouTube, Discord, Instagram).

## Working pages and images
- **Game images:** every game card, the featured card and each game page uses its own cover illustration from `images/` (original SVG art, so it stays sharp at any size and loads quickly).
- **Navigation:** Store, Genres, Support, Install App and Login each open a real page, and the header marks the current page.
- **Genre filter without JavaScript:** the genre buttons link to `store.html#g-rpg` and so on. CSS (`:target` with `:has()`) hides the games that do not match.
- **Login / Create account:** the two forms switch with the same `:target` trick. Browser validation checks the email and password length.
- **Support:** FAQ answers use `<details>`. The contact form opens the visitor's email app (`mailto:`).
- **Demo behaviour:** there is no server. Forms and download buttons lead to `thanks.html`, which says so. No password is ever sent.
- Needs a current browser (Chrome, Edge, Safari or Firefox from 2024 onwards) for `:has()`.

## Concepts used
- **HTML5:** `header`, `nav`, `main`, `section`, `article`, `footer`, a skip link and `aria-label`s.
- **Flexbox:** header, navigation, buttons, genre chips, card contents.
- **Grid:** hero layout, offer cards, feature cards, footer columns.
- **Media queries:** 900px (menu collapses, columns reduce) and 560px (single column on phones).
- **Responsive design:** `clamp()` font sizes, `aspect-ratio` images, fluid containers, tested from 320px to 1920px wide with no sideways scrolling.
- **CSS variables** for the colour palette.

## How to run
1. Open the folder in VS Code.
2. Right-click `index.html` and choose **Open with Live Server** (or just double-click the file to open it in Chrome).
3. Resize the browser window to see the layout and the menu change.

## Screenshots
**Desktop**
![Desktop](screenshots/desktop-full.png)

**Tablet**
![Tablet](screenshots/tablet.png)

**Mobile**
![Mobile](screenshots/mobile.png)
![Mobile menu open](screenshots/mobile-menu-open.png)

*All game names and prices are fictional and used for demonstration only. GameDock is not affiliated with any real store.*
