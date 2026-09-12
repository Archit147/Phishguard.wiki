# Troubleshooting

Common issues and how to resolve them. If your issue isn't listed here, please [[open an issue](https://github.com/Archit147/Phishguard/issues)](https://github.com/Archit147/Phishguard/issues).

## Installation Issues

### "Manifest file is missing or unreadable"

You likely selected the wrong folder in **Load unpacked**. Make sure you:

1. Ran `npm run build` first
2. Selected the `dist/` folder (not the repo root) when loading the extension

### Build fails with npm errors

- Confirm you're running Node.js 18+: `node -v`
- Delete `node_modules` and `package-lock.json`, then run `npm install` again
- Make sure you're using npm, not a different package manager, unless the repo specifies otherwise

## Extension Not Working

### The icon is greyed out / nothing happens on page load

1. Go to `chrome://extensions` and confirm PhishGuard is **enabled**
2. Check for errors: click **Errors** on the PhishGuard card if shown
3. Open the background service worker console: on the PhishGuard card, click **service worker** under "Inspect views" and check the Console tab for errors
4. Try reloading the extension (the circular reload icon on the card)

### PhishGuard doesn't detect a page I expect it to flag

- The heuristic engine is tuned to avoid false positives, so borderline pages may score below the warning threshold — see [[Score Bands](https://claude.ai/chat/Heuristic-Engine#score-bands)](Heuristic-Engine#score-bands)
- Confirm the site isn't already in your [[whitelist](https://claude.ai/chat/Configuration#whitelist-management)](Configuration#whitelist-management)
- [[Open an issue](https://github.com/Archit147/Phishguard/issues)](https://github.com/Archit147/Phishguard/issues) with the URL pattern (not the live credential-harvesting site itself) so the heuristics can be improved

### PhishGuard flags a legitimate site (false positive)

1. Click **Trust this site** on the warning banner to whitelist it immediately
2. Consider [[reporting it](https://github.com/Archit147/Phishguard/issues)](https://github.com/Archit147/Phishguard/issues) so the underlying heuristic can be tuned

## Performance Issues

### Pages feel slower after installing PhishGuard

Analysis is designed to complete in well under a second and run asynchronously where possible. If you notice a consistent slowdown:

1. Confirm you're on the latest version — pull and rebuild if installed from source
2. Try disabling other extensions to rule out a conflict
3. [[Open an issue](https://github.com/Archit147/Phishguard/issues)](https://github.com/Archit147/Phishguard/issues) with your browser version and the site where you noticed the slowdown

## Settings Issues

### My whitelist or settings disappeared

- Settings are stored in local extension storage tied to your browser profile. Clearing browser data (including "Cookies and site data" or "Extension data" in some browsers) can remove them
- Reinstalling or updating the extension should **not** clear local storage — if it did, please [[open an issue](https://github.com/Archit147/Phishguard/issues)](https://github.com/Archit147/Phishguard/issues)

### Changes in the options page aren't taking effect

1. Make sure you clicked **Save** (if the options page requires an explicit save)
2. Try reloading any open tabs, since already-loaded content scripts may not immediately reflect new settings

## Still Stuck?

- Search [[existing issues](https://github.com/Archit147/Phishguard/issues)](https://github.com/Archit147/Phishguard/issues) — your problem may already be reported
- Ask in [[Discussions](https://github.com/Archit147/Phishguard/discussions)](https://github.com/Archit147/Phishguard/discussions)
- Open a [[new issue](https://github.com/Archit147/Phishguard/issues)](https://github.com/Archit147/Phishguard/issues) with:
  - Your browser and version
  - Steps to reproduce
  - Console errors, if any (see [[Extension Not Working](https://claude.ai/chat/a104c5c1-e3ca-47a1-beca-15c6810fede7#extension-not-working)](#extension-not-working) above for how to check)