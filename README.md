# Ahmad Khan — Portfolio

A unique, production-grade portfolio built with **React.js + Tailwind CSS**.

---

## Design Aesthetic

- **Theme:** Warm cream/sand tones with bold ember/rust orange accents
- **Fonts:** Clash Display (headings) + Cabinet Grotesk (body) + Fira Code (mono)
- **Style:** Editorial / luxury-minimal with organic textures
- **Animations:** Custom cursor, typewriter, scroll-reveal, animated skill bars, marquee ticker
- **Layout:** Asymmetric, section-numbered, with big decorative numbers

---

## Project Structure

```
src/
  components/
    Navbar.js       — Fixed nav with scroll spy & active indicator
    Hero.js         — Typewriter hero, outlined name, stats
    About.js        — Timeline + details grid
    Skills.js       — Animated bars + honest breakdown (dark section)
    Projects.js     — 6 project cards with hover effects
    Contact.js      — Email copy, phone, availability card
    Marquee.js      — Scrolling tech ticker
    Footer.js       — Simple footer
  App.js            — Root + custom cursor
  index.css         — Global styles, Tailwind, custom animations
  index.js          — React entry point
```

---

## Setup & Run

### Prerequisites
- Node.js (v16+)
- npm

### Steps

```bash
# 1. Install dependencies
npm install

# 2. Install Tailwind CSS
npm install -D tailwindcss postcss autoprefixer
npx tailwindcss init -p

# 3. Start dev server
npm start
```

Then open: **http://localhost:3000**

### Build for Production

```bash
npm run build
```

---

## Features

- ✅ React.js (JavaScript, no TypeScript)
- ✅ Tailwind CSS for all styling
- ✅ Custom animated cursor (dot + lagging ring)
- ✅ Typewriter effect (rotating roles)
- ✅ Scroll-reveal animations on every section
- ✅ Animated skill progress bars
- ✅ Scrolling marquee ticker
- ✅ Project cards with hover lift + offset shadow
- ✅ Email copy-to-clipboard
- ✅ Fully responsive (mobile + desktop)
- ✅ Honest "Frontend strong, learning backend" messaging

---

## Customization

- Update personal info in each component file
- Colors are in `src/index.css` under `:root`
- Add more projects in `src/components/Projects.js`

---

Built by **Ahmad Khan** · Peshawar, KPK 🇵🇰
