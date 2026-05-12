# 🛒 Amazon Homepage Clone

A **pixel-perfect frontend clone of the Amazon homepage** built with pure **HTML5** and **CSS3**. This project replicates Amazon's UI including the dark navbar, search bar, hero section with background image, product category grid, and a multi-column footer.

---

## 📸 Screenshots

### 🔝 Navbar + Hero Section
![Navbar and Hero Section](screenshots/screenshot1.JPG)

### 🛍️ Product Category Cards
![Product Cards Section](screenshots/screenshot2.JPG)

### 🦶 Footer Section
![Footer Section](screenshots/screenshot3.JPG)

---

## 🌐 Live Demo

> *(Add your GitHub Pages or deployment link here)*

---

## ✨ Features

- 🔝 **Navigation Bar**
  - Amazon logo
  - Delivery location with location icon (India)
  - Category dropdown + search input + orange search button
  - Sign In / Account & Lists
  - Returns & Orders
  - Shopping cart icon
  - Hover border effect on all nav items

- 📋 **Sub Navigation Panel**
  - Hamburger "All" menu
  - Quick links: Today's Deals, Customer Service, Registry, Gift Card, Sell
  - Highlighted "Shop deals in Electronics" promo link

- 🖼️ **Hero Section**
  - Full-width background image (`hero1_section.jpg`)
  - Floating white banner with Amazon India redirect link

- 🛍️ **Shop Section (8 Product Cards)**

  | Box | Category |
  |-----|----------|
  | 1 | 🎮 Get your game on |
  | 2 | 🎵 Free streaming music and podcasts |
  | 3 | 🛋️ Small space solutions |
  | 4 | 💄 Beauty & More |
  | 5 | 👗 Fashion & Designing |
  | 6 | 🌸 Best Sellers in Beauty |
  | 7 | 🤍 A nod to neutrals (Luxury Spring) |
  | 8 | 🎁 Shop gift cards under $50 |

- 🦶 **Footer**
  - "Back to Top" dark panel
  - Four-column link layout:
    - Get to Know Us
    - Connect with Us (Facebook, Twitter, Instagram)
    - Make Money with Us
    - Let Us Help You
  - Amazon logo centered panel
  - Copyright bar with legal links

---

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and semantic layout |
| CSS3 | Styling, flexbox layout, hover effects |
| Font Awesome 6.4.0 | Icons via CDN (cart, location, search) |

---

## 📁 Project Structure

```
Frontend/project/
├── index.html           # Main HTML — full Amazon clone layout
├── style.css            # All CSS styles
├── logo.png             # Amazon logo (used in navbar & footer)
├── hero1_section.jpg    # Hero section background image
├── game_img.jpg         # Box 1 — Gaming
├── box2.jpg             # Box 2 — Amazon Music
├── box_3.jpg            # Box 3 — Small Space Furniture
├── box3.jpg             # (alternate box image)
├── box4.jpg             # Box 4 — Beauty & More
├── box5.JPG             # Box 5 — Fashion & Designing
├── box6.JPG             # Box 6 — Best Sellers in Beauty
├── box7.JPG             # Box 7 — Luxury Spring
└── box8.jpg             # Box 8 — Gift Cards
```

---

## 🎨 CSS Highlights

- **Navbar** — `display: flex`, `background-color: #0F1111`, hover border effect
- **Search bar** — flexbox layout with rounded corners, orange search icon (`#febd68`)
- **Panel** — `background-color: #222F3d`, inline nav items
- **Hero Section** — `background-image` with `cover`, overlay message box at bottom
- **Shop Section** — `flex-wrap` grid of 4 cards per row, each `23%` width
- **Footer** — layered dark panels (`#37475a`, `#222F3d`, `#0F1111`)

---

## 🚀 How to Run

No build tools or installation needed!

1. **Clone the repository:**
   ```bash
   git clone https://github.com/your-username/amazon-frontend-clone.git
   ```

2. **Navigate into the project:**
   ```bash
   cd amazon-frontend-clone/project
   ```

3. **Open in browser:**
   - Double-click `index.html`, OR
   - Use **Live Server** extension in VS Code for hot reload

---

## 🎯 What I Learned

- Structuring real-world pages with semantic HTML5
- CSS Flexbox for navbar, panels, and card grid layouts
- Using background images with `cover` sizing
- Font Awesome CDN icon integration
- Hover effects and border transitions
- Building a multi-column footer from scratch

---

## 🔮 Future Improvements

- [ ] Make the page fully responsive (mobile/tablet)
- [ ] Add a working search feature with JavaScript
- [ ] Add a hero image auto-slideshow/carousel
- [ ] Create a product details page
- [ ] Add to cart functionality with JavaScript
- [ ] Deploy on GitHub Pages

---

## 🤝 Contributing

1. Fork the project
2. Create your feature branch (`git checkout -b feature/AddCarousel`)
3. Commit your changes (`git commit -m 'Add hero carousel'`)
4. Push to the branch (`git push origin feature/AddCarousel`)
5. Open a Pull Request

---

## 📄 License

This project is open-source and available under the [MIT License](LICENSE).

> ⚠️ **Disclaimer:** This project is for **educational purposes only**. It is not affiliated with or endorsed by Amazon.com, Inc. All Amazon branding belongs to Amazon.

---

## 👤 Author

**Your Name**
- GitHub: [@your-username](https://github.com/your-username)

---

> 💡 *A beginner frontend project built to practise HTML & CSS by cloning a real-world e-commerce website layout.*
