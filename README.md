# 🎨 Color Store

> A Modern, Interactive Learning Platform for Music Courses Built with Next.js & React

[![Next.js](https://img.shields.io/badge/Next.js-14+-black?style=flat-square&logo=nextdotjs)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18+-blue?style=flat-square&logo=react)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5+-blue?style=flat-square&logo=typescript)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3+-06B6D4?style=flat-square&logo=tailwindcss)](https://tailwindcss.com/)

## ✨ Features

- 🎓 **Interactive Course Catalog** - Browse and explore music courses with beautiful 3D card animations
- 🎯 **Featured Courses** - Highlight your best courses with eye-catching cards
- 👥 **Instructor Profiles** - Showcase talented instructors with animated tooltips
- 💬 **Testimonials** - Display student reviews with smooth carousel animations
- 📱 **Responsive Design** - Fully responsive layout that works on all devices
- ✨ **Smooth Animations** - Modern UI animations including moving borders, sticky scroll, and background effects
- 🌙 **Dark Mode Ready** - Beautiful dark theme throughout the application
- 🚀 **Performance Optimized** - Optimized for speed and SEO with Next.js

## 🛠️ Tech Stack

- **Framework**: [Next.js 14+](https://nextjs.org/) - React framework with SSR support
- **Language**: [TypeScript](https://www.typescriptlang.org/) - Type-safe JavaScript
- **Styling**: [Tailwind CSS](https://tailwindcss.com/) - Utility-first CSS framework
- **Animations**: Custom React hooks with CSS transforms
- **UI Components**: Custom-built reusable components with Aceternity UI patterns
- **Image Optimization**: Next.js Image component
- **Bundler**: PostCSS for style processing

## 📁 Project Structure

```
Color Store/
├── src/
│   ├── app/                          # Next.js App Router
│   │   ├── layout.tsx               # Root layout
│   │   ├── page.tsx                 # Home page
│   │   ├── globals.css              # Global styles
│   │   ├── courses/                 # Courses page
│   │   └── contact/                 # Contact page
│   │
│   ├── components/                   # Reusable React components
│   │   ├── FeaturedCourses.tsx      # Featured courses section
│   │   ├── Footer.tsx               # Footer component
│   │   ├── HeroSection.tsx          # Hero banner section
│   │   ├── Instructors.tsx          # Instructors showcase
│   │   ├── Navbar.tsx               # Navigation bar
│   │   ├── TestimonialCards.tsx     # Student testimonials
│   │   ├── UpcomingWebinars.tsx     # Webinar listings
│   │   ├── WhyChooseUs.tsx          # USP section
│   │   └── ui/                      # Custom UI components
│   │       ├── 3d-card.tsx          # 3D card with mouse tracking
│   │       ├── animated-tooltip.tsx # Animated tooltips
│   │       ├── background-beams.tsx # Beam animation background
│   │       ├── background-gradient.tsx
│   │       ├── card-hover-effect.tsx
│   │       ├── infinite-moving-cards.tsx
│   │       ├── moving-border.tsx
│   │       ├── navbar-menu.tsx
│   │       ├── Spotlight.tsx
│   │       ├── sticky-scroll-reveal.tsx
│   │       └── wavy-background.tsx
│   │
│   ├── data/                        # Static data
│   │   └── music_courses.json       # Course data
│   │
│   └── utils/                       # Utility functions
│       └── cn.ts                    # Class name utility
│
├── public/                          # Static assets
│   └── courses/                     # Course images
│
├── next.config.mjs                  # Next.js configuration
├── tailwind.config.ts               # Tailwind CSS config
├── tsconfig.json                    # TypeScript configuration
├── postcss.config.js                # PostCSS configuration
└── package.json                     # Dependencies & scripts
```

## 🚀 Getting Started

### Prerequisites

- Node.js 16.8+ 
- npm or yarn package manager

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/DivyanshJain907/Color-Store.git
   cd "Color Store"
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Set up environment variables** (if needed)
   ```bash
   cp .env.example .env.local
   ```

4. **Run the development server**
   ```bash
   npm run dev
   ```

5. **Open your browser**
   Navigate to [http://localhost:3000](http://localhost:3000)

## 📦 Available Scripts

```bash
# Development
npm run dev              # Start dev server with hot reload

# Production
npm run build            # Build for production
npm run start            # Start production server

# Code Quality
npm run lint             # Run ESLint
```

## 🎨 Key Components

### CardContainer (3D Card)
Interactive 3D card component with mouse-tracking rotation and scale effects. Perfect for course cards and content showcases.

```tsx
<CardContainer>
  <CardBody>
    <CardItem>Content</CardItem>
  </CardBody>
</CardContainer>
```

### InfiniteMovingCards
Smoothly animated carousel that loops infinitely. Great for testimonials and featured content.

### AnimatedTooltip
Tooltip component with smooth entrance animations. Ideal for instructor profiles.

### MovingBorder
Animated border effect that creates a glowing, moving border around content.

## 🌐 Pages

- **Home (`/`)** - Hero section, featured courses, why choose us, instructors, testimonials, webinars
- **Courses (`/courses`)** - Full course catalog with 3D card animations
- **Contact (`/contact`)** - Contact information and form
- **About** - Information about the platform

## 📱 Responsive Design

The application is fully responsive and optimized for:
- 📱 Mobile devices (320px+)
- 📱 Tablets (768px+)
- 💻 Desktop (1024px+)
- 🖥️ Large screens (1280px+)

## ⚡ Performance

- ✅ Next.js Image Optimization
- ✅ Code Splitting & Lazy Loading
- ✅ CSS-in-JS for optimal styling
- ✅ SEO-friendly metadata
- ✅ Optimized animations with CSS transforms

## 🚢 Deployment

### Vercel (Recommended)
The easiest way to deploy a Next.js application:

1. Push your code to GitHub
2. Import the repository in [Vercel](https://vercel.com)
3. Vercel will auto-detect Next.js and configure build settings
4. Your app will be live in minutes!

```bash
vercel deploy
```

### Other Platforms
- **Netlify** - Supports Next.js deployments
- **AWS** - Use Amplify or EC2
- **Docker** - Build and containerize the application

## 📝 Configuration

### Tailwind CSS
Customize colors and themes in `tailwind.config.ts`

### TypeScript
Adjust compiler options in `tsconfig.json`

### Next.js
Modify settings in `next.config.mjs`

## 🔧 Troubleshooting

### Build Errors
- Clear `.next` folder: `rm -rf .next`
- Reinstall dependencies: `rm -rf node_modules && npm install`
- Check Node.js version compatibility

### Port Already in Use
```bash
npm run dev -- -p 3001  # Use different port
```

### CSS Not Loading
- Ensure Tailwind config includes correct paths
- Clear Next.js cache: `npm run dev -- --no-cache`

## 📚 Learning Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/)

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

This project is licensed under the MIT License - see the LICENSE file for details.

## 👨‍💻 Author

**Divyansh Jain**
- GitHub: [@DivyanshJain907](https://github.com/DivyanshJain907)

## 💡 Future Enhancements

- [ ] User authentication system
- [ ] Payment integration for course enrollment
- [ ] Progress tracking and certificates
- [ ] Student dashboard
- [ ] Admin panel for course management
- [ ] Video streaming integration
- [ ] Discussion forums
- [ ] Email notifications

## 📞 Support

If you have any questions or need help, please:
1. Check the documentation
2. Open an issue on GitHub
3. Reach out to the maintainers

---

<div align="center">

**Made with ❤️ by Divyansh Jain**

[⭐ Star this repo](https://github.com/DivyanshJain907/Color-Store) if you find it helpful!

</div>
