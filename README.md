# RedFoxLab Studio Website

Official website for RedFoxLab Studio, an independent creative studio developing games, tools, and digital experiences.

**Production URL:** https://redfoxlab.pages.dev/

## Project Structure

```
redfoxlab/
├── index.html                 # Homepage
├── coloroperator/
│   └── index.html            # Color Operator game page
├── images/
│   └── coloroperator/        # Color Operator game screenshots
│       └── (place game screenshots here)
├── css/                      # Custom styles (if needed)
└── README.md                 # This file
```

## Tech Stack

- **HTML5** - Semantic markup
- **Tailwind CSS** - Via CDN, modern responsive design
- **Vanilla JavaScript** - Interactive features (mobile menu, FAQ expansion, etc.)

## Features

### Homepage (index.html)
- Studio introduction
- Projects showcase (card-based layout)
- Contact information
- Responsive navigation bar
- Mobile-friendly design

### Color Operator Page (coloroperator/index.html)
- Detailed game information
- Support and contact information
- Expandable FAQ section
- Game screenshot display area

## Adding Game Screenshots

1. Place Color Operator game screenshots in the `images/coloroperator/` directory
2. Recommended image formats: JPG, PNG, WebP
3. Recommended image sizes:
   - Game screenshots: 1920x1080 or 1280x720
   - Thumbnails: 800x450

### Updating Screenshots in Color Operator Page

Edit `coloroperator/index.html` and find the following section:

```html
<div class="bg-gradient-to-br from-purple-500 to-pink-500 rounded-xl h-64 flex items-center justify-center">
    <div class="text-center text-white">
        <div class="text-6xl mb-4">🎮</div>
        <p class="text-xl font-semibold">Game Screenshot Placeholder</p>
    </div>
</div>
```

Replace with:

```html
<img src="/images/coloroperator/screenshot1.jpg" alt="Color Operator game screenshot" class="rounded-xl w-full h-64 object-cover">
```

Or use multiple screenshots:

```html
<div class="grid grid-cols-2 gap-4">
    <img src="/images/coloroperator/screenshot1.jpg" alt="Color Operator screenshot 1" class="rounded-xl w-full h-48 object-cover">
    <img src="/images/coloroperator/screenshot2.jpg" alt="Color Operator screenshot 2" class="rounded-xl w-full h-48 object-cover">
</div>
```

## Local Development

### Using Python Simple Server

```bash
# Python 3
python3 -m http.server 8000

# Python 2
python -m SimpleHTTPServer 8000
```

Then visit `http://localhost:8000`

### Using Node.js http-server

```bash
npx http-server -p 8000
```

## Customizing Styles

The website uses Tailwind CSS (via CDN). To customize styles:

1. **Add Custom CSS**
   - Add within the `<style>` tag in `<head>`
   - Or create `css/style.css` and include it in HTML

2. **Modify Color Theme**
   - Current theme colors: Red (#ef4444) and Orange (#f97316)
   - Search for `text-red-600`, `bg-red-600` etc. in HTML to replace
   - Or use Tailwind config to customize colors

## Updating Content

### Adding New Projects

1. Create new project directory: `projectname/`
2. Create `projectname/index.html` (reference `coloroperator/index.html` for game projects)
3. Add new card in the projects section of homepage `index.html`
4. Update navigation links

### Updating Contact Information

Edit the contact information sections in both HTML files:
- Homepage: `#contact` section
- Color Operator page: `#support` section

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers

## License

© 2024 RedFoxLab Studio. All rights reserved.

## Contact

- Email: redfox.lab.studio@gmail.com

---

**Tip**: After deployment, if styles are not loading correctly, check:
1. Whether Tailwind CDN link is accessible
2. Whether file paths are correct (file paths are case-sensitive)
3. Browser cache (try hard refresh: Ctrl+F5 or Cmd+Shift+R)
