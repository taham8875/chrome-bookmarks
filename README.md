# Random Bookmark Viewer

A web app to browse your Chrome bookmarks randomly. View one bookmark at a time with domain filtering and statistics.

## Features

- Display random bookmarks one at a time
- Filter by domain (e.g., only YouTube or GitHub bookmarks)
- View statistics: total bookmarks, unique domains, top sites
- Dark mode interface
- Privacy-focused: 100% offline, no external requests
- Zero dependencies: pure HTML/CSS/JavaScript

## Quick Start

### 1. Copy Your Bookmarks File

**Linux/Mac:**
```bash
cp ~/.config/google-chrome/Default/Bookmarks bookmarks.json
```

**Windows:**
```bash
copy "%LOCALAPPDATA%\Google\Chrome\User Data\Default\Bookmarks" bookmarks.json
```

**Chromium:**
```bash
cp ~/.config/chromium/Default/Bookmarks bookmarks.json
```

**Try the demo first:**
```bash
cp bookmarks.sample.json bookmarks.json
```

### 2. Open in Browser

Double-click `index.html` or open it with your browser. No server needed.

## Usage

1. Click "Next Random Bookmark" to see a random bookmark
2. Use the dropdown to filter by domain
3. Click the URL to open it in a new tab
4. View stats at the top of the page

## Privacy

- Your `bookmarks.json` is excluded from git (see `.gitignore`)
- All processing happens in your browser
- No data sent to any server
- Works completely offline
