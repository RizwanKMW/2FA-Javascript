# 🔐 2FA Code Generator

A lightweight, **client-side** TOTP (Time-Based One-Time Password) generator that runs entirely in your browser. No server requests, no backend dependencies — just open and use.

![2FA Code Generator](key.png)

## ✨ Features

- **Instant Code Generation** — TOTP codes are generated locally using the Web Crypto API. Zero network requests.
- **Auto-Refresh** — Codes automatically regenerate every 30 seconds with a visual countdown timer.
- **One-Click Copy** — Copy generated codes to your clipboard instantly.
- **Privacy First** — Your secret key never leaves the browser. All computation is 100% client-side.
- **Mobile Friendly** — Responsive design built with Bootstrap 5.
![2FA demo](screenshoot.jpg)
## 🚀 Getting Started

### Option 1: Open Directly

Simply open `index.html` in any modern browser — no server required.

### Option 2: Host on Any Web Server

Upload `index.html` and `key.png` to any static file host (Namecheap, GitHub Pages, Netlify, etc.).

```
your-server/
├── index.html
└── key.png
```

That's it. No PHP, no Node.js, no build step.

## 📖 Usage

1. Open the app in your browser.
2. Enter your **Base32-encoded secret key** (the one you get when setting up 2FA).
3. Click **Generate Code** (or press Enter).
4. Your 6-digit code appears instantly with a countdown showing when it expires.
5. Click **Copy** to copy the code to your clipboard.

## 🔧 How It Works

The app implements the [TOTP algorithm (RFC 6238)](https://datatracker.ietf.org/doc/html/rfc6238) in JavaScript:

1. **Base32 Decode** — The secret key is decoded from Base32 to raw bytes.
2. **HMAC-SHA1** — The current time counter (`floor(unix_time / 30)`) is signed using the Web Crypto API.
3. **Dynamic Truncation** — A 6-digit code is extracted from the HMAC result.

This is the same algorithm used by Google Authenticator, Authy, and other TOTP apps.

## 🛡️ Security

- **No server communication** — The secret key is never transmitted over the network.
- **No storage** — The key is not saved in cookies, localStorage, or anywhere else. It exists only in memory while the tab is open.
- **HTTPS recommended** — When hosting online, always use HTTPS to protect the page from tampering.

## 📋 Requirements

- Any modern browser (Chrome, Firefox, Safari, Edge)
- Web Crypto API support (all modern browsers since 2015+)

## 📄 License

MIT License — feel free to use, modify, and distribute.
