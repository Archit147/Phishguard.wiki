# Architecture

PhishGuard is a Manifest V3 browser extension made up of a content script, a background service worker, a popup UI, and an options page, all communicating through Chrome's extension messaging APIs. No component ever makes an external network request as part of threat detection.

## High-Level Overview

```
┌─────────────────┐      ┌───────────────────────┐      ┌──────────────┐
│  Content Script   │ ───▶ │  Background Service    │ ───▶ │   Popup UI    │
│  (runs on page)   │      │  Worker (engine host)  │      │  (toolbar)     │
└─────────────────┘      └───────────────────────┘      └──────────────┘
                                     │
                                     ▼
                          ┌───────────────────────┐
                          │  Heuristic Engine       │
                          │  (src/engine/)          │
                          └───────────────────────┘
                                     │
                                     ▼
                          ┌───────────────────────┐
                          │  Local Storage           │
                          │  (whitelist, settings)   │
                          └───────────────────────┘
```

## Components

### Content Script (`src/content/`)

- Injected into every page on load
- Reads the DOM structure and current URL
- Sends this data to the background service worker for scoring
- Renders the warning banner or full-screen block overlay when instructed

### Background Service Worker (`src/background/`)

- The extension's central coordinator (Manifest V3 replaces the old persistent background page with an event-driven service worker)
- Receives page data from content scripts
- Invokes the heuristic engine and receives a risk score
- Applies score-band logic and messages the content script with a verdict
- Manages the whitelist and settings in local storage

### Heuristic Engine (`src/engine/`)

- A pure, synchronous scoring module with no network or DOM dependencies of its own
- Takes captured page data as input, returns a 0–100 risk score and a breakdown of triggered signals
- See [[How the Heuristic Engine Works](https://claude.ai/chat/Heuristic-Engine)](Heuristic-Engine) for signal details

### Popup (`src/popup/`)

- Shown when you click the toolbar icon
- Displays the current page's risk score and triggered indicators
- Provides quick actions like whitelisting the current site

### Options Page (`src/options/`)

- Full settings UI: whitelist management, sensitivity, notifications
- See [[Configuration](https://claude.ai/chat/Configuration)](Configuration)

## Data Flow for a Single Page Load

1. Content script activates and captures DOM + URL
2. Data is sent to the background service worker via `chrome.runtime.sendMessage`
3. Background worker calls the heuristic engine synchronously
4. Engine returns a score and indicator breakdown
5. Background worker checks the whitelist and applies score-band logic
6. Verdict is sent back to the content script
7. Content script renders the appropriate UI (nothing, a banner, or a full block) and updates the toolbar badge

## Design Principles

- **Local-first** — no component makes network requests as part of detection; everything runs synchronously on-device
- **Fail closed on ambiguity, but tuned to avoid noise** — the scoring model favors precision to keep false positives low (see [[How the Heuristic Engine Works](https://claude.ai/chat/Heuristic-Engine)](Heuristic-Engine))
- **Minimal permissions** — the extension requests only the permissions needed to read page content and store settings locally

## Manifest Permissions

*(Reflects a typical Manifest V3 setup — check `manifest.json` in the repo root for the exact current list.)*

- `activeTab` / `scripting` — to inject the content script and read page content
- `storage` — to persist the whitelist and settings locally

PhishGuard intentionally does **not** request broad host permissions beyond what's needed for on-page analysis, and does not request `webRequest` or any permission that would allow remote data collection.