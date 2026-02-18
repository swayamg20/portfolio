# Magic UI Portfolio Project

This repository contains tools to generate sitemaps for the [Magic UI](https://magicui.design) website and a portfolio project showcasing all the components.

## Features

- **Complete Coverage**: Generates sitemaps for all components, templates, and pages
- **Modular Generation**: Generate specific sitemaps or all at once
- **SEO Optimized**: Includes proper XML structure, lastmod dates, and priorities
- **Robots.txt**: Automatically generates robots.txt with sitemap references
- **Markdown Downloader**: Downloads all component documentation markdown files

## Repository Structure

```
├── scripts/                   # Utility scripts
│   ├── generate-sitemaps.js  # Sitemap generation
│   ├── download-markdowns.js # Component markdown downloader
│   ├── sitemaps/            # Generated sitemap files
│   ├── sitemap.xml          # Main sitemap index
│   └── robots.txt           # SEO robots file
├── portfolio/                # Portfolio website project
│   ├── src/                 # Next.js source code
│   ├── content/             # Component markdown files (71 components)
│   ├── package.json         # Portfolio dependencies
│   └── README.md            # Portfolio documentation
└── README.md                # This file
```

## Prerequisites

Before you begin, ensure you have the following installed:

- **Node.js**: version 18.0.0 or higher ([Download](https://nodejs.org/))
- **npm**: version 9.0.0 or higher (comes with Node.js)
- **Git**: For cloning the repository

Verify your installations:
```bash
node --version  # Should be 18.0.0+
npm --version   # Should be 9.0.0+
```

## Installation

### Option 1: Quick Start (Recommended)

Clone and set up everything in one go:

```bash
# Clone the repository
git clone <your-repo-url>
cd magic-ui-portfolio-project

# Install root dependencies and portfolio dependencies
npm install
npm run portfolio:install

# Download component markdown files (71 components)
npm run download

# Start the portfolio development server
npm run portfolio:dev
```

The portfolio will be available at `http://localhost:3000`

### Option 2: Step-by-Step Installation

#### 1. Clone the Repository
```bash
git clone <your-repo-url>
cd magic-ui-portfolio-project
```

#### 2. Install Root Dependencies
```bash
npm install
```

This installs:
- `xmlbuilder2` - For sitemap generation
- `gh-pages` - For deployment
- `prettier` - Code formatting

#### 3. Install Portfolio Dependencies
```bash
cd portfolio
npm install
```

Or from the root directory:
```bash
npm run portfolio:install
```

This installs the Next.js portfolio dependencies including:
- Next.js 14
- React 18
- TypeScript
- Tailwind CSS
- Framer Motion
- Radix UI components
- And more (see `portfolio/package.json`)

#### 4. Download Component Markdowns (Optional but Recommended)
```bash
npm run download
```

This downloads all 71 component documentation files from Magic UI into `portfolio/content/`

#### 5. Verify Installation
```bash
# From root directory
npm run portfolio:dev
```

Open `http://localhost:3000` to see the portfolio running.

### Option 3: Portfolio Only

If you only want to work on the portfolio website:

```bash
cd portfolio
npm install
npm run dev
```

## Post-Installation Setup

### Generate Sitemaps (Optional)
```bash
npm run generate
```

This creates SEO-optimized sitemaps in the `scripts/sitemaps/` folder.

### Environment Variables

Currently no environment variables are required. If you need to customize:

1. Create `.env.local` in the portfolio directory:
```bash
cd portfolio
touch .env.local
```

2. Add any custom configuration:
```env
NEXT_PUBLIC_SITE_URL=https://your-domain.com
```

## Troubleshooting

### Common Issues

**Problem**: `npm install` fails with dependency errors

**Solution**: Clear npm cache and try again
```bash
npm cache clean --force
rm -rf node_modules package-lock.json
npm install
```

**Problem**: Port 3000 is already in use

**Solution**: Use a different port
```bash
cd portfolio
PORT=3001 npm run dev
```

**Problem**: TypeScript errors in portfolio

**Solution**: Ensure you're using Node 18+ and regenerate types
```bash
cd portfolio
rm -rf .next
npm run dev
```

**Problem**: Component markdowns not downloading

**Solution**: Check internet connection and retry
```bash
npm run download
```

**Problem**: Build fails with memory issues

**Solution**: Increase Node.js memory limit
```bash
NODE_OPTIONS="--max-old-space-size=4096" npm run portfolio:build
```

## Verification

After installation, verify everything works:

```bash
# 1. Check root dependencies
npm list --depth=0

# 2. Check portfolio dependencies
cd portfolio
npm list --depth=0

# 3. Verify component markdowns downloaded
ls -la content/ | wc -l  # Should show 71+ files

# 4. Test development server
npm run dev  # Should start without errors

# 5. Test production build
npm run build  # Should complete successfully
```

## Usage

### From Root Directory (Recommended)
```bash
# Generate sitemaps
npm run generate               # All sitemaps
npm run generate:components    # Components only
npm run generate:templates     # Templates only

# Download component markdowns
npm run download               # Download all components
npm run download:components    # Same as above

# Portfolio management
npm run portfolio:install      # Install portfolio dependencies
npm run portfolio:dev         # Start portfolio development server
npm run portfolio:build       # Build portfolio for production
npm run portfolio:start       # Start portfolio production server
```

### Direct Execution
```bash
# Utility scripts
node scripts/generate-sitemaps.js
node scripts/download-markdowns.js

# Portfolio (from portfolio directory)
cd portfolio
npm install
npm run dev
```

## Generated Files

### Sitemaps (in scripts/ folder)
```
├── sitemap.xml                    # Main sitemap index
├── robots.txt                     # SEO robots file
└── sitemaps/
    ├── components-sitemap.xml     # All UI components
    ├── special-effects-sitemap.xml # Special effects components
    ├── text-animations-sitemap.xml # Text animation components
    ├── buttons-sitemap.xml        # Button components
    ├── backgrounds-sitemap.xml    # Background components
    ├── device-mocks-sitemap.xml   # Device mock components
    ├── animations-sitemap.xml     # Animation components
    ├── templates-sitemap.xml      # Template pages
    └── pages-sitemap.xml          # Main pages
```

### Component Markdowns (in portfolio/content/ folder)
```
├── marquee.md                # Marquee component docs
├── rainbow-button.md         # Rainbow button docs
├── spinning-text.md          # Spinning text docs
└── ... (71 total components)
```

## Sitemap Structure

The script generates sitemaps covering:

- **Components** (50+ components)
- **Special Effects** (12 effects)
- **Text Animations** (18 animations)
- **Buttons** (7 button types)
- **Backgrounds** (9 background patterns)
- **Device Mocks** (3 device types)
- **Animations** (1 animation type)
- **Templates** (9 template types)
- **Pages** (4 main pages)

## Markdown Downloader

The downloader script fetches all component documentation from [Magic UI](https://magicui.design) and saves them as markdown files:

- **71 component markdowns** downloaded
- **Organized by category** (components, effects, animations, etc.)
- **Complete documentation** with code examples and usage
- **Batch processing** with rate limiting to be respectful to the server
- **Skip existing files** to avoid re-downloading

## Customization

Edit `SITE_STRUCTURE` in `generate-sitemaps.js` to:
- Change the base URL
- Add/remove components
- Modify URL paths
- Adjust priorities and change frequencies

## Output Format

Each sitemap follows the standard XML sitemap protocol with:
- `<loc>`: Full URL to the page
- `<lastmod>`: Current date
- `<changefreq>`: Weekly updates
- `<priority>`: 0.8 for all pages

## SEO Benefits

- **Search Engine Discovery**: Helps search engines find all pages
- **Indexing Speed**: Faster crawling and indexing
- **Content Organization**: Clear structure for search engines
- **Update Tracking**: Lastmod dates for content freshness

## License

MIT
