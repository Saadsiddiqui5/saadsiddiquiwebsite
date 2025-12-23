# DNBC - Daily News & Broadcasting Corporation

A professional, responsive news website built with modern web technologies, featuring comprehensive news coverage, interactive elements, and a user-friendly design.

## 📋 Project Overview

**Project Title:** DNBC – Global News and Reporting Website  
**Technology Stack:** HTML5, CSS3, JavaScript, Bootstrap 5, Geolocation API, Google Maps Embed  
**Platform:** Multi-platform (Windows, Mac, Linux)  
**Browsers Supported:** Chrome, Edge, Firefox, Safari, IE11+

## 🏗️ Website Structure

### Core Pages
- **`index.html`** - Homepage with hero section, latest news, and trending topics
- **`about.html`** - About Us page with company history, team, and values
- **`world.html`** - Today in World with international news and country flags
- **`sports.html`** - Sports news categorized by different sports
- **`business.html`** - Business & Finance with market data and economic news
- **`cities.html`** - Top Cities with geolocation integration and city-specific news
- **`contact.html`** - Contact Us with Google Maps integration and contact forms
- **`feedback.html`** - Feedback page with star rating system and validation

### Assets
- **`css/styles.css`** - Main stylesheet with responsive design
- **`js/scripts.js`** - Interactive JavaScript functionality

## 🎨 Design Features

