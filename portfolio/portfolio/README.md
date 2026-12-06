# CUTFRAME — Portfolio Setup Guide

## Quick Start

Open `index.html` in your browser. No build tools or server required.

For Google Fonts to load, you'll need an internet connection on first load.

---

## How to Customize

### Your Name / Wordmark

Search for `CUTFRAME` in `index.html` and replace it with your name or brand.

### Contact Info

Replace these placeholders in `index.html`:

| Placeholder       | Location                     |
|--------------------|------------------------------|
| `your@email.com`   | Contact section, footer      |
| `@yourusername`    | Instagram link               |
| `yourusername`     | Discord username             |

### Adding Your Videos

Open `js/main.js` and find the `projects` array at the top. For each project, fill in:

```js
{
  id: 1,
  title: 'Gaming Highlights Reel',
  category: 'Gaming Highlights',
  description: 'Your description here.',
  duration: '0:58',
  videoUrl: 'https://www.youtube.com/watch?v=YOUR_VIDEO_ID',
  thumbnailUrl: 'assets/thumbnail-1.jpg'
}
```

**Supported video formats:**
- YouTube URLs → auto-embedded as iframes
- Direct `.mp4` file paths → played with native `<video>` player

### Adding Thumbnail Images

1. Place your thumbnail images in the `assets/` folder
2. Update the `thumbnailUrl` field in the projects array
3. The thumbnails will automatically replace the placeholder text

### Hero Video

To replace the hero placeholder with an actual video or image, edit the `.hero__video-placeholder` div in `index.html`. You can:
- Embed a `<video>` element with your best clip
- Use an `<img>` tag with a screenshot from your best edit
- Embed a YouTube/Vimeo iframe

---

## File Structure

```
portfolio/
├── index.html          ← Main page
├── css/
│   └── styles.css      ← All styling
├── js/
│   └── main.js         ← Navigation, modal, video loading
├── assets/             ← Your thumbnails and media
└── README.md           ← This file
```

---

## Color Palette

| Token              | Hex       | Usage                    |
|---------------------|-----------|--------------------------|
| `--bg-primary`      | `#111111` | Page background          |
| `--bg-secondary`    | `#1B1B1B` | Card/section backgrounds |
| `--text-primary`    | `#F2F0EA` | Headings, body text      |
| `--text-secondary`  | `#999999` | Descriptions, labels     |
| `--accent`          | `#E87843` | Orange accent color      |

Edit these in `css/styles.css` under `:root`.

---

## Deployment

This is a static site. Deploy to any host:

- **Netlify** — drag and drop the folder
- **Vercel** — connect to a Git repo
- **GitHub Pages** — push to a repo and enable Pages
- **Cloudflare Pages** — connect your repo

No build step needed.
