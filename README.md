<div align="center">

# 🏋️ Iron Pulse Gym

### *Transform Your Body. Elevate Your Life.*

A premium, dark-themed gym website built with **HTML**, **CSS**, **XML**, **XSL**, and **DTD** — designed as part of the **CST1340 Web Development** module at **Middlesex University Dubai**.

---

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![XML](https://img.shields.io/badge/XML-FF6600?style=for-the-badge&logo=xml&logoColor=white)
![XSL](https://img.shields.io/badge/XSLT-2D2D2D?style=for-the-badge&logo=xslt&logoColor=white)

</div>

---

## 📸 Preview

### 🏠 Home Page
![Home — Hero Section](screenshots/home-hero.webp)
![Home — Features & Programs](screenshots/home-features.png)

### 💪 Services Page
![Services — Cards, Membership Plans & Pricing](screenshots/services-full.png)

### 👥 About Page
![About — Hero Banner](screenshots/about-hero.png)
![About — Founders, Trainers & Contact](screenshots/about-team.png)

---

## ✨ Features

- 🌑 **Dark Mode UI** — Sleek, modern dark theme with a curated colour palette
- 🎨 **Custom Design System** — CSS variables, Inter + Outfit fonts, gradient accents
- 🧭 **Sticky Navbar** — Persistent navigation with active page highlighting
- 🖼️ **Hero Banners** — Full-width backgrounds with dark overlays per page
- 💳 **Membership Table** — Four-tier pricing with gradient header and hover effects
- 🃏 **Service Cards** — Responsive card grid with hover animations
- 👥 **Team Profiles** — Circular avatar cards for founders and trainers
- 📄 **XML + XSL** — Dynamic program listing page using XML data and XSL transformation
- ✅ **DTD Validation** — XML structure validated against a Document Type Definition
- 📱 **Responsive** — Adapts cleanly to mobile and tablet screens
- ⚡ **Micro-Animations** — Fade-in effects and hover transitions throughout

---

## 🗂️ Project Structure

```
iron-pulse-gym/
│
├── index.html          # Home page
├── services.html       # Services & membership plans
├── about.html          # About us, team, and contact
├── style.css           # Shared stylesheet (dark theme)
│
├── programs.xml        # Gym programs data (XML)
├── programs.xsl        # XSL stylesheet to render programs
├── programs.dtd        # DTD schema for XML validation
│
└── images/
    ├── hero-home.png       # Home page hero background
    ├── hero-services.png   # Services page hero background
    ├── hero-about.png      # About page hero background
    ├── arnold.jpg          # Trainer — Arnold Schwarzenegger
    ├── ronnie.jpg          # Trainer — Ronnie Coleman
    ├── cbum.png            # Trainer — Chris Bumstead
    ├── spiderman_new.webp  # Founder — Syed Abdullah
    ├── shahrukh.png        # Founder — Khush Kalra
    └── aishwarya.png       # Founder — Arundhathi Siva
```

---

## 🚀 Getting Started

### Prerequisites

All you need is a modern web browser (Chrome, Firefox, Edge, etc.).

### Run Locally

1. **Clone the repo**
   ```bash
   git clone https://github.com/SyedAbdullah26/Woking_Sample_Gym_Website.git
   ```

2. **Open in browser**
   ```bash
   cd Woking_Sample_Gym_Website
   ```
   Double-click `index.html` or use a local server:
   ```bash
   # Using Python
   python -m http.server 8000

   # Using Node.js
   npx serve .
   ```

3. **Navigate** — Use the navbar to explore Home, Services, About, and Programs pages.

> **Note:** The Programs page (`programs.xml`) uses XSL transformation, which requires a web server to work properly in some browsers. Use a local server if the XML page doesn't render.

---

## 🎨 Design Highlights

| Element | Detail |
|---------|--------|
| **Fonts** | [Inter](https://fonts.google.com/specimen/Inter) (body) + [Outfit](https://fonts.google.com/specimen/Outfit) (headings) |
| **Colour Palette** | Dark background `#08090d`, Accent red `#e63946`, Electric blue `#4facfe`, Gold `#f0a500` |
| **Layout** | Flexbox-based responsive grid with max-width containers |
| **Animations** | `fadeInUp` keyframe animation on page load, hover lift effects on cards |
| **Styling** | Glassmorphism-inspired cards, gradient table headers, circular avatar frames |

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|---------|
| **HTML5** | Semantic page structure |
| **CSS3** | Styling, animations, responsive layout |
| **XML** | Structured program data |
| **XSLT** | XML-to-HTML transformation |
| **DTD** | XML schema validation |

---

## 👥 Team

| Name | Role |
|------|------|
| **Syed Abdullah** | Co-Founder / Developer |
| **Khush Kalra** | Co-Founder / Developer |
| **Arundhathi Siva** | Co-Founder / Developer |

---

## 📄 License

This project was developed for academic purposes as part of the **CST1340** coursework at **Middlesex University Dubai**. Feel free to use it as inspiration for your own projects.

---

<div align="center">

**Built with 💪 by the Iron Pulse team**

</div>
