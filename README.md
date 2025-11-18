# Yicheng Qiao - Academic Homepage

A modern, elegant, and responsive academic personal homepage designed with a professional aesthetic inspired by Google Scholar.

## Features

### Design & Aesthetics
- **Clean & Professional Layout**: Inspired by Google Scholar's minimalist design philosophy
- **Modern UI/UX**: Smooth animations, hover effects, and intuitive navigation
- **Responsive Design**: Fully optimized for desktop, tablet, and mobile devices
- **Academic Color Scheme**: Professional blue tones with excellent readability

### Sections Included
1. **Hero Section**: Profile picture, name, title, affiliation, and research interests
2. **About Me**: Brief introduction and background
3. **Education**: Timeline view of academic credentials
4. **Research Experience**: Detailed research positions and achievements
5. **Publications**: Filterable list of conference and journal papers
6. **Awards**: Grid display of academic honors and recognitions
7. **Projects**: Key research and professional projects
8. **Skills**: Programming languages, tools, and frameworks

### Interactive Features
- **Smooth Scrolling**: Seamless navigation between sections
- **Publication Filter**: Filter papers by type (All/Conference/Journal)
- **Active Navigation**: Highlights current section in navigation bar
- **Scroll Animations**: Elements fade in as you scroll
- **Back to Top Button**: Quick navigation to page top
- **Mobile Menu**: Hamburger menu for mobile devices

## Quick Start

### 1. Customize Your Information

#### Update Profile Image
Replace `profile.jpg` with your photo, or update the `src` attribute in `index.html`:
```html
<img src="your-photo.jpg" alt="Yicheng Qiao">
```

#### Update Social Links
In `index.html`, find the social links section and update with your URLs:
```html
<div class="social-links">
    <a href="mailto:your-email@example.com" title="Email">...</a>
    <a href="https://github.com/your-username" target="_blank">...</a>
    <a href="https://scholar.google.com/citations?user=your-id" target="_blank">...</a>
    <a href="https://twitter.com/your-username" target="_blank">...</a>
</div>
```

#### Update Publication Links
Add your actual GitHub repository and PDF links to each publication:
```html
<div class="pub-links">
    <a href="https://github.com/your-repo" class="pub-link">...</a>
    <a href="path/to/your-paper.pdf" class="pub-link">...</a>
</div>
```

### 2. Deployment Options

#### GitHub Pages
1. Push your code to a GitHub repository
2. Go to Settings > Pages
3. Select your branch and root directory
4. Your site will be available at `https://your-username.github.io/repository-name/`

#### Netlify
1. Drag and drop your project folder to [Netlify Drop](https://app.netlify.com/drop)
2. Or connect your GitHub repository for automatic deployments

#### Custom Domain
Add a `CNAME` file with your domain name for custom domain hosting.

## File Structure

```
Yicheng-Homepage/
├── index.html          # Main HTML file
├── style.css          # All styling and responsive design
├── script.js          # Interactive features and animations
├── profile.jpg        # Your profile picture (add this)
└── README.md          # Documentation
```

## Customization Guide

### Colors
Edit CSS variables in `style.css` to change the color scheme:
```css
:root {
    --primary-color: #1a73e8;      /* Main accent color */
    --primary-dark: #1557b0;       /* Darker shade for hover */
    --secondary-color: #5f6368;    /* Secondary text */
    --accent-color: #ea4335;       /* Accent highlights */
    /* ... */
}
```

### Fonts
Change the font family in CSS variables:
```css
:root {
    --font-family: 'Your Font', sans-serif;
    --heading-font: 'Your Heading Font', serif;
}
```

### Add More Publications
Copy and paste the publication item template in `index.html`:
```html
<div class="publication-item" data-category="conference">
    <div class="pub-label conference">Conference Name</div>
    <p class="pub-authors">Authors</p>
    <p class="pub-title">"Paper Title"</p>
    <p class="pub-venue">Venue, Year</p>
    <div class="pub-links">
        <a href="#" class="pub-link"><i class="fab fa-github"></i> GitHub</a>
        <a href="#" class="pub-link"><i class="fas fa-file-pdf"></i> PDF</a>
    </div>
</div>
```

## Browser Compatibility

- ✅ Chrome (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Edge (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Features

- Optimized CSS with minimal dependencies
- Lazy loading animations
- Efficient JavaScript with event delegation
- Print-friendly styles
- SEO-friendly semantic HTML

## Credits

**Design Inspiration**: Google Scholar
**Icons**: Font Awesome 6.4.0
**Fonts**: System fonts for optimal performance

## License

This project is open source and available for personal and academic use.

## Contact

For questions or suggestions about this template:
- Email: qiaoyich@msu.edu
- Feel free to fork and customize for your own use!

---

**Last Updated**: January 2025
**Version**: 1.0.0
