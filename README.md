# Data Architect Portfolio Website

A modern, responsive portfolio website designed specifically for Data Architect professionals. This portfolio showcases technical skills, professional experience, and notable projects in an elegant, professional format.

## Features

- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Modern UI/UX**: Clean, professional design with smooth animations
- **Performance Optimized**: Fast loading with optimized assets
- **SEO Friendly**: Semantic HTML structure with proper meta tags
- **Accessibility**: WCAG compliant with proper focus states and aria labels
- **Interactive Elements**: Smooth scrolling, mobile navigation, and form handling

## Sections Included

1. **Hero Section**: Professional introduction with key statistics
2. **About**: Personal summary and core competencies
3. **Skills**: Technical skills organized by category
4. **Projects**: Featured projects with metrics and technologies used
5. **Experience**: Professional timeline with achievements
6. **Certifications**: Professional certifications and education
7. **Contact**: Contact information and form

## Technologies Used

- **HTML5**: Semantic markup structure
- **Color Pallet**:https://colorhunt.co/palette/164863427d9d9bbec8ddf2fd
- **CSS3**: Modern styling with Grid, Flexbox, and animations
- **JavaScript**: Interactive features and form handling
- **Font Awesome**: Professional icons
- **Google Fonts**: Inter font family for clean typography

## Getting Started

### Prerequisites

- A modern web browser
- Git (for version control)
- A text editor or IDE

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/yourusername/portfolio.git
   cd portfolio
   ```

2. Open `index.html` in your web browser or use a local server:
   ```bash
   # Using Python (if installed)
   python -m http.server 8000

   # Using Node.js (if installed)
   npx serve .
   ```

3. Navigate to `http://localhost:8000` (or the specified port) in your browser

## Customization

### Personal Information

Update the following sections in `index.html`:

1. **Header/Title**: Replace "Your Name" with your actual name
2. **Contact Information**: Update email, phone, LinkedIn, and GitHub links
3. **Professional Summary**: Customize the about section content
4. **Skills**: Update the skill tags to match your expertise
5. **Projects**: Replace example projects with your actual work
6. **Experience**: Update with your professional background
7. **Certifications**: Add your actual certifications and education

### Styling

The website uses CSS custom properties for easy theming. Key variables are defined in `styles.css`:

```css
:root {
  --primary-color: #667eea;
  --secondary-color: #764ba2;
  --text-color: #333;
  --background-color: #ffffff;
}
```

### Images

Add your professional photos and project screenshots:

1. Create an `images` folder
2. Add your profile photo as `images/profile.jpg`
3. Add project screenshots as `images/project-1.jpg`, etc.
4. Update the `src` attributes in the HTML

## Deployment

### GitHub Pages

1. Push your code to a GitHub repository
2. Go to Settings → Pages
3. Select "Deploy from a branch"
4. Choose "main" branch and "/ (root)" folder
5. Your site will be available at `https://yourusername.github.io/portfolio`

### Netlify

1. Connect your GitHub repository to Netlify
2. Set build settings:
   - Build command: (leave empty)
   - Publish directory: `/`
3. Deploy automatically on push to main branch

### Vercel

1. Import your GitHub repository to Vercel
2. No build configuration needed
3. Deploy automatically on push

### Custom Domain

If you have a custom domain:

1. Add a `CNAME` file with your domain name
2. Configure DNS settings with your domain provider
3. Update deployment platform settings

## File Structure

```
portfolio/
├── index.html          # Main HTML file
├── styles.css          # CSS styling
├── README.md           # This file
└── images/             # (Create this folder for images)
    ├── profile.jpg
    └── project-*.jpg
```

## Browser Support

- Chrome 60+
- Firefox 60+
- Safari 12+
- Edge 79+

## Performance

The website is optimized for performance:

- Minimal HTTP requests
- Optimized CSS (single file)
- Efficient JavaScript
- Web font optimization
- Image optimization recommended

## SEO Optimization

- Semantic HTML structure
- Meta descriptions and keywords
- Proper heading hierarchy
- Alt text for images
- Structured data ready

## Accessibility

- WCAG 2.1 AA compliant
- Keyboard navigation support
- Screen reader friendly
- High contrast ratios
- Focus indicators

## Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Contact

Your Name - [your.email@example.com](mailto:your.email@example.com)

Project Link: [https://github.com/yourusername/portfolio](https://github.com/yourusername/portfolio)

## Acknowledgments

- Font Awesome for icons
- Google Fonts for typography
- CSS Grid and Flexbox for layout
- Modern web development best practices

---

**Note**: Remember to update all placeholder content with your actual information before deploying the website. This includes personal details, project information, and contact details.