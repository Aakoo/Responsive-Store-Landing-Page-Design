## Responsive Store Landing Page Design

## Project Overview

This project is a responsive landing page for an online store dedicated to handmade quilling art by **Mme Dalel Chakchouk**, a Tunisian artist.  
The page presents her work through a clean, elegant, and visually warm design, while also telling the story behind the creations.

The landing page includes:

- A fixed navigation header
- A hero section
- A product/gallery section with four product cards
- A process section
- An about/story section
- Testimonials
- A newsletter/contact section
- A footer

The design is responsive and works across desktop, tablet, and mobile screens.

---

## Objective

The objective of this exercise was to create a responsive landing page for an online store, including a header, product section, and footer.

The page focuses on:

- Clear HTML structure
- Clean and attractive styling
- Responsive layout
- Mobile-friendly navigation
- Visually appealing product cards
- Use of a CSS framework for extra responsiveness and styling
- Clean, readable, and commented code

---

## Technologies Used

- **HTML5** for the page structure
- **CSS3** for custom styling, animations, and visual effects
- **Tailwind CSS CDN** for responsive layout utilities and faster styling
- **Google Fonts** for typography
  - `Cormorant Garamond` for elegant display titles
  - `DM Sans` for clean and readable body text
- **JavaScript** for:
  - Mobile menu toggle
  - Navbar scroll effect
  - Scroll reveal animations
  - Newsletter form feedback

---

## HTML Structure

The landing page is divided into clear semantic sections:

```html
<header>...</header>
<section id="hero">...</section>
<section id="shop">...</section>
<section id="process">...</section>
<section id="about">...</section>
<section>Testimonials</section>
<section id="newsletter">...</section>
<footer>...</footer>
```

### Header

The header includes:

- Brand/logo area
- Desktop navigation menu
- Call-to-action button
- Cart icon
- Mobile hamburger menu

The navigation links allow the user to move easily between the main sections of the page.

### Hero Section

The hero section introduces the artist and the purpose of the brand.  
It includes:

- A short tagline
- A main headline
- A short description
- Two call-to-action links
- A decorative visual artwork area
- Basic statistics about the work

### Product Section

The product section includes four product cards:

1. Floral Quilling Frame
2. Tunisian Mandala Art
3. Personalised Name Frame
4. Keepsake Paper Bouquet

Each card includes:

- A visual placeholder / illustration
- Product category
- Product name
- Short description
- Price
- “Order Now” button

### Footer

The footer includes:

- Brand description
- Social media placeholders
- Gallery links
- Information links
- Contact area

---

## CSS Styling

The custom CSS file improves the visual identity of the website and includes:

- Global reset using `box-sizing`
- Smooth scrolling
- Custom background color
- Decorative paper texture overlay
- Navbar scroll state
- Animated hamburger menu
- Floating paper strip animations
- Fade-up entrance animation
- Product card hover effects
- Button styling
- Ribbon badges
- Newsletter input styling
- Footer link hover animations
- Scroll reveal animation
- CSS-generated product image backgrounds

The visual style uses a warm handmade-inspired color palette:

| Color Name | Hex Code |
|---|---|
| Cream | `#FAF6F1` |
| Sand | `#EFE5D4` |
| Blush | `#D9BFAE` |
| Terracotta | `#B5634A` |
| Espresso | `#3B2416` |
| Sage | `#7A8C6E` |

The overall design direction is elegant, soft, artisanal, and warm.

---

## Responsive Design

The page is designed to work on desktop, tablet, and mobile screens.

Responsiveness is handled mainly with **Tailwind CSS responsive utilities**, such as:

```html
sm:grid-cols-2
lg:grid-cols-4
hidden md:flex
md:hidden
px-6 lg:px-10
text-[clamp(...)]
```

These classes adapt the layout depending on screen size.

Examples:

- The desktop navigation is hidden on mobile.
- The hamburger menu appears only on mobile.
- The product grid changes from one column on small screens to four columns on large screens.
- Text sizes use `clamp()` to scale smoothly between mobile and desktop.
- Spacing adapts using responsive padding classes.
- The hero section changes from a two-column layout on desktop to a single-column layout on smaller screens.

Although the custom CSS file does not manually write many `@media` queries, Tailwind responsive classes generate responsive behavior similar to media queries.

---

## Use of CSS Framework

For the extra points requirement, the project uses **Tailwind CSS via CDN**.

Tailwind was used for:

- Responsive grids
- Spacing
- Typography sizing
- Flexbox layouts
- Visibility control between desktop and mobile
- Background colors
- Text colors
- Utility-based styling

Custom CSS was added on top of Tailwind to create a more unique and polished design.

---

## JavaScript Features

The page includes simple JavaScript to improve interactivity.

### Navbar Scroll Effect

When the user scrolls down, the navbar becomes more solid and receives a subtle shadow.

### Mobile Menu

The hamburger button opens and closes the mobile navigation menu.

### Scroll Reveal

Elements appear smoothly when they enter the viewport using `IntersectionObserver`.

### Newsletter Form

When the user submits the newsletter form, a small success message appears.

---

## Design Choices

The design was inspired by handmade paper art, softness, and elegance.

Main design choices:

- **Warm neutral colors** to create a handmade and natural feeling
- **Terracotta accents** to highlight important buttons and details
- **Serif typography** for artistic titles
- **Sans-serif typography** for readability
- **Rounded buttons** to make the interface feel soft and friendly
- **Subtle animations** to make the website feel modern without being distracting
- **Product cards** with shadows and hover effects to make the shop section more engaging
- **Decorative paper textures and spiral motifs** to connect the visual style to quilling art

The goal was to create a landing page that feels both professional and personal.

---

## Code Cleanliness

The code was written with clear structure and comments.

The CSS file is organized into sections:

- Base & global resets
- Navbar
- Hero section
- Product cards
- Badges
- Divider ornament
- Newsletter
- Footer
- Scroll reveal
- Product image placeholders
- Testimonials
- Process steps

This makes the code easier to read, maintain, and improve.

---

## Screenshots

### Desktop View


```md
![Desktop Screenshot](screenshots/desktop.png)
![Desktop Screenshot](screenshots/desktop1.png)
![Desktop Screenshot](screenshots/desktop1.png)
```

### Mobile View


```md
![Mobile Screenshot](screenshots/mobile.png)
![Mobile Screenshot](screenshots/mobile2.png)
![Mobile Screenshot](screenshots/mobile3.png)

Suggested folder structure:

```txt
project-folder/
│
├── index.html
├── styles.css
├── README.md
└── screenshots/
    ├── desktop.png
    └── mobile.png
```

---

## How to Run the Project

1. Download or clone the project folder.
2. Open `index.html` in a browser.
3. Make sure `styles.css` is in the same folder as `index.html`.
4. Test the page on desktop and mobile screen sizes.

---

## Conclusion

This project successfully answers the exercise requirements by creating a complete responsive landing page for an online store.

It includes a structured HTML layout, attractive CSS styling, a responsive product section, mobile navigation, Tailwind CSS integration, Bonus interactive JavaScript features, and a clear design direction.
# Responsive-Store-Landing-Page-Design
