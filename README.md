"# Animated Portfolio - Modern Developer Portfolio

A minimalist, immersive portfolio website inspired by high-end design studios. Features smooth animations, clean typography, and a professional aesthetic perfect for showcasing your backend development work.

## ✨ Features

- **Immersive Design**: Clean, minimalist aesthetic with focus on typography
- **Smooth Animations**: Intersection Observer API for scroll-triggered animations
- **Custom Cursor**: Interactive cursor effects (desktop only)
- **Responsive Layout**: Fully responsive design that works on all devices
- **Performance Optimized**: Lazy loading images, debounced scroll events
- **Dark Theme**: Professional dark color scheme with excellent contrast
- **Parallax Effects**: Subtle parallax scrolling on hero section
- **Mobile Menu**: Touch-friendly navigation for mobile devices

## 🚀 Quick Start

1. **Clone or download this repository**
2. **Open `index.html` in your browser**
3. **Customize the content** (see below)

No build process required! It's vanilla HTML, CSS, and JavaScript.

## 🎨 Customization Guide

### 1. Personal Information

**Edit `index.html`:**

```html
<!-- Update your name in navigation and hero -->
<a href="#home" class="logo">Your Name</a>

<!-- Update hero title and subtitle -->
<h1 class="hero-title">
    Your Tagline Here<br>
    Second Line<br>
    Third Line.
</h1>
```

### 2. Projects/Work Section

Replace the placeholder projects with your own work:

```html
<div class="project fade-in">
    <div class="project-image">
        <img src="your-project-image.jpg" alt="Project Name">
    </div>
    <div class="project-content">
        <span class="project-number">Recent Work - 1/3</span>
        <h3 class="project-title">Your Project Name</h3>
        <p class="project-description">
            Your project description here...
        </p>
        <div class="project-tags">
            <span class="tag">Technology 1</span>
            <span class="tag">Technology 2</span>
        </div>
    </div>
</div>
```

### 3. Contact Information

Update email addresses and social links:

```html
<!-- Search for "amrit@example.com" and replace with your email -->
<!-- Update social links in footer -->
<a href="https://github.com/yourusername" class="footer-link">GitHub</a>
```

### 4. Color Scheme

Modify colors in `styles.css`:

```css
:root {
    --color-bg: #0a0a0a;          /* Background color */
    --color-text: #e5e5e5;        /* Main text color */
    --color-text-muted: #999999;  /* Secondary text */
    --color-accent: #ffffff;      /* Accent/button color */
    --color-border: #2a2a2a;      /* Border color */
}
```

### 5. Typography

Change the font in `index.html`:

```html
<!-- Replace Inter with your preferred Google Font -->
<link href="https://fonts.googleapis.com/css2?family=YourFont:wght@300;400;500;600;700&display=swap" rel="stylesheet">
```

Then update in `styles.css`:

```css
:root {
    --font-primary: 'YourFont', sans-serif;
}
```

### 6. Images

Replace project images:
- Use high-quality images (minimum 1200px wide)
- Optimize images before uploading (use tools like TinyPNG)
- Recommended format: JPEG for photos, PNG for graphics
- Update `src` attributes in the `<img>` tags

## 📁 Project Structure

```
animated_portfolio/
│
├── index.html          # Main HTML file
├── styles.css          # All styling and animations
├── script.js           # Interactive features
└── README.md          # This file
```

## 🎯 Key Features Explained

### Scroll Animations
Elements fade in as you scroll using Intersection Observer API. Add the `fade-in` class to any element you want to animate:

```html
<div class="fade-in">Your content here</div>
```

### Custom Cursor
An elegant cursor effect that follows your mouse (desktop only). Automatically hides on mobile devices.

### Responsive Navigation
- Desktop: Horizontal navigation bar
- Mobile: Hamburger menu with smooth transitions

### Performance
- Debounced scroll events
- Lazy loading images
- Optimized animations with CSS transforms
- Minimal JavaScript overhead

## 🌐 Deployment Options

### GitHub Pages (Free)

1. Create a new repository on GitHub
2. Upload all files
3. Go to Settings → Pages
4. Select main branch as source
5. Your site will be live at: `https://yourusername.github.io/repository-name/`

### Netlify (Free)

1. Sign up at [netlify.com](https://netlify.com)
2. Drag and drop your project folder
3. Done! Automatic HTTPS included

### Vercel (Free)

1. Sign up at [vercel.com](https://vercel.com)
2. Import your GitHub repository
3. Deploy with one click

## 🔧 Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 💡 Tips for Best Results

1. **Use High-Quality Images**: Your work deserves premium presentation
2. **Keep Descriptions Concise**: Let your work speak for itself
3. **Update Regularly**: Keep your portfolio fresh with recent projects
4. **Test on Mobile**: Many visitors will view on mobile devices
5. **Optimize Performance**: Compress images, minimize scripts
6. **Add Analytics**: Consider adding Google Analytics to track visitors

## 🎨 Customization Ideas

- Add a blog section
- Include client testimonials
- Add case study pages
- Integrate a contact form (using Formspree or similar)
- Add more sophisticated animations with GSAP
- Include a skills/technologies timeline
- Add dark/light theme toggle

## 📝 Content Guidelines

**Hero Section**: Make it punchy and memorable
- Focus on what you do and how you do it differently
- Keep it to 2-3 lines maximum
- Use active, confident language

**Projects**: Show your best work only
- 3-5 projects maximum
- Include context (problem, solution, impact)
- Use real project images, not stock photos
- Highlight technical challenges and solutions

**About Section**: Keep it professional but personal
- Focus on your approach and methodology
- Mention key technical expertise
- Keep it concise (3-4 paragraphs max)

## 🐛 Troubleshooting

**Animations not working?**
- Check browser console for errors
- Ensure JavaScript is enabled
- Try clearing browser cache

**Layout issues on mobile?**
- Check viewport meta tag is present
- Test on actual devices, not just browser dev tools

**Images not loading?**
- Verify image paths are correct
- Check file names match exactly (case-sensitive)
- Ensure images are in the correct directory

## 📧 Support

For questions or issues, feel free to:
- Open an issue on GitHub
- Contact me at: your-email@example.com

## 📄 License

This project is open source and available under the MIT License.

---

**Built with ❤️ using vanilla HTML, CSS, and JavaScript**

*No frameworks, no dependencies, just clean code.*"