### Color Palette
- **Primary:** Dark Blue (#1A2A5B)
- **Secondary:** Red (#E63946)  
- **Background:** White (#FFFFFF)
- **Text:** Dark Gray (#333333)
- **Light Gray:** (#F8F9FA)

### Key Design Elements
- ✅ Modern, professional news layout
- ✅ Bootstrap 5 responsive grid system
- ✅ Font Awesome icons integration
- ✅ Consistent navigation across all pages
- ✅ Interactive hover effects and animations
- ✅ Mobile-first responsive design

## 🚀 Features & Functionality

### Homepage Features
- Hero section with featured headlines
- Latest news cards with category badges
- Trending topics sidebar
- Newsletter subscription
- Dynamic date/time display
- Social media integration

### Interactive Elements
- Back to top button with smooth scrolling
- Animated news cards with hover effects
- Responsive navigation menu
- Form validation and user feedback
- Star rating system
- Geolocation integration

### Navigation & UX
- Fixed top navigation bar
- Consistent header and footer
- Breadcrumb navigation
- Smooth scroll effects
- Mobile-responsive menu

## 🌍 Advanced Features

### Geolocation Integration
- User location detection on Cities page
- Distance calculation to major cities
- Interactive map placeholders for Google Maps API
- Location-based content customization

### Form Functionality
- **Contact Form:** Full contact form with validation
- **Feedback Form:** Comprehensive feedback with star ratings
- **Newsletter Subscription:** Email collection with validation
- **Form Validation:** Client-side validation with error messages

### Maps Integration
- Google Maps embed on Contact page
- Interactive city maps on Cities page
- Location markers for DNBC offices worldwide
- Responsive map containers

## 📱 Responsive Design

### Breakpoints
- **Mobile:** < 576px
- **Tablet:** 576px - 768px  
- **Desktop:** 768px - 992px
- **Large Desktop:** > 992px

### Mobile Features
- Collapsible navigation menu
- Touch-friendly buttons and links
- Optimized image sizes
- Readable typography on small screens
- Simplified layouts for better mobile UX

## 🔧 Technical Implementation

### HTML5 Features
- Semantic HTML elements (`<header>`, `<nav>`, `<section>`, `<article>`, `<footer>`)
- Proper accessibility attributes
- SEO-optimized meta tags
- Structured data markup ready

### CSS3 Features
- Flexbox and CSS Grid layouts
- CSS custom properties (variables)
- Media queries for responsiveness
- CSS animations and transitions
- Modern box model usage

### JavaScript Functionality
- **DOM Manipulation:** Dynamic content updates
- **Event Handling:** User interactions and form submissions
- **Geolocation API:** Location detection and distance calculation
- **Form Validation:** Real-time form validation
- **Smooth Scrolling:** Enhanced navigation experience
- **LocalStorage:** User preferences (future enhancement)

## 🏃‍♂️ Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- Local web server (optional, for full functionality)
- Internet connection (for CDN resources)

### Installation

1. **Clone or Download**
   ```bash
   # Option 1: Clone repository (if using Git)
   git clone [repository-url]
   
   # Option 2: Download ZIP and extract
   ```

2. **Navigate to Project Directory**
   ```bash
   cd "DNBC 2"
   ```

3. **Open in Browser**
   - **Simple Method:** Double-click `index.html`
   - **Local Server Method:** Use a local server for full functionality
   
   ```bash
   # Using Python 3
   python -m http.server 8000
   
   # Using Node.js (with http-server installed)
   npx http-server
   
   # Using PHP
   php -S localhost:8000
   ```

4. **Access Website**
   - Direct File: `file:///path/to/index.html`
   - Local Server: `http://localhost:8000`

## 🌐 Browser Compatibility

### Fully Supported
- ✅ Chrome 80+
- ✅ Firefox 75+
- ✅ Safari 13+
- ✅ Edge 80+

### Legacy Support
- ✅ Internet Explorer 11+ (with some feature degradation)

### Testing Recommendations
- Test on multiple browsers
- Verify responsive design on different screen sizes
- Check form functionality
- Validate geolocation features
- Test with slow internet connections

## 📊 Performance Optimization

### Image Optimization
- Placeholder images used for demonstration
- Responsive image sizing
- Lazy loading ready (implementation optional)

### Code Optimization
- Minified CSS and JavaScript (production ready)
- CDN usage for external libraries
- Optimized font loading
- Efficient CSS selectors

### Loading Performance
- Critical CSS inlined (optional enhancement)
- Non-blocking JavaScript loading
- Optimized asset delivery
- Compressed resources

## 🔒 Security Features

### Form Security
- Input validation and sanitization
- CSRF protection ready
- XSS prevention measures
- Secure form submission handling

### Privacy Compliance
- Geolocation permission handling
- User consent for data collection
- Privacy policy integration ready
- GDPR compliance considerations

## 📈 SEO & Accessibility

### SEO Features
- Semantic HTML structure
- Meta tags optimization
- Open Graph tags ready
- Structured data markup ready
- Clean URL structure

### Accessibility Features
- ARIA labels and roles
- Keyboard navigation support
- Screen reader compatibility
- High contrast color scheme
- Alt text for images
- Focus management

## 🛠️ Customization Guide

### Color Scheme Customization
```css
:root {
    --primary-color: #1A2A5B;     /* Main brand color */
    --secondary-color: #E63946;   /* Accent color */
    --background-color: #FFFFFF;  /* Background */
    --text-color: #333333;        /* Text color */
}
```

### Adding New Pages
1. Create new HTML file following existing structure
2. Update navigation in all files
3. Add corresponding styles in `styles.css`
4. Update JavaScript for interactive elements

### Content Management
- Update news content in respective HTML files
- Modify team information in `about.html`
- Update contact details across all pages
- Customize footer information

## 🎯 Future Enhancements

### Phase 2 Features
- [ ] CMS Integration (WordPress/Strapi)
- [ ] Search functionality
- [ ] User authentication system
- [ ] Comment system for articles
- [ ] Social media sharing buttons
- [ ] Push notifications
- [ ] Dark mode toggle

### Technical Improvements
- [ ] Service Worker implementation
- [ ] Progressive Web App (PWA) features
- [ ] Advanced caching strategies
- [ ] Database integration
- [ ] API development for dynamic content
- [ ] Analytics integration
- [ ] A/B testing implementation

## 📞 Support & Contact

### Technical Support
- **Email:** tech-support@dnbc.com
- **Documentation:** Available in project files
- **Issues:** Report via GitHub Issues (if applicable)

### Project Information
- **Version:** 1.0.0
- **Last Updated:** October 2024
- **Author:** [Your Name]
- **License:** [Your License]

## 📝 License

This project is created as an educational/portfolio project. Please respect copyright laws and attribution requirements when using this code.

---

**DNBC - Daily News & Broadcasting Corporation**  
*Your trusted source for global news and information since 2024*