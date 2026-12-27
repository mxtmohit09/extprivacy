# Privacy Policy — Internet Discipline: Zen Focus

**Last updated:** December 28, 2026

**Internet Discipline: Zen Focus** is a 100% local Chrome extension. It does not operate any backend servers, does not require an account, does not use cookies or analytics, and does **not** transmit any user data off your device.

## 1. Data Accessed Locally
To perform website blocking, YouTube channel/video blocking, Focus Mode, and allowlist bypasses, the extension inspects tab URLs and active YouTube page channel metadata strictly inside your browser:
- **`storage` permission:** Stores your rules, preferences, Internet Wallet balance, and bounded local usage summaries in `chrome.storage.local`.
- **`tabs` permission:** Checks open tabs when rules change, redirects blocked tabs to the local `block.html` page, and opens/focuses the local `dashboard.html` tab.
- **`webNavigation` permission:** Intercepts top-level navigations before a blocked site loads.
- **`*://*.youtube.com/*` content script:** Detects the channel or video currently open on YouTube watch, Shorts, and channel pages so channel-level rules and Focus Mode work locally.

## 2. Data Stored on Your Device
All data stays in `chrome.storage.local` on your device and is automatically bounded:
- Active site blocks, Focus Mode rule, allowlist entries, custom quick blocks, theme, and daily focus goal.
- Aggregated local stats: **domain names and optional user-entered channel rules only** (never full visited URLs with query strings or browsing history) — capped to the top 20 blocked domains (counts, minutes held, session totals, last blocked time), top 15 focus domains, last 30 block sessions (site, start/end time, planned/held minutes, outcome, intercepted tries), last 30 focus sessions (site, start/end time, duration, outcome, wallet minutes earned), last 20 wallet unlocks, 24 hourly counts, 7 weekday counts, and daily summary totals retained for your chosen window (7, 30, or 90 days).

## 3. Zero External Sharing or Network Requests
- No browsing history, URLs, statistics, or personal information are collected, transmitted, sold, or shared with the developer or any third party.
- The extension makes **no external network requests** (no remote APIs, fonts, icons, telemetry, or ads).

## 4. Your Controls
You can inspect, **Export JSON**, **Import JSON**, change the retention window (7, 30, or 90 days), or **Reset stats** at any time from the extension's **Open Dashboard** page. Uninstalling the extension removes all locally stored data.

## 5. Contact
For privacy questions about Internet Discipline: Zen Focus, contact the developer through the Chrome Web Store support tab.
