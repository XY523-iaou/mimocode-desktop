# MiMoCode Desktop

AI-powered coding assistant with a beautiful, modern web interface.

## Features

- **6 Theme Options**: Dark, Light, Ocean, Forest, Sunset, Nord
- **Bilingual Support**: Chinese (中文) and English
- **Multi-model Support**: MiMo-7B, GPT-4o, Claude Sonnet, DeepSeek-V3
- **VS Code-inspired Layout**: Activity bar, sidebar, main content area
- **Claude-like Chat**: Clean messages, code blocks, copy/regenerate
- **Responsive Design**: Works on desktop and mobile
- **Zero Dependencies**: Pure HTML/CSS/JS, deploy anywhere

## Quick Start

### Option 1: Open Directly
Simply open `index.html` in any modern browser.

### Option 2: Local Server
```bash
# Using Python
python -m http.server 8080

# Using Node.js
npx serve .

# Using PHP
php -S localhost:8080
```

Then open `http://localhost:8080` in your browser.

## Deploy to Web

### GitHub Pages
1. Push to a GitHub repository
2. Go to Settings > Pages
3. Select "main" branch and "/" folder
4. Your app will be live at `https://username.github.io/repo-name`

### Netlify
1. Drag and drop the project folder to [netlify.com/drop](https://app.netlify.com/drop)
2. Done! Your app is live.

### Vercel
```bash
npx vercel
```

### Any Static Host
Just upload `index.html` to any web server. No build step required.

## Tech Stack

- HTML5
- CSS3 (Custom Properties, Grid, Flexbox)
- Vanilla JavaScript (ES6+)
- Google Fonts (Inter, JetBrains Mono)

## Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+

## License

MIT
