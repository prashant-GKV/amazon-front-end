# Amazon Front End Clone

🌐 **English** | [हिन्दी](README.hi.md)

A clone of the Amazon.com homepage front end, built with pure **HTML** and **CSS** — no frameworks, no JavaScript, no build tools required.

## 📸 Preview

![Amazon Front End Clone Screenshot](screenshot.png)

The page recreates the classic Amazon homepage layout, including:

- **Navigation bar** — Amazon logo, delivery location, search bar with category dropdown, account & orders links, and cart
- **Secondary nav panel** — quick links like Today's Deals, Customer Service, Registry, Gift Cards, and Sell
- **Hero section** — full-width promotional banner
- **Product shelf** — a grid of category cards (e.g. clothes, health & personal care, furniture, electronics, beauty picks, pet care, toys, fashion trends) each with a "See more" link
- **Footer** — "Back to top" bar and multi-column footer links, styled like the real Amazon footer

## 🗂️ Project Structure

```
amazon/
├── index.html        # Page markup (nav, hero, product grid, footer)
├── style.css         # All styling for the page
├── amazon_logo.png   # Amazon logo used in the navbar
├── hero_image.jpg    # Hero banner background
├── screenshot.png    # Full-page screenshot of the site
└── box1..box8_image.jpg  # Images for the eight category cards
```

## 🚀 Getting Started

No installation or dependencies needed.

1. **Clone the repository**

   ```bash
   git clone https://github.com/prashant-GKV/amazon-front-end.git
   cd amazon-front-end
   ```

2. **Open the page**

   Simply open `index.html` in any modern browser:

   - Double-click `index.html` in your file explorer, **or**
   - From the terminal:

     ```bash
     # Windows
     start index.html

     # macOS
     open index.html

     # Linux
     xdg-open index.html
     ```

3. *(Optional)* **Serve it locally** for a more realistic setup:

   ```bash
   # Python 3
   python -m http.server 8000
   # then visit http://localhost:8000
   ```

## 🛠️ Built With

- **HTML5** — semantic page structure
- **CSS3** — Flexbox layout, hover effects, and background images
- **[Font Awesome](https://fontawesome.com/)** (via CDN) — icons for search, cart, location, and menu

## ✏️ Customizing

- Swap any `boxN_image.jpg` to change a category card's image.
- Edit the card titles and links directly in `index.html`.
- Tweak colors, spacing, and layout in `style.css`.

## ⚠️ Disclaimer

This project is for **educational purposes only**. It is a front-end practice clone and is not affiliated with, endorsed by, or connected to Amazon.com, Inc. All trademarks and images belong to their respective owners.
