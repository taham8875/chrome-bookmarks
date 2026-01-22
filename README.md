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

### 2. Start a Local HTTP Server

Due to browser security restrictions (CORS), you need to serve the files over HTTP:

**Python (most common):**
```bash
python3 -m http.server 8000
```

**Node.js:**
```bash
npx http-server -p 8000
```

**PHP:**
```bash
php -S localhost:8000
```

### 3. Open in Browser

Navigate to `http://localhost:8000` in your browser.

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
