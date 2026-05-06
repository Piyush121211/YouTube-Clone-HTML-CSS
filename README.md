# YouTube Homepage Clone

A static front-end clone of the YouTube homepage built with pure HTML and CSS — no JavaScript frameworks, no build tools, no dependencies beyond Google Fonts.

---

## Features

### Header Navigation
- **Hamburger menu** icon on the left
- **YouTube logo** linked to `https://www.youtube.com/`
- **Search bar** with a dedicated search button
- **Voice search** button with a microphone icon and tooltip
- **Right-side icons**: Upload (Create), YouTube Apps, Notifications, and a circular user profile picture

### Sidebar
Six navigation links, each with an icon and label:
- Home
- Explore
- Subscriptions
- Originals
- Music
- Library

### Video Grid
A responsive grid of **12 video cards**, each containing:
- A **clickable thumbnail** image linking to the real YouTube video
- An **absolute-positioned duration overlay** (e.g. `14:20`) in the bottom-right of the thumbnail
- A **channel profile picture**
- **Video title**, **channel name** (linked to the channel), **view count**, and **upload time**

### Video Content (Mock Data)

| # | Title | Channel | Views |
|---|-------|---------|-------|
| 1 | Talking Tech and AI with Google CEO Sundar Pichai! | Marques Brownlee | 3.4M |
| 2 | Try Not To Laugh Challenge #9 | Markiplier | 19M |
| 3 | Crazy Tik Toks Taken Moments Before DISASTER | SSSniperWolf | 12M |
| 4 | The Simplest Math Problem No One Can Solve - Collatz Conjecture | Veritasium | 18M |
| 5 | Kadane's Algorithm to Maximum Sum Subarray Problem | CS Dojo | 519K |
| 6 | Anything You Can Fit In The Circle I'll Pay For | MrBeast | 141M |
| 7 | Why Planes Don't Fly Over Tibet | RealLifeLore | 3.7M |
| 8 | The SECRET to Super Human STRENGTH | ThenX | 20M |
| 9 | How The World's Largest Cruise Ship Makes 30,000 Meals Every Day | Business Insider | 14M |
| 10 | Dubai's Crazy Underwater Train and Other Things #Only in Dubai | Destination Tips | 3M |
| 11 | What would happen if you didn't drink water? - Mia Nacamulli | TED-Ed | 12M |
| 12 | Inside The World's Biggest Passenger Plane | Tech Vision | 3.7M |

---

## Project Structure

```
youtube-clone/
│
├── yt_project.html          # Main HTML file (entry point)
│
├── styles/
│   ├── general.css          # Global reset and base styles
│   ├── header.css           # Top navigation bar styles
│   ├── sidebar.css          # Left sidebar styles
│   └── video.css            # Video grid and card styles
│
├── icons/                   # SVG icons for header and sidebar
│   ├── hamburger-menu.svg
│   ├── youtube-logo.svg
│   ├── search.svg
│   ├── voice-search-icon.svg
│   ├── upload.svg
│   ├── youtube-apps.svg
│   ├── notifications.svg
│   ├── home.svg
│   ├── explore.svg
│   ├── subscriptions.svg
│   ├── originals.svg
│   ├── youtube-music.svg
│   └── library.svg
│
└── thumbnail/               # Images for thumbnails and channel avatars
    ├── cat.jpg              # User profile picture (header)
    ├── thumbnail-1.webp     # MKBHD
    ├── thumbnail-2.webp     # Markiplier
    ├── thumbnail-3.webp     # SSSniperWolf
    ├── thumbnail-4.webp     # Veritasium
    ├── thumbnail-5.webp     # CS Dojo
    ├── thumbnail-6.webp     # MrBeast
    ├── thumbnail-7.webp     # RealLifeLore
    ├── thumbnail-8.webp     # Tech Vision
    ├── thumbnail-9.webp     # ThenX
    ├── thumbnail-10.webp    # Business Insider
    ├── thumbnail-11.webp    # Destination Tips
    ├── thumbnail-12.webp    # TED-Ed
    └── channel-1.jpeg  →  channel-12.jpeg   # Channel profile pictures
```

---

## Technologies Used

| Technology | Purpose |
|---|---|
| HTML5 | Page structure and all content markup |
| CSS3 (4 stylesheets) | Layout, component styling, grid |
| Google Fonts | Roboto (UI text) + Saira Stencil One (accent) |

> No JavaScript is used in this project.

---

## Getting Started

1. **Clone or download** the project folder.
2. Make sure the `styles/`, `icons/`, and `thumbnail/` directories are present alongside `yt_project.html` with all their respective files.
3. Open `yt_project.html` directly in any modern browser.

No server, no build step, no installation needed.

---

## Known Limitations

- **No interactivity** — the search bar, hamburger menu, and sidebar links do not function beyond basic navigation.
- **No JavaScript** — no dynamic behavior or DOM manipulation.
- **Static content** — all 12 video cards are hard-coded in HTML; there is no API or data layer.
- **Asset-dependent** — all local images and SVG icons must be present in their respective folders; missing files will show broken image placeholders.

---

## License

This project is intended for educational and portfolio purposes only. YouTube, the YouTube logo, and all related branding are trademarks of Google LLC. This clone is not affiliated with or endorsed by YouTube or Google.
