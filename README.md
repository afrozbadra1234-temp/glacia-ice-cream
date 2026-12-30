# Glacia 🍦

A modern, animated ice cream landing page built with React and Vite. Glacia showcases a premium dessert brand experience with smooth scroll, motion effects, and a responsive layout.

## Live Demo

🔗 **[https://glacia-ice-cream.vercel.app](https://glacia-ice-cream.vercel.app)**

## Overview

Glacia is a single-page frontend website designed for an ice cream brand. It includes a hero section with GSAP animations, flavor highlights, testimonials, and a contact section.

## Features

- **Animated hero experience** — GSAP-powered entrance and scroll animations
- **Responsive design** — optimized for desktop, tablet, and mobile screens
- **Smooth scrolling** — powered by Lenis
- **Flavor showcase** — visual product/variant sections
- **Testimonials** — customer review cards
- **Contact section** — store details and message form
- **Modern UI** — warm brand palette and clean component structure

## Tech Stack

- **React 19**
- **Vite 6**
- **GSAP** (animations)
- **Lenis** (smooth scrolling)
- **Lucide React / React Icons**
- **CSS**

## Project Structure

```text
IceCream-Site/
├── public/
│   └── images/
├── src/
│   ├── components/
│   │   ├── Hero.jsx / Hero.css
│   │   ├── Navbar.jsx / Navbar.css
│   │   ├── Chocolate.jsx
│   │   ├── Testimonial.jsx / Testimonial.css
│   │   ├── Footer.jsx / Footer.css
│   │   └── Credit.jsx / credit.css
│   ├── App.jsx
│   ├── App.css
│   ├── main.jsx
│   └── index.css
├── index.html
├── package.json
└── vite.config.js
```

## Getting Started

### Prerequisites

- [Node.js](https://nodejs.org/) (v18+ recommended)
- npm

### Installation

```bash
git clone <your-repo-url>
cd glacia
npm install
```

### Run Locally

```bash
npm run dev
```

Then open the local URL shown in the terminal (usually `http://localhost:5173`).

## Available Scripts

| Command | Description |
|---|---|
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Build for Production

```bash
npm run build
```

The production-ready files will be generated in the `dist/` directory.

## Deployment

**Live site:** [https://glacia-ice-cream.vercel.app](https://glacia-ice-cream.vercel.app)

This project is deployed on [Vercel](https://vercel.com). You can also deploy the `dist/` folder to any static hosting provider, such as:

- Vercel
- Netlify
- GitHub Pages
- Cloudflare Pages

## Customization

- Update brand text/content in `src/components/`
- Replace images in `public/images/`
- Adjust colors and layout in the component CSS files
- Edit the page title/meta in `index.html`

## License

This project is available for personal and educational use.
