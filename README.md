# TTSL India Landing Page

A professional, fully-functional landing page for Thiagarajar Telekom Solutions (TTSL) India - a telecom company specializing in wireless design, RF engineering, and testing services.

## Features

- **Pure HTML, CSS, and JavaScript** - No frameworks required
- **Fully Responsive** - Works seamlessly on desktop, tablet, and mobile devices
- **Professional Design** - Corporate-appropriate design for B2B telecom services
- **Medium Animations** - Subtle scroll animations and hover effects
- **Complete Sections**:
  - Hero section with call-to-action
  - About section with vision and mission
  - Services showcase (6 key services)
  - Products catalog
  - Client statistics
  - Contact form with validation
  - Professional footer

## File Structure

```
project/
├── index.html      # Main HTML structure
├── styles.css      # All styling and responsive design
├── script.js       # JavaScript functionality
└── README.md       # This file
```

## How to Use

### Option 1: Open Locally
Simply open `index.html` in any modern web browser (Chrome, Firefox, Safari, Edge).

### Option 2: Run Development Server
```bash
npm install
npm run dev
```

### Option 3: Build for Production
```bash
npm run build
```
The production-ready files will be in the `dist/` folder.

## Customization Guide

### Updating Colors
Edit the CSS variables in `styles.css`:
```css
:root {
    --primary-color: #0066cc;    /* Main brand color */
    --secondary-color: #00a3e0;  /* Accent color */
    --accent-color: #ff6b35;     /* Highlight color */
}
```

### Updating Content
1. **Company Information**: Edit text in `index.html`
2. **Services**: Modify the `.service-card` sections
3. **Products**: Update the `.product-category` sections
4. **Contact Details**: Change information in the contact section

### Adding New Sections
1. Add HTML structure in `index.html`
2. Style with CSS in `styles.css`
3. Add functionality in `script.js` if needed

## Features Included

### Navigation
- Smooth scrolling to sections
- Mobile-responsive hamburger menu
- Fixed header with scroll effect

### Animations
- Fade-in on scroll for cards
- Number counting animation for statistics
- Hover effects on interactive elements
- Smooth transitions throughout

### Contact Form
- Client-side validation
- Email format verification
- Success/error messages
- Form data logged to console (ready for backend integration)

### Responsive Design
- Mobile-first approach
- Breakpoints at 768px and 480px
- Optimized touch targets for mobile
- Readable typography across devices

## Browser Support
- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Performance
- Fast loading times
- Optimized CSS and JavaScript
- No external dependencies
- Minimal file sizes

## Deployment

### To Host Online:
1. Upload all files (`index.html`, `styles.css`, `script.js`) to your web server
2. Or use the `dist/` folder after running `npm run build`
3. Compatible with any static hosting service:
   - GitHub Pages
   - Netlify
   - Vercel
   - Traditional web hosting

## Notes

- Contact form currently logs data to console. Integrate with your backend API for actual form submission.
- All content is based on TTSL India's actual services and products
- Images/logos can be added by inserting `<img>` tags in the appropriate sections
- Professional color scheme suitable for corporate B2B clients

## Support

For questions or modifications, refer to the inline comments in each file for guidance on specific sections.

---

**Built with**: HTML5, CSS3, JavaScript (ES6+)
**Design**: Professional corporate theme for telecom industry
**Status**: Production-ready