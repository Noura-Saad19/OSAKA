# OSAKA

**Live:** https://noura-saad19.github.io/OSAKA/

A one-page portfolio site built from the Osaka template, kept as a layout exercise. Static HTML, CSS and one Bootstrap script: no build step and nothing to install.

**Stack:** HTML5, CSS3, Bootstrap 5.0.2 (styles in `css/`, script in `js/`), Font Awesome Free 5.15.2, a little vanilla JavaScript for the tabs.

**What is on the page** (one scrolling document, every section reachable from the top menu):
- `#home` hero with a three-slide carousel, the name and the menu.
- `#about` short bio with a photo and a signature.
- `#skill` skill bars with percentages.
- `#services` six service cards with icons.
- `#protofilos` portfolio in four tabbed groups.
- `#prices` six price cards in a carousel.
- `#COUNTER` counters for projects, clients and awards.
- `#sliders` and `#img-slider` testimonial and photo carousels.
- `#blogs` three blog teasers.
- `#contacts` contact form layout, visual only, it sends nothing. The footer sits under it.

**Files:**

```
index.html                  the whole page
css/all.min.css             Font Awesome icons
css/bootstrap.min.css       Bootstrap 5
css/style.css               the site's own styles
js/bootstrap.bundle.min.js  Bootstrap plus Popper, used by the menu, tabs and carousels
images/                     photos and logos
webfonts/                   the icon font files the stylesheet points at
```

**Run it locally:**
1. `git clone https://github.com/Noura-Saad19/OSAKA.git`
2. `cd OSAKA`
3. Start a static server: `python3 -m http.server 8000` (on Windows use `py -m http.server 8000`).
4. Open http://localhost:8000 in the browser.
5. Stop the server with Ctrl+C in the terminal when you are done.

No npm, no PHP, no database, no config file. Double-clicking `index.html` opens the page too; use the server if the icons come up as empty boxes, because some browsers refuse to load font files from a `file://` page.

**Responsive layout:** the page was laid out for a desktop only. It now fits from a 360px phone up to a wide desktop: the price cards stack one per row on a phone and sit three across on a desktop, the skill circles stay round, the client logos keep their shape, the section headings shrink with the screen, the menu button is visible on the dark hero, and the testimonial and contact blocks use the full width instead of a narrow column. Nothing in the copy, the images or the Bootstrap version changed.
