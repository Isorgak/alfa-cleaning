# Alfa Super Cleaning & Disinfecting Website

A modern, professional, fully responsive static website for Alfa Super Cleaning & Disinfecting - a cleaning company based in Southwest Windsor, Ontario, Canada.

![Website Preview](./assets/img/preview.png)

## Features

- **Modern Design** - Clean, fresh aesthetic with blue and green color scheme
- **Fully Responsive** - Optimized for mobile, tablet, and desktop devices
- **Dark Mode Toggle** - User preference saved in localStorage
- **Sticky Navigation** - Fixed navbar with scroll effect and active link highlighting
- **Mobile Hamburger Menu** - Smooth toggle animation with ARIA accessibility
- **Scroll Reveal Animations** - IntersectionObserver-based fade-in animations
- **FAQ Accordion** - Interactive expandable/collapsible FAQ section
- **Contact Form** - Formspree integration with validation
- **Floating Action Buttons** - Quick access to phone and WhatsApp
- **SEO Optimized** - Meta tags, Open Graph, semantic HTML
- **Accessibility** - ARIA labels, skip links, keyboard navigation, focus states
- **Performance Focused** - Lightweight, no external dependencies

## Pages

| Page | Description |
|------|-------------|
| `index.html` | Home page with hero, services preview, testimonials, service area |
| `about.html` | Company overview, mission, values, and promise |
| `services.html` | Detailed service descriptions with "What's Included" lists |
| `pricing.html` | Pricing packages and add-ons |
| `faq.html` | Frequently asked questions with accordion |
| `contact.html` | Contact form, business info, map placeholder |
| `404.html` | Custom error page |

## Folder Structure

```
alfa-super-cleaning/
├── index.html              # Home page
├── about.html              # About Us page
├── services.html           # Services page
├── pricing.html            # Pricing page
├── faq.html                # FAQ page
├── contact.html            # Contact page
├── 404.html                # Error page
├── README.md               # This file
├── assets/
│   ├── css/
│   │   └── style.css       # Main stylesheet (with dark mode)
│   ├── js/
│   │   └── main.js         # Main JavaScript file
│   └── img/                # Image assets (placeholder)
```

## Technology Stack

- **HTML5** - Semantic markup
- **CSS3** - Custom properties (variables), Flexbox, Grid, animations
- **Vanilla JavaScript** - No frameworks, modern ES6+
- **Google Fonts** - Inter font family
- **Formspree** - Contact form handling

## How to Run Locally

1. **Download or clone the repository:**
   ```bash
   git clone https://github.com/yourusername/alfa-super-cleaning.git
   cd alfa-super-cleaning
   ```

2. **Open in browser:**
   Simply double-click `index.html` or use a local server:
   ```bash
   # Using Python 3
   python -m http.server 8000
   
   # Using Node.js (if you have npx)
   npx serve
   
   # Using PHP
   php -S localhost:8000
   ```

3. **View the site:**
   Open `http://localhost:8000` in your browser.

## How to Deploy on Netlify

### Method 1: Drag & Drop (Easiest)

