# Nebula Studio - Creative Agency Website

A stunning, multi-page creative agency website built with **React**, **Framer Motion**, **Three.js**, and **Tailwind CSS**. Features smooth page transitions, an interactive 3D particle background, custom cursor effects, and a fully responsive design.

## ✨ Features

- **5 Full Pages**: Home, Work, Services, About, Contact
- **3D Interactive Background**: Dynamic particle system with Three.js
- **Smooth Page Transitions**: Powered by Framer Motion (AnimatePresence)
- **Custom Animated Cursor**: Interactive cursor with hover scaling effects
- **Fully Responsive**: Mobile-friendly layout with Tailwind CSS
- **Modern Aesthetic**: Gradient text, glassmorphism, and neon accents

## 🛠️ Technologies Used

- **React 18** - UI Library
- **Framer Motion** - Page transitions & animations
- **Three.js** - 3D particle background & WebGL
- **Tailwind CSS** - Styling & responsive design
- **JavaScript (ES6)** - Core logic

## 🚀 Getting Started

### Prerequisites
- Any modern web browser
- Local development server (optional, but recommended)

### Installation

1. **Clone or download** the HTML file
2. **No build step required** - The project uses CDN imports and ES modules
3. **Open the file** in a modern browser:
   - Double-click the `.html` file, OR
   - Use a local server (e.g., `npx serve .` or Live Server extension)

### Development
The entire application is contained in a single HTML file with inline `<script type="module">`. To modify:
- Edit the Three.js particle parameters (colors, count, rotation speed)
- Update project data in `WorkPage` component
- Modify services or contact info in respective components
- Adjust Tailwind classes for styling changes

## 📁 Project Structure

```
index.html
├── Three.js Background (particle system)
├── Custom Cursor Component
├── Navigation Bar
├── Page Components:
│   ├── HomePage
│   ├── WorkPage
│   ├── ServicesPage
│   ├── AboutPage
│   └── ContactPage
└── Main App with AnimatePresence
```

## 🎨 Customization

- **Colors**: Primary accent is `#ff3366` - search and replace in Tailwind classes
- **3D Scene**: Modify `particlesCount`, colors, or camera movement in the `ThreeBackground` useEffect
- **Content**: Update project titles, service descriptions, and contact information in respective page components
- **Animations**: Adjust Framer Motion transitions (duration, delay, spring values) in `PageTransition` or individual motion components

## 📱 Responsive Breakpoints

- Mobile: `default` (Tailwind's mobile-first)
- Tablet/Desktop: `md:` prefix for layouts (`grid md:grid-cols-2`)

## 📄 License

MIT - Free for personal and commercial use

## 🌐 Live Demo

Open the HTML file directly in any modern browser (Chrome, Firefox, Safari, Edge recommended for best Three.js performance).

---

**Created with React, Framer Motion & Three.js** ✨