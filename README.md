<img width="565" height="353" alt="image" src="https://github.com/user-attachments/assets/ca3c5b98-8565-4109-9386-93ae55a5e919" />

<img width="554" height="361" alt="image" src="https://github.com/user-attachments/assets/6441da6f-f2b7-400c-8273-fc6ca573c40f" />

# Kestrel Journeys – Travel Agency Website

**Course:** Web Dev I · Lab Assignment 5 (Capstone – Responsive Website Project)
**Theme chosen:** Travel Agency Website
**Built with:** HTML5 and CSS3 only (no JavaScript, no frameworks)

## Description
A one-page responsive website for a fictional travel agency based in Delhi. It shows tour packages with banners, an itinerary section, traveller reviews and an inquiry form.

## Project structure
```
capstone-student-name-lab5/
├── index.html      # semantic page markup
├── style.css       # all styling (variables, Flexbox, Grid, media queries)
├── images/         # local SVG illustrations (hero, banner, 6 destinations, 3 avatars)
├── README.md
├── screenshot-desktop.png   (optional)
└── screenshot-mobile.png    (optional)
```

## Sections implemented
| Section | Semantic elements | Layout technique |
|---|---|---|
| Skip link, header and navigation | `header`, `nav`, `ul` | Flexbox, sticky header, CSS-only hamburger menu |
| Hero banner with title, tagline and CTA | `section`, `h1`, `aside` | Flexbox, gradient overlay on background image |
| Tour packages (6 cards) | `section`, `article`, `figure`, `figcaption` | CSS Grid (`auto-fill` / `minmax`) |
| Filter sidebar (visual only) | `aside`, `form`, `fieldset`, `legend` | CSS Grid two-column layout, sticky sidebar |
| Offer banner | `section` | Flexbox |
| Itinerary (day-by-day accordion) | `details`, `summary`, `aside` | CSS Grid, timeline built with borders and pseudo-elements |
| Why choose us | `ul`, inline SVG icons | CSS Grid, 4 → 2 → 1 columns |
| Reviews | `article`, `blockquote`, `footer` | CSS Grid |
| Inquiry form | `form`, `label`, `input`, `select`, `textarea` | Grid + Flexbox |
| Footer with SVG social icons and copyright | `footer`, `nav` | Flexbox |

## Breakpoints
| Range | Width | What changes |
|---|---|---|
| Large desktop | ≥ 1440px | Larger root font size and wider container |
| Desktop | ≥ 1024px | Default layout: sidebar + 2–3 column card grid |
| Small desktop / tablet | ≤ 1024px | Narrower sidebars, 2-column features and reviews, contact form stacks |
| Tablet | ≤ 768px | Every grid becomes single column, header stacks into hamburger menu, filters sit above cards |
| Mobile | ≤ 600px | Cards stack vertically, form fields go full width |
| Small phone | ≤ 480px | Filters single column, buttons full width, tighter timeline |

## Main techniques
- CSS variables in `:root` for colours, fonts, spacing, radius, shadows and header height
- Relative units (`rem`, `%`, `vw`, `clamp()`) with a root font size of 100%
- Hover effects and `transition: all 0.25s ease` on buttons, cards, links and social icons
- Keyframe animations: `rise` (hero text on page load) and `reveal` (itinerary day opening)
- Interactive elements without JavaScript: `<details>` accordion, checkbox-driven mobile menu
- Fonts: Fraunces (headings) and DM Sans (body) from Google Fonts, with system fallbacks

## Accessibility
- "Skip to main content" link and visible keyboard focus styles
- Every image has meaningful `alt` text; decorative SVG icons use `aria-hidden`
- Every form field has an associated `<label>`; required fields use `required`
- `aria-label` on both navigation landmarks, the menu toggle and the social links
- Text colours checked for contrast against their backgrounds
- Animations are disabled when the user sets `prefers-reduced-motion`

## How to open
1. Download or clone the repository.
2. Double-click `index.html` to open it in any modern browser (Chrome, Edge, Firefox, Safari).
3. Resize the window, or use browser DevTools device mode, to see the responsive layouts.

**GitHub Pages (optional):** `https://<your-username>.github.io/capstone-student-name-lab5/`

## Notes
- The filter sidebar and the form are visual only, as the assignment does not require JavaScript.
- All brand names, prices and reviews are fictional. Images are original SVG illustrations created for this project.
