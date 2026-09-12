# Welcome to the PhishGuard Wiki

PhishGuard is a free, open-source browser extension that detects phishing and credential-harvesting attacks in real time — using local heuristic analysis instead of blacklists. No data ever leaves your device.

This wiki covers setup, internals, and troubleshooting in more depth than the [README](https://github.com/Archit147/Phishguard#readme). If you're just looking to install the extension, start there instead.

## 📖 Pages

- **[Installation Guide](Installation-Guide)** — step-by-step setup for Chrome, Edge, and building from source
- **[How the Heuristic Engine Works](Heuristic-Engine)** — the scoring model, signals used, and how risk scores are calculated
- **[Configuration](Configuration)** — whitelist management and sensitivity settings
- **[Architecture](Architecture)** — how the content script, background worker, and popup fit together
- **[Troubleshooting](Troubleshooting)** — common issues and fixes
- **[Contributing](Contributing)** — how to submit heuristics, report false positives, and open PRs

## 🔗 Quick Links

- [Report a bug](https://github.com/Archit147/Phishguard/issues)
- [Ask a question](https://github.com/Archit147/Phishguard/discussions)
- [Security policy](https://github.com/Archit147/Phishguard/security/policy)

## 🛡️ At a Glance

| | |
|---|---|
| **Detection method** | Local heuristic analysis (no cloud, no blacklist) |
| **Supported browsers** | Chrome, Edge (Chromium-based) |
| **License** | MIT |
| **Data collected** | None |