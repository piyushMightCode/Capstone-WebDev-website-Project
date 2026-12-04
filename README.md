# Capstone: CodeNest, Online Learning Platform

**Lab 5: Web Dev I | Student:** Piyush Bindal
**Theme:** Online Learning Platform (landing page)

## Description
CodeNest is a fully responsive static landing page built with only HTML5 and CSS3.

**Sections implemented**
- Skip link and sticky header with logo, brand name and primary navigation (hamburger menu on small screens)
- Hero banner with title, tagline, CTA buttons, stats and an entrance animation
- Course cards (CSS Grid) with visual-only category and level filters
- "Why us" section with a feature list and an `<aside>` free-trial offer
- Testimonials, pricing plans (Starter, Pro, Team) and an FAQ accordion (`<details>`)
- Contact form with labels, placeholders and `required` fields
- Footer with contact links, SVG GitHub and LinkedIn icons (linked to my profiles) and copyright

## Layout techniques
- **Flexbox:** header, navigation, button rows, footer, form fields
- **CSS Grid:** hero, course cards, pricing, testimonials, features, form rows
- **CSS variables** in `:root` for colours, fonts and spacing; relative units (`rem`, `%`, `fr`, `clamp()`)
- **Semantic HTML:** `header`, `nav`, `main`, `section`, `article`, `aside`, `footer`
- **Accessibility:** skip link, alt text on every image, `aria-label` on the nav toggle and navs, labelled form fields, visible focus styles
- **Polish:** gradients, shadows, `transition: all 0.25s ease` hover effects, `slideUp` keyframe animation, reduced-motion support

## Breakpoints
| Width | Layout |
| --- | --- |
| 1440px and above | Larger root font size and wider container |
| Desktop (above 1024px) | 4-column course grid, 3-column pricing |
| Up to 1024px | 2-column course grid |
| Tablet (up to 768px) | Single column, hamburger menu, stacked header and footer |
| Mobile (up to 480px) | Full-width buttons, tighter padding |

## How to run
1. Download or clone the repository.
2. Open `index.html` in any browser (no build step needed).
3. Resize the window or use DevTools device mode (`Ctrl+Shift+M`) to see the breakpoints.

Optional GitHub Pages link: `https://<your-username>.github.io/<repo-name>/`

## Files
`index.html`, `style.css`, `images/` (SVG illustrations and icons), `screenshot-desktop.png`, `screenshot-mobile.png`, `README.md`
