# CleanCopy

**Paste dirty text. Get clean text. Instantly.**

A browser-based text sanitizer that strips hidden Unicode artifacts, straightens smart quotes, standardizes dashes, collapses excess whitespace, and fixes encoding issues from PDFs, Word docs, web pages, and email clients. Real-time. No upload. No account. No backend.

## The Problem

Text copied from PDFs has hidden line breaks everywhere. Text from Word has curly "smart quotes" that break JSON and code. Text from web pages carries invisible zero-width spaces and soft hyphens. Text from email has trailing whitespace and inconsistent line endings. CleanCopy fixes all of it in real time as you paste.

## Sanitization Rules

| Rule | What It Fixes | Default |
|------|--------------|---------|
| Smart Quotes → Straight | Curly quotes, prime marks, backticks | On |
| Normalize Dashes | En-dash → hyphen, preserves em-dash | On |
| Strip Invisible Unicode | Zero-width spaces, BOM, soft hyphens, direction marks | On |
| Normalize Spaces | Non-breaking, thin, em, figure spaces → regular | On |
| Collapse Whitespace | Trailing spaces, max 2 consecutive newlines | On |
| Fix Line Endings | Windows `\r\n` → Unix `\n` | On |
| Strip HTML Tags | Remove `<span>`, `<div>`, `<p>` etc. | Off |
| Tabs → Spaces | Convert tabs to 4 spaces | Off |
| Trim Start/End | Strip whitespace from beginning and end | Off |

## How to Use

1. Open `index.html` in any browser (or visit the hosted version)
2. Paste text into the left pane
3. Clean text appears instantly in the right pane
4. Click **COPY** (or press `Cmd+Shift+C`) to copy the clean output
5. Toggle rules on/off to customize sanitization

## Deploy

Single HTML file — host it anywhere:

```bash
# Cloudflare Pages, Vercel, Netlify, or GitHub Pages
# Just push this repo and point to index.html
```

## Privacy

100% client-side. No data ever leaves your browser. No fetch calls, no analytics that capture text content, no cookies.

## License

MIT License - Raven's Gate Publishers LLC
