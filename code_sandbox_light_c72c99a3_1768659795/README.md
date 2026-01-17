# Bold Booth - Wedding Edition Website

A professional, responsive single-page website showcasing Bold Booth's interactive wedding entertainment kiosk system.

## 🎉 Project Overview

Bold Booth - Wedding Edition transforms wedding receptions into interactive entertainment experiences. This website showcases the complete system including all 9 interactive games, team competition features, and comprehensive management tools.

## ✨ Currently Completed Features

### 📄 Website Sections

1. **Navigation Bar**
   - Fixed header with blur effect on scroll
   - Smooth scrolling to all sections
   - Responsive mobile menu
   - Active section highlighting

2. **Hero Section**
   - Eye-catching animated design with gradient background
   - Floating heart icon animation
   - Clear call-to-action buttons
   - Feature highlights (9 games, video memories, leaderboards)
   - Parallax scrolling effect

3. **System Overview Section**
   - 4 main system components displayed in grid:
     - Guest Kiosk (touchscreen interface)
     - Client Portal (couple customization)
     - Admin Panel (event management)
     - Projector Display (live scores & videos)
   - Feature lists for each component
   - Hover animations

4. **Interactive Games Section (9 Games)**
   - **Play for Points** - Trivia game with 11 categories including special Bride & Groom questions
   - **Emoji Translator** - Decode emoji puzzles with video recording
   - **Truth or Dare** - Video response prompts
   - **Quick Message** - Record videos in 9 message categories
   - **Q&A Videos** - Couple's pre-recorded questions with guest answers
   - **The First Two** - Relationship milestone guessing game
   - **Most Likely To** - Future prediction game about the couple
   - **Finish the Sentence** - Predict how bride/groom would complete sentences
   - **End of the Night Challenge** - Vote on finale challenges
   
   Each game includes:
   - Detailed gameplay descriptions
   - Customization options
   - Example scenarios
   - Visual badges and icons

5. **Team Competition Section**
   - Visual VS display with Team Bride vs Team Groom
   - Animated score counters
   - Feature breakdown (setup, selection, display, updates)
   - Gradient background

6. **Pricing Section - The Signature Experience**
   - **$3,200 Investment** prominently displayed
   - One all-inclusive elite package (no tiers)
   - 6 Premium Features:
     - 🐠 The "Fishbowl" Isolation Booth (crystal-clear rear wall)
     - 🎨 Dual-Core Personalization (custom software)
     - 🎮 Live Interactive Game Show (projector broadcasts)
     - 🛡️ Military-Grade Offline Reliability (private network)
     - 💾 Instant Digital Archive (USB drive with all videos)
     - ⏰ Full Reception Coverage (5 hours continuous)
   - "The Bold Booth Advantage" section explaining value
   - Emotional Insurance concept ("time capsule")
   - Clear call-to-action button

7. **Features Section with Interactive Tabs**
   - Client Portal features
   - Admin Panel capabilities
   - Projector Display content
   - Technical specifications
   - Tab navigation with keyboard support

8. **Kiosk Interface Flow**
   - 9-step timeline visualization
   - Numbered steps with descriptions
   - Connected flow design
   - Additional feature highlights

9. **Call-to-Action Section**
   - Prominent conversion messaging
   - Dual CTA buttons (Schedule Demo, View Pricing)
   - Feature checkmarks
   - Gradient background

10. **Footer**
   - Brand identity
   - Navigation links (Product, Support, Company)
   - Social media links
   - Copyright information

### 🎨 Design Features

- **Color Palette**: Romantic wedding theme
  - Primary: #ff6b9d (Rose Pink)
  - Secondary: #ffc6d9 (Soft Pink)
  - Accent: #d4af37 (Gold)
  - Backgrounds: White and light rose tints

- **Typography**: 
  - Playfair Display (headings) - elegant serif font
  - Montserrat (body) - modern sans-serif font

- **Animations**:
  - Scroll-triggered fade-up animations
  - Zoom-in effects for cards
  - Hover transformations
  - Floating icon animation
  - Parallax hero background
  - Pulse effects
  - Counter animations for scores

- **Responsive Design**:
  - Mobile-first approach
  - Breakpoints: 480px, 768px, 1024px
  - Flexible grids
  - Mobile navigation menu
  - Touch-friendly buttons

### 🚀 Interactive Elements

- Smooth scroll navigation
- Active section highlighting in navbar
- Tab switching for features section
- Hover effects on all cards
- Animated counters
- Parallax scrolling
- Intersection Observer for scroll animations
- Keyboard navigation support

## 📁 Project Structure

```
bold-booth-wedding/
├── index.html          # Main HTML file with all content
├── css/
│   └── style.css       # Complete styling (20KB+)
├── js/
│   └── script.js       # Interactive functionality
└── README.md           # This file
```

## 🌐 Functional Entry URIs

- `/` or `/index.html` - Main landing page with all sections
- `/#home` - Hero section
- `/#overview` - System overview
- `/#games` - All 9 interactive games
- `/#pricing` - Signature Experience pricing ($3,200 package)
- `/#features` - Features with tabs
- `/#cta` - Call-to-action section

## 🎯 Features Not Yet Implemented

1. **Backend Integration**
   - Contact form functionality
   - Demo scheduling system
   - Pricing page integration
   - Blog section

2. **Additional Pages**
   - Detailed pricing page
   - Case studies/testimonials page
   - Documentation/setup guide page
   - About us page
   - Contact page

3. **Media Content**
   - Demo video embedding
   - Photo gallery of events
   - Video testimonials
   - Screenshot galleries

4. **Advanced Features**
   - Live chat integration
   - Newsletter signup
   - Event booking calendar
   - Customer login portal
   - Analytics tracking

## 🔧 Recommended Next Steps

1. **Content Enhancement**
   - Add real customer testimonials
   - Include case study examples
   - Create video demos for each game
   - Add screenshots of actual kiosk interface

2. **SEO Optimization**
   - Add meta descriptions
   - Implement structured data (Schema.org)
   - Create sitemap.xml
   - Add Open Graph tags for social sharing
   - Optimize images with alt text

3. **Performance**
   - Implement lazy loading for images
   - Add service worker for offline capability
   - Optimize CSS/JS delivery
   - Add image optimization

4. **Conversion Optimization**
   - Add lead capture forms
   - Implement A/B testing
   - Add trust badges/certifications
   - Include pricing calculator

5. **Integration**
   - Connect contact form to email service
   - Add CRM integration
   - Implement analytics (Google Analytics, etc.)
   - Add booking/demo scheduling system

## 📱 Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 🎨 Customization Guide

### Changing Colors

Edit CSS variables in `css/style.css`:

```css
:root {
    --color-primary: #ff6b9d;
    --color-secondary: #ffc6d9;
    --color-accent: #d4af37;
}
```

### Adding New Games

1. Add new game card in the `games-grid` section
2. Follow existing game card structure
3. Include game icon, title, badge, description, and details
4. Update the game count in hero section and descriptions

### Modifying Typography

Update font imports in HTML `<head>` and CSS variables:

```css
--font-heading: 'Playfair Display', serif;
--font-body: 'Montserrat', sans-serif;
```

## 📄 License

© 2024 Bold Booth. All rights reserved.

## 🤝 Support

For technical support or questions about Bold Booth - Wedding Edition, please contact the development team.

---

**Built with ❤️ for creating unforgettable wedding memories**