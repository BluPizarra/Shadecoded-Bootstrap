# Shadecoded - Bootstrap Edition

[![Live Website](https://img.shields.io/badge/Live%20Website-GitHub%20Pages-404258?style=for-the-badge&logo=githubpages&logoColor=white)](https://blupizarra.github.io/Shadecoded-Bootstrap/)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5.3.3-474E68?style=for-the-badge&logo=bootstrap&logoColor=white)](https://getbootstrap.com/)
[![HTML5](https://img.shields.io/badge/HTML5-50577A?style=for-the-badge&logo=html5&logoColor=white)](https://en.wikipedia.org/wiki/HTML5)
[![CSS3](https://img.shields.io/badge/CSS3-6B728E?style=for-the-badge&logo=css3&logoColor=white)](https://en.wikipedia.org/wiki/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-404258?style=for-the-badge&logo=javascript&logoColor=white)](https://developer.mozilla.org/en-US/docs/Web/JavaScript)
[![License: MIT](https://img.shields.io/badge/License-MIT-474E68?style=for-the-badge)](LICENSE)
[![Academic](https://img.shields.io/badge/APC-WEBPROG%20Activity%204-50577A?style=for-the-badge)](https://www.apc.edu.ph/)

> **Live Website:** [https://blupizarra.github.io/Shadecoded-Bootstrap/](https://blupizarra.github.io/Shadecoded-Bootstrap/)

> Cross-brand foundation shade intelligence system transformed from a high-fidelity USERDES wireframe into a responsive, component-driven Bootstrap 5.3 architecture.

---

## Project Overview

This project represents Activity 4 for the Web Programming (WEBPROG) course at Asia Pacific College. The objective was to take the design wireframe developed in the User Design (USERDES) course for **Shadecoded**—a cross-brand foundation shade finder across five premier beauty houses (Maybelline, Fenty Beauty, L'Oréal Paris, MAC Cosmetics, and NARS)—and re-architect it using the Bootstrap framework.

The implementation strictly satisfies all academic activity requirements:
* Uses more than seven distinct Bootstrap components.
* Deeply explores Bootstrap utility classes for layout, typography, flexbox, borders, and spacing.
* Faithfully preserves the interactive data matrix, custom color science calculations, and responsive user experience of the original wireframe.

---

## Bootstrap Components Utilized

The application integrates 13 distinct Bootstrap components:

1. **Navbar (`.navbar`, `.navbar-expand-lg`, `.sticky-top`)**
   * Sticky top navigation bar with blur effect backdrop.
   * Brand identity with color dot swatches (Rose, Gold, Plum).
   * Responsive collapsed hamburger menu for mobile and tablet displays.
   * Integrated theme mode toggle and Photo Shade Scanner modal trigger button.

2. **Modal (`.modal`, `.modal-dialog-centered`, `.modal-fullscreen`, `.modal-lg`)**
   * **Compare & Browse Modal (`#compareModal`)**: High-performance fullscreen modal (`modal-fullscreen modal-dialog-scrollable`) hosting the interactive Lighting Simulation Engine (Direct Sunlight, Office Fluorescent, Golden Hour, Candlelight, Studio Flash), filter dropdowns, the complete 75-shade swatch matrix (15 depths × 5 brands), and the docked comparison tray.
   * **Photo Skin Shade Scanner Modal (`#scannerModal`)**: Drag-and-drop or file upload skin shade scanner utilizing HTML5 canvas brightness and warmth extraction to automatically compute skin tone and undertone.
   * **Swatch Lightbox Modal (`#swatchModal`)**: High-resolution visual inspection dialog for individual shade swatches with formula and finish specifications.

3. **Accordion (`.accordion`, `.accordion-flush`)**
   * Structured FAQ guide answering core questions regarding shade matching accuracy, undertone importance, and seasonal tone shifts with smooth collapsible transitions.

4. **Cards (`.card`, `.card-body`, `.card-footer`)**
   * Matcher container shell with rounded corners and subtle shadows.
   * Cross-brand match result cards featuring brand product photos, swatch dots, and shade designations.
   * Lighting simulation visualizer cards showcasing coverage, finish, formula base, and skin suitability.
   * Community live poll cards with vote submission buttons.
   * Community user feedback review cards with interactive like counters.
   * Journal editorial cards with metadata and external reading references.

5. **Navs & Tabs / Pills (`.nav`, `.nav-pills`, `.nav-fill`)**
   * Four-step guided matcher stepper rail with interactive navigation and active state styling.
   * Step indicators showing numbered badges and microcopy descriptions.

6. **Carousel (`.carousel`, `.carousel-inner`, `.carousel-item`, `.carousel-indicators`)**
   * Featured editorial story carousel in the Journal section with smooth sliding transitions, custom gradient backdrops, indicator dots, and previous/next controls.

7. **Badges (`.badge`, `.rounded-pill`, `.bg-*-subtle`)**
   * Section eyebrow badges.
   * Undertone indicators (Cool, Neutral, Warm).
   * Stepper number badges.
   * Reading time badges.
   * Formula classification tags (Prestige Tier, Drugstore Value).

8. **Buttons & Button Groups (`.btn`, `.btn-group`, `.rounded-pill`)**
   * Filter button groups for community feedback categories.
   * Interactive rounded-pill chip selectors for tone depth, undertone, skin type, and makeup product choices.
   * Routine style selector chips and wizard navigation controls.

9. **Progress Bars (`.progress`, `.progress-bar-striped`, `.progress-bar-animated`)**
   * Guided Matcher completion progress bar dynamically updating with each step (25%, 50%, 75%, 100%).
   * Community live polls displaying exact percentage distribution with animated striped fills.

10. **Alerts (`.alert`, `.alert-light`, `.alert-warning`, `.alert-success`)**
    * Ingredient sensitivity scanner alerts classifying ingredients into warnings (comedogenic/irritant) or safe barrier-supporting agents.
    * Photo scanner daylight tip alert.
    * Matcher skin finish recommendations and current product reference banners.

11. **Forms & Input Groups (`.form-control`, `.form-select`, `.input-group`)**
    * Foundation search input group with search icon.
    * Responsive select dropdowns for foundation filtering by tone, undertone, and brand.
    * File upload input for user skin photo analysis.
    * Ingredient multi-select filter with live search box.

12. **Floating Back to Top Action Button**
    * Positioned circular floating action button (`btn rounded-circle shadow-lg`) appearing dynamically upon page scroll.

13. **Ratio (`.ratio`, `.ratio-1x1`)**
    * Uniform 1:1 square aspect ratio containers for the Foundation Shade References gallery, ensuring all 4 brand reference cards share exact matching width, height, and alignment across all screen sizes.

---

## Bootstrap Utilities Explored

The codebase makes extensive use of native Bootstrap 5.3 utilities:

* **Grid & Layout**: `container`, `row`, `col-12`, `col-md-4`, `col-md-6`, `col-lg-5`, `col-lg-7`, `row-cols-*`.
* **Flexbox**: `d-flex`, `flex-column`, `flex-md-row`, `justify-content-between`, `justify-content-center`, `align-items-center`, `flex-wrap`, `flex-grow-1`.
* **Spacing**: Consistent use of `m-*`, `mb-*`, `mt-*`, `my-*`, `p-*`, `py-*`, `px-*`, `gap-*`, `g-*`, and `row-gap-*` for rhythm and alignment.
* **Typography**: `font-monospace`, `text-uppercase`, `text-lowercase`, `text-body-secondary`, `text-muted`, `fw-bold`, `fw-semibold`, `fs-3`, `fs-4`, `fs-5`, `fs-6`, `lh-sm`.
* **Borders & Radii**: `border`, `border-0`, `border-top`, `border-bottom`, `border-dashed`, `rounded-3`, `rounded-4`, `rounded-pill`, `rounded-circle`.
* **Shadows & Display**: `shadow-sm`, `shadow-lg`, `sticky-top`, `position-relative`, `d-none`, `d-md-block`.
* **Theme Support**: Seamless toggling between light mode and dark mode utilizing Bootstrap 5.3's `data-bs-theme="dark"` / `data-bs-theme="light"` attributes combined with custom design tokens.

---

## File Structure

```text
Shadecoded-Bootstrap/
├── .github/
│   └── workflows/
│       └── deploy.yml                 # Automated GitHub Pages CI/CD deployment
├── [WEBPROG] PIZARRA_ACTIVITY4.html   # Primary activity HTML file built with Bootstrap 5.3
├── index.html                        # Mirror entrypoint for instant web hosting
├── .gitignore                        # Git ignore specifications
├── LICENSE                           # MIT License
└── README.md                         # Detailed project documentation and specifications
```

---

## How to View the Project

### Live Online Deployment
Access the live interactive deployment directly via GitHub Pages:
* **Production URL**: [https://blupizarra.github.io/Shadecoded-Bootstrap/](https://blupizarra.github.io/Shadecoded-Bootstrap/)

### Local Viewing
1. Clone or open the project folder:
   ```bash
   git clone https://github.com/BluPizarra/Shadecoded-Bootstrap.git
   cd Shadecoded-Bootstrap
   ```
2. Double-click either `[WEBPROG] PIZARRA_ACTIVITY4.html` or `index.html` to open in any modern web browser (Google Chrome, Microsoft Edge, Mozilla Firefox, or Safari).
3. Alternatively, serve the directory via any local static server:
   ```bash
   # Python 3
   python -m http.server 8000
   ```
   Then navigate to `http://localhost:8000` in your web browser.

---

## Author & Contact

* **Student Name**: Bludylan Cyrus Pizarra (Blu Pizarra)
* **Program**: BS Information Technology, Asia Pacific College (APC)
* **Email**: [bapizarra@student.apc.edu.ph](mailto:bapizarra@student.apc.edu.ph) · [bludylanp@gmail.com](mailto:bludylanp@gmail.com)
* **Phone**: [+63 993 383 5265](tel:+639933835265)
* **LinkedIn**: [Bludylan Cyrus Pizarra](https://www.linkedin.com/in/bludylan-cyrus-pizarra-a48434378/)
* **GitHub**: [BluPizarra](https://github.com/BluPizarra)
