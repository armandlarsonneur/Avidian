# My Website

A modern, responsive website built for Google Sites hosting.

## Features

- **Responsive Design**: Works perfectly on desktop, tablet, and mobile devices
- **Modern UI**: Clean, gradient-based design with smooth animations
- **Google Sites Compatible**: Pure HTML/CSS/JavaScript that works with Google Sites
- **SEO Friendly**: Semantic HTML structure with proper meta tags
- **Interactive Elements**: Hover effects, smooth scrolling, and fade-in animations

## How to Host on Google Sites

### Method 1: Using Google Sites Classic (Recommended for HTML files)

1. **Upload your files to Google Drive**:
   - Go to [Google Drive](https://drive.google.com)
   - Create a new folder for your website
   - Upload all files from this project (index.html, etc.)

2. **Share the folder publicly**:
   - Right-click the folder → "Share"
   - Click "Advanced" → "Change" under "Who has access"
   - Select "On - Public on the web"
   - Click "Save"

3. **Get the direct link**:
   - Right-click on index.html → "Get link"
   - Copy the link (it will look like: `https://drive.google.com/file/d/FILE_ID/view?usp=sharing`)

4. **Convert to direct link**:
   - Change `https://drive.google.com/file/d/FILE_ID/view?usp=sharing`
   - To: `https://drive.google.com/uc?export=view&id=FILE_ID`

5. **Use in Google Sites**:
   - Go to [Google Sites](https://sites.google.com)
   - Create a new site or edit existing one
   - Insert → Embed → Embed URL
   - Paste the direct link from step 4

### Method 2: Using Google Sites New (Embed Method)

1. Follow steps 1-4 from Method 1 above
2. In Google Sites:
   - Click "+" → Embed
   - Choose "Embed URL"
   - Paste the direct link
   - Adjust size as needed

### Method 3: Using GitHub Pages (Alternative)

If you prefer GitHub Pages instead of Google Sites:

1. Create a GitHub repository
2. Upload these files
3. Go to Settings → Pages
4. Select source branch (usually "main")
5. Your site will be available at `https://username.github.io/repository-name`

## Customization

### Changing Colors
Edit the CSS variables in the `<style>` section of `index.html`:

```css
background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
```

Change `#667eea` and `#764ba2` to your preferred colors.

### Adding Content
Edit the HTML content in the `<main>` section:

```html
<article class="card">
    <h2>Your Title</h2>
    <p>Your content here</p>
    <a href="#your-link" class="btn">Button Text</a>
</article>
```

### Adding Pages
Create additional HTML files (about.html, contact.html, etc.) and link to them:

```html
<a href="about.html" class="btn">About</a>
```

## File Structure

```
SiteAVD/
├── index.html          # Main homepage
├── README.md          # This file
└── (additional files) # Any images, CSS, or JS files
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## License

This project is open source and available under the [MIT License](LICENSE).

## Support

If you need help with hosting or customization, feel free to reach out or check Google Sites documentation.

---

**Note**: This website is designed to be simple and compatible with Google Sites hosting limitations. For more complex features, consider using a traditional web host.
