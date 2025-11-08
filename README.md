# MoonTheSky - AI Consulting Website

Modern, responsive website for MoonTheSky AI Consulting & Digital Innovation Partner, built with Astro and Tailwind CSS.

## 🚀 Tech Stack

- **Framework**: [Astro](https://astro.build)
- **Styling**: [Tailwind CSS v4](https://tailwindcss.com)
- **Icons**: Font Awesome
- **Deployment**: PM2 Process Manager

## 📦 Project Structure

```
/
├── public/
├── src/
│   ├── components/
│   │   ├── Navbar.astro
│   │   └── Footer.astro
│   ├── layouts/
│   │   └── Layout.astro
│   ├── pages/
│   │   ├── index.astro
│   │   ├── about.astro
│   │   ├── services.astro
│   │   ├── case-studies.astro
│   │   ├── pricing.astro
│   │   ├── blog.astro
│   │   └── contact.astro
│   └── styles/
│       └── global.css
├── ecosystem.config.cjs
└── package.json
```

## 🛠️ Development

### Prerequisites

- Node.js 18+
- npm or yarn

### Installation

```bash
# Install dependencies
npm install

# Start dev server
npm run dev
```

The site will be available at `http://localhost:4321`

## 🏗️ Build

```bash
# Build for production
npm run build

# Preview production build
npm run preview
```

## 🚀 Production Deployment with PM2

### First Time Setup

1. Install PM2 globally:
```bash
npm install -g pm2
```

2. Build the project:
```bash
npm run build
```

3. Start with PM2:
```bash
npm run pm2:start
```

### PM2 Commands

```bash
# Start application
npm run pm2:start

# Stop application
npm run pm2:stop

# Restart application
npm run pm2:restart

# Delete from PM2
npm run pm2:delete

# View logs
npm run pm2:logs

# Monitor processes
npm run pm2:monit

# Deploy (build + restart)
npm run deploy
```

### Auto-start on Server Reboot

```bash
# Generate startup script
pm2 startup

# Save current process list
pm2 save
```

## 📝 Environment Variables

Create a `.env` file in the root directory:

```env
# Add your environment variables here
# Example:
# API_URL=https://api.example.com
```

## 🎨 Customization

### Colors

Edit `src/styles/global.css` to customize the color scheme:

```css
@theme {
  --color-base: #09090f;
  --color-primary: #7808ff;
  --color-accent-orange: #e4a853;
  /* ... */
}
```

### Content

- **Pages**: Edit files in `src/pages/`
- **Components**: Edit files in `src/components/`
- **Layouts**: Edit `src/layouts/Layout.astro`

## 📄 Pages

- **Home** (`/`) - Hero, stats, services overview, process, testimonials, pricing, FAQ
- **Services** (`/services`) - Detailed service offerings
- **Case Studies** (`/case-studies`) - Client success stories
- **Pricing** (`/pricing`) - Pricing plans and add-ons
- **Blog** (`/blog`) - Articles and insights
- **About** (`/about`) - Company information
- **Contact** (`/contact`) - Contact form

## 🔧 Configuration Files

- `ecosystem.config.cjs` - PM2 configuration
- `tailwind.config.mjs` - Tailwind CSS configuration
- `astro.config.mjs` - Astro configuration

## 📊 Monitoring

View application logs:
```bash
# Real-time logs
npm run pm2:logs

# Or view log files directly
tail -f logs/out.log
tail -f logs/err.log
```

## 🐛 Troubleshooting

### Port already in use
If port 4321 is already in use, you can change it in `ecosystem.config.cjs`:
```javascript
env: {
  PORT: 3000  // Change to your preferred port
}
```

### Build errors
Clear cache and rebuild:
```bash
rm -rf node_modules dist .astro
npm install
npm run build
```

## 📜 License

Copyright © 2025 MoonTheSky. All rights reserved.

## 🤝 Support

For support, email contact@moonthesky.com
