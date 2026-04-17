# A.N Industries - Engineering Steel & Industrial Piping

[![React](https://img.shields.io/badge/React-19.2.0-blue.svg)](https://reactjs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9.3-blue.svg)](https://www.typescriptlang.org/)
[![Vite](https://img.shields.io/badge/Vite-7.2.4-yellow.svg)](https://vitejs.dev/)
[![TailwindCSS](https://img.shields.io/badge/TailwindCSS-4.1.18-blue.svg)](https://tailwindcss.com/)
[![Three.js](https://img.shields.io/badge/Three.js-0.182.0-black.svg)](https://threejs.org/)

A modern, interactive corporate website for A.N Industries, Pakistan's premier manufacturer of high-quality M.S. and G.I. pipes since 1991. Built with cutting-edge web technologies to showcase industrial excellence through immersive 3D experiences and responsive design.

## 🌟 Overview

A.N Industries has evolved from a local manufacturing unit into Pakistan's premier authority in steel pipe and conduit solutions. This website serves as a digital showcase of our legacy of trust, engineered precision, and hardened reliability in the industrial piping sector.

## ✨ Features

### 🎨 Modern UI/UX
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Dark Theme**: Industrial aesthetic with blue accent colors
- **Smooth Animations**: Powered by Framer Motion for fluid interactions
- **3D Elements**: Interactive 3D backgrounds and tilt cards using Three.js

### 🏭 Product Showcase
- **G.I. Pipes**: Galvanized Iron Pipes with anti-corrosive coating
- **M.S. Pipes**: Mild Steel Hollow Sections for structural applications
- **Scaffolding Tubes**: BS 1139 certified construction safety systems
- **Interactive Catalogue**: Detailed specifications and technical information

### 📊 Business Sections
- **Company Profile**: Heritage and values since 1991
- **Client Portfolio**: Trusted by industry leaders (Bestway, DG Khan, Festo, etc.)
- **Features Section**: Industrial capabilities and quality assurance
- **Contact Integration**: Seamless inquiry and consultation forms

### 🚀 Performance
- **Fast Loading**: Vite-powered build system
- **Lazy Loading**: Optimized component loading for better performance
- **SEO Optimized**: Meta tags and structured content
- **Accessibility**: Semantic HTML and keyboard navigation

## 🛠️ Technology Stack

### Frontend Framework
- **React 19.2.0** - Modern React with concurrent features
- **TypeScript 5.9.3** - Type-safe development
- **Vite 7.2.4** - Lightning-fast build tool and dev server

### Styling & Animation
- **TailwindCSS 4.1.18** - Utility-first CSS framework
- **Framer Motion 12.24.11** - Production-ready motion library
- **Lucide React** - Beautiful icon library

### 3D & Interactive Elements
- **Three.js 0.182.0** - 3D graphics library
- **@react-three/fiber 9.5.0** - React renderer for Three.js
- **@react-three/drei 10.7.7** - Useful helpers for React Three Fiber

### Routing & Navigation
- **React Router DOM 7.12.0** - Declarative routing
- **React Scroll 1.9.3** - Smooth scrolling within pages

### UI Components
- **Radix UI** - Accessible component primitives
- **React Icons 5.5.0** - Popular icon packs

## 🚀 Getting Started

### Prerequisites
- Node.js (version 18 or higher)
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/malikimran-khan/Iqbal-Pipe-traders.git
   cd Iqbal-Pipe-traders
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start development server**
   ```bash
   npm run dev
   ```

4. **Open your browser**
   Navigate to `http://localhost:5173` to view the website.

### Build for Production

```bash
npm run build
```

The built files will be in the `dist` directory.

### Preview Production Build

```bash
npm run preview
```

## 📁 Project Structure

```
src/
├── components/
│   ├── Header.tsx          # Navigation header
│   ├── Footer.tsx          # Site footer
│   └── 3d/
│       ├── Background3D.tsx # 3D background component
│       └── TiltCard.tsx     # Interactive tilt cards
├── pages/
│   ├── catalogue/
│   │   └── Catalogue.tsx    # Product catalogue page
│   ├── clients/
│   │   └── Clients.tsx      # Client testimonials & logos
│   ├── contact/
│   │   └── Contact.tsx      # Contact form and information
│   ├── product/
│   │   └── Product.tsx      # Product showcase
│   ├── Profile/
│   │   └── Profile.tsx      # Company profile and values
│   └── slider/
│       ├── FeaturesSection.tsx
│       ├── IndustrialSlider3D.tsx
│       ├── Slide.tsx
│       ├── Slide1.tsx - Slide5.tsx
│       └── SlideMain.tsx
├── App.tsx                 # Main application component
├── App.css                 # Global styles
├── index.css               # Tailwind imports
└── main.tsx               # Application entry point
```

## 🎯 Key Components

### 3D Background System
Interactive 3D environments that respond to user scroll and mouse movement, creating an immersive industrial experience.

### Product Catalogue
Dynamic product display with filtering, detailed specifications, and smooth transitions between product views.

### Client Showcase
Rotating testimonials and client logos with hover effects and smooth animations.

### Responsive Navigation
Sticky header with smooth scroll navigation and mobile-friendly hamburger menu.

## 🔧 Development

### Available Scripts

- `npm run dev` - Start development server with hot reload
- `npm run build` - Build for production
- `npm run lint` - Run ESLint for code quality
- `npm run preview` - Preview production build locally

### Code Quality
- **ESLint**: Configured with React and TypeScript rules
- **TypeScript**: Strict type checking enabled
- **Prettier**: Code formatting (via ESLint)

### Environment Variables
Create a `.env` file in the root directory for environment-specific configurations:

```env
VITE_API_URL=your_api_url
VITE_CONTACT_EMAIL=contact@anindustries.com
```

## 🌐 Deployment

### Vercel (Recommended)
1. Connect your GitHub repository to Vercel
2. Configure build settings:
   - Build Command: `npm run build`
   - Output Directory: `dist`
   - Install Command: `npm install`

### Netlify
1. Connect repository to Netlify
2. Set build command to `npm run build`
3. Set publish directory to `dist`

### Manual Deployment
1. Build the project: `npm run build`
2. Upload the `dist` folder contents to your web server

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

### Development Guidelines
- Follow TypeScript best practices
- Use semantic commit messages
- Ensure responsive design
- Test on multiple browsers
- Maintain accessibility standards

## 📄 License

This project is proprietary software owned by A.N Industries. All rights reserved.

## 📞 Contact

**A.N Industries**
- Website: [anindustries.com](https://anindustries.com)
- Email: info@anindustries.com
- Phone: +92-42-1234567
- Address: Lahore, Pakistan

**Technical Support**
- Repository: [GitHub](https://github.com/malikimran-khan/Iqbal-Pipe-traders)
- Issues: [Report Bug](https://github.com/malikimran-khan/Iqbal-Pipe-traders/issues)

## 🙏 Acknowledgments

- **Three.js Community** - For the amazing 3D graphics library
- **React Ecosystem** - For the robust frontend framework
- **TailwindCSS Team** - For the utility-first CSS framework
- **Framer Motion** - For smooth animations and interactions

---

*Built with ❤️ for industrial excellence since 1991*
import reactDom from 'eslint-plugin-react-dom'

export default defineConfig([
  globalIgnores(['dist']),
  {
    files: ['**/*.{ts,tsx}'],
    extends: [
      // Other configs...
      // Enable lint rules for React
      reactX.configs['recommended-typescript'],
      // Enable lint rules for React DOM
      reactDom.configs.recommended,
    ],
    languageOptions: {
      parserOptions: {
        project: ['./tsconfig.node.json', './tsconfig.app.json'],
        tsconfigRootDir: import.meta.dirname,
      },
      // other options...
    },
  },
])
```
