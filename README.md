# Dark / Light Mode Toggle — Editorial UI

A smooth theme toggle built with pure HTML, CSS and JavaScript. No libraries, no frameworks, no dependencies. Uses CSS custom properties to switch every visual element in one attribute change.

---

## Features

- Sliding text toggle — Dark and Light options with animated pill
- Full theme transition — background, text, borders, buttons, accents
- Editorial card layout with Cormorant Garamond typography
- Accent bar and sharp corners for a formal, refined aesthetic
- Smooth CSS transitions on every element
- Keyboard accessible

---

## How It Works

Every color in the UI is stored as a CSS custom property (variable) under `:root` for dark mode and `[data-theme="light"]` for light mode.

When the toggle is clicked, JavaScript adds or removes `data-theme="light"` on the HTML element. CSS handles every visual change automatically — no extra JS required.

```css
:root {
  --bg: #0f0e13;
  --text: #f0eff4;
  --accent: #c8ff00;
}

[data-theme="light"] {
  --bg: #f2f1ed;
  --text: #141414;
  --accent: #3d5c00;
}
```

---

## Tech Stack

- HTML5
- CSS3 (custom properties, transitions, data attributes)
- Vanilla JavaScript (single attribute toggle)

---

## What You Learn

- CSS custom properties and theming systems
- Data attribute selectors in CSS
- Smooth transitions without JavaScript animation
- Editorial typography pairing
- Building accessible toggle controls

---

## How to Use

1. Clone or download the repository
2. Open `index.html` in your browser
3. No setup or installation required

```bash
git clone https://github.com/storymint-shivani/dark-light-toggle
cd dark-light-toggle
open index.html
```

---

## Typography

- Display — Cormorant Garamond (Google Fonts)
- Body and UI — Inter (Google Fonts)

---

## Author

Built by Storymint Studio
GitHub: [@storymint-shivani](https://github.com/storymint-shivani)
Instagram: [@storymint.studio](https://instagram.com/storymint.studio)

---

## License

Free to use for learning and personal projects.
Credit appreciated but not required.
