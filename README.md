# Lab 3: Responsive Personal Portfolio Website

**Student Name:** Kartik Singh  
**Course:** BCA 1st Year — Web Development Lab 3  

## Project Description

This project upgrades my Lab 2 portfolio page into a modern, responsive website using HTML5 and CSS3. The design pairs a Midnight Obsidian header/hero/footer (`#0b0f19`) with Champagne Gold (`#f59e0b` / `#fbbf24`) and Royal Indigo (`#4f46e5`) accents over warm ivory (`#fafaf9`) and white card surfaces.

### Features & Enhancements Implemented
- **Clear Page Structure & Separate Views:** Header/Navbar, Home (Hero + Highlights), About (with Quick Facts card), Skills (with progress bars), Projects (with project number badges & tech tags), Learning Milestones timeline, Contact, and Footer — using pure CSS `:target` & `:has()` rules so clicking any nav link opens that section as its own clean view without JavaScript.
- **Flexbox & CSS Grid:**
  - **Flexbox** arranges the navbar, hero section, about layout, contact layout, and footer.
  - **CSS Grid** arranges the 3-column highlights, 3-column skills cards, and 2-column project cards.
- **Hero Enhancement:** Color-changing `@keyframes roleColorChange` animation on `"Aspiring Full Stack Developer"` and a circular profile image on the right side with a `"BCA 1st Year ✨"` badge.
- **Relative Units:** Uses `rem`, `%`, `vh`, and `clamp()` for responsive typography and spacing.
- **Interactive Hover Effects:** Smooth hover lift and color transitions on buttons, cards, links, and the Back to Top button.

---

## Project Files
- `index.html` — Semantic HTML5 structure for all portfolio sections
- `style.css` — External stylesheet with Flexbox, Grid, animations, and media queries
- `profile.jpg` — Profile photo used in the hero section
- `README.md` — Project overview and responsive testing guide

---

## Steps to View Responsive Behavior

1. Open `index.html` in Google Chrome, Microsoft Edge, or Firefox.
2. Right-click anywhere on the page and click **Inspect** (or press `Ctrl + Shift + I`).
3. Click the **Toggle Device Toolbar** button (or press `Ctrl + Shift + M`) to test different screen widths.

### Breakpoints Tested
- **Desktop (`> 900px`, tested at `1280px` & `1024px`):**
  - Navbar links sit horizontally on the right.
  - Hero displays text on the left and the circular profile image on the right.
  - Highlights and Skills appear in 3-column grids; Projects appear in a 2-column grid.
  - About and Contact display side-by-side 2-column layouts.
- **Tablet (`<= 900px`, tested at `768px`):**
  - 3-column grids (`Highlights` and `Skills`) shift to 2 columns.
  - About and Contact layouts stack vertically so cards stay readable.
- **Mobile (`<= 680px`, tested at `375px` & `425px`):**
  - Navbar stacks logo above navigation links.
  - Hero switches to a single column with text centered above the profile image.
  - All Grid cards (`Highlights`, `Skills`, `Projects`) stack into 1 column (`1fr`).
  - Footer items stack cleanly in the center.

---

## How to Open & View

### Local Preview
1. Keep `index.html`, `style.css`, and `profile.jpg` in the same directory.
2. Double-click `index.html` to open it in Chrome, Edge, or Firefox (or use **Live Server** in VS Code).

### GitHub & GitHub Pages
- **Repository:** [kartiksingh0003/kartik.verse](https://github.com/kartiksingh0003/kartik.verse)
- **Live Site Link:** `https://kartiksingh0003.github.io/kartik.verse/`
