# Website Cloner 🌐

Clone any website for offline access or AI analysis. Built with Playwright + TypeScript.

## Install
```bash
git clone https://github.com/banaawat/Website-clone-
cd Website-clone-
npm install
npx playwright install chromium
```

## Usage
```bash
npm start -- --url https://example.com --maxPages 20
```

Replace `https://example.com` with any website you want to clone.  
`--maxPages` controls how many pages to crawl (default: unlimited).

## Output

Cloned site saves to `cloned-site/` folder. Open it with:
```bash
cd cloned-site && python3 -m http.server
```

Then open `http://localhost:8000` in your browser.

## Features

- Crawls entire websites recursively
- Saves HTML + assets (CSS, fonts, images)
- Configurable page limit
- Works with any public website

## Use with AI

Clone any competitor or prospect site, then upload the `cloned-site/` folder to Claude, Gemini, or ChatGPT for design and messaging analysis.

## License

MIT