1. Create a zip file of the `alfa-super-cleaning` folder
2. Go to [Netlify Drop](https://app.netlify.com/drop)
3. Drag and drop your zip file
4. Your site is live! Netlify will provide a URL like `https://random-name.netlify.app`

### Method 2: GitHub + Netlify (Recommended)

1. **Create a GitHub repository:**
   - Go to [GitHub](https://github.com) and create a new repository
   - Name it `alfa-super-cleaning`

2. **Push your code:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/alfa-super-cleaning.git
   git push -u origin main
   ```

3. **Connect to Netlify:**
   - Go to [Netlify](https://app.netlify.com)
   - Click "Add new site" → "Import an existing project"
   - Select GitHub and authorize Netlify
   - Choose your `alfa-super-cleaning` repository
   - Click "Deploy site"

4. **Configure (optional):**
   - Build command: (leave empty for static sites)
   - Publish directory: `/` (root)
   - Add custom domain in site settings

## How to Deploy on GitHub Pages

1. **Push code to GitHub** (see steps above)

2. **Enable GitHub Pages:**
   - Go to your repository on GitHub
   - Click "Settings" → "Pages" (in the left sidebar)
   - Under "Source", select "Deploy from a branch"
   - Select "main" branch and "/ (root)" folder
   - Click "Save"

3. **Access your site:**
   - Your site will be available at `https://yourusername.github.io/alfa-super-cleaning/`
   - Note: It may take a few minutes to deploy

## How to Set Up Formspree

The contact form uses [Formspree](https://formspree.io) for form submissions. Follow these steps to set it up:

1. **Create a Formspree account:**
   - Go to [formspree.io](https://formspree.io)
   - Sign up for a free account

2. **Create a new form:**
   - Click "New Form"
   - Give it a name (e.g., "Alfa Super Cleaning Contact")
   - Copy the form endpoint URL (looks like `https://formspree.io/f/XXXXXXXX`)

3. **Update the form action:**
   - Open `contact.html`
   - Find the form tag: `<form action="https://formspree.io/f/YOUR_FORM_ID" method="POST">`
   - Replace `YOUR_FORM_ID` with your actual form ID from Formspree

4. **Test the form:**
   - Submit a test message through your contact page
   - Check your Formspree dashboard to confirm submissions are received
   - Check your email for notifications

5. **Configure email notifications (optional):**
   - In Formspree dashboard, go to your form settings
   - Add notification emails
   - Customize the confirmation message

## How to Customize

### Change Colors

Edit `assets/css/style.css` and modify the CSS variables at the top:

```css
:root {
  --primary-blue: #1e88e5;      /* Change to your blue */
  --primary-green: #43a047;     /* Change to your green */
  /* ... other variables */
}
```

### Change Text Content

Simply edit the HTML files and replace the text content. All text is inline in the HTML files.

### Change Phone Number

The phone number appears in multiple places. Use find-and-replace:

1. Search for: `+12267393050`
2. Replace with: your actual phone number
3. Update both the `href="tel:..."` and the visible text

### Add Images

1. Place images in the `assets/img/` folder
2. Reference them in HTML:
   ```html
   <img src="./assets/img/your-image.jpg" alt="Description">
   ```

### Add Google Maps

1. Go to [Google Maps](https://maps.google.com)
2. Search for your location
3. Click "Share" → "Embed a map"
4. Copy the iframe HTML
5. In `contact.html`, replace the `.map-placeholder` div with the iframe

### Update Business Hours

Edit the business hours in:
- `contact.html` (contact info section)
- Footer section in all HTML files

## SEO Checklist

The following SEO elements are included:

- [x] Unique title tags for each page
- [x] Meta descriptions
- [x] Meta keywords
- [x] Canonical URLs
- [x] Open Graph tags (Facebook/Twitter)
- [x] Semantic HTML5 structure
- [x] Alt attributes for images
- [x] robots.txt friendly
- [x] Mobile-friendly design

**To further improve SEO:**

1. Create a `robots.txt` file in the root:
   ```
   User-agent: *
   Allow: /
   Sitemap: https://yourdomain.com/sitemap.xml
   ```

2. Create a `sitemap.xml` file

3. Submit your sitemap to Google Search Console

4. Add Google Analytics (see below)

## Adding Google Analytics

To add Google Analytics without cookies (GDPR-friendly):

1. Create a Google Analytics 4 property
2. Get your Measurement ID (looks like `G-XXXXXXXXXX`)
3. Add this code before the closing `</head>` tag in all HTML files:

```html
<!-- Google tag (gtag.js) -->
<script async src="https://www.googletagmanager.com/gtag/js?id=G-XXXXXXXXXX"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'G-XXXXXXXXXX');
</script>
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Accessibility Features

- Semantic HTML5 elements
- ARIA labels for navigation and interactive elements
- Skip to main content link
- Keyboard navigation support
- Focus visible states
- Color contrast compliant (WCAG AA)
- Reduced motion support (`prefers-reduced-motion`)
- Screen reader friendly

## License

This project is created for Alfa Super Cleaning & Disinfecting. All rights reserved.

## Support

For questions or issues, contact:

- **Phone:** (226) 739-3050
- **Email:** info@alfasupercleaning.ca
- **Location:** Southwest Windsor, Ontario, Canada

---

**Alfa Super Cleaning & Disinfecting**  
*Professional cleaning services in Windsor, Ontario*
