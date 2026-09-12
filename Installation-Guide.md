<html><head></head><body><h1>Installation Guide</h1>
<p>PhishGuard can be installed from the Chrome Web Store (once published) or loaded from source for development and testing.</p>
<h2>Option 1: Chrome Web Store</h2>
<blockquote>
<p>Coming soon. Once published, this will be the easiest way to install PhishGuard — one click, automatic updates, no developer mode required.</p>
</blockquote>
<h2>Option 2: Install from Source (Developer Mode)</h2>
<p>Use this method if you want the latest unreleased changes, or if you're contributing to the project.</p>
<h3>Prerequisites</h3>
<ul>
<li><a href="https://nodejs.org/">Node.js</a> 18 or later and npm</li>
<li>Google Chrome or Microsoft Edge (any Chromium-based browser)</li>
<li><a href="https://git-scm.com/">Git</a></li>
</ul>
<h3>Steps</h3>
<ol>
<li>
<p><strong>Clone the repository</strong></p>
<pre><code class="language-bash">git clone https://github.com/Archit147/Phishguard.git
cd Phishguard
</code></pre>
</li>
<li>
<p><strong>Install dependencies</strong></p>
<pre><code class="language-bash">npm install
</code></pre>
</li>
<li>
<p><strong>Build the extension</strong></p>
<pre><code class="language-bash">npm run build
</code></pre>
<p>This produces a production-ready build in the <code>dist/</code> folder.</p>
</li>
<li>
<p><strong>Load it into your browser</strong></p>
<ul>
<li>Open <code>chrome://extensions</code> (or <code>edge://extensions</code> in Edge)</li>
<li>Enable <strong>Developer mode</strong> using the toggle in the top-right corner</li>
<li>Click <strong>Load unpacked</strong></li>
<li>Select the <code>dist/</code> folder from the cloned repository</li>
</ul>
</li>
<li>
<p><strong>Pin the extension</strong></p>
<p>Click the puzzle-piece icon in your browser toolbar and pin PhishGuard so it's always visible.</p>
</li>
<li>
<p><strong>Verify it's working</strong></p>
<p>Visit any site — PhishGuard's icon should be active in your toolbar. Open the popup to confirm it reports the current page's risk score.</p>
</li>
</ol>
<h2>Updating</h2>
<p>If you installed from source, pull the latest changes and rebuild:</p>
<pre><code class="language-bash">git pull
npm install
npm run build
</code></pre>
<p>Then go to <code>chrome://extensions</code>, find PhishGuard, and click the reload icon.</p>
<h2>Uninstalling</h2>
<p>Go to <code>chrome://extensions</code> (or <code>edge://extensions</code>), find PhishGuard, and click <strong>Remove</strong>. No PhishGuard data is stored outside your local browser profile, so removing the extension removes everything.</p>
<h2>Troubleshooting Installation</h2>

Problem | Fix
-- | --
"Manifest file is missing or unreadable" | Make sure you selected the dist/ folder, not the repo root, after running npm run build
Extension loads but does nothing | Check chrome://extensions for errors, and open the background service worker's console for logs
Build fails | Confirm you're on Node.js 18+ with node -v, then delete node_modules and run npm install again


<p>See the <a href="https://claude.ai/chat/Troubleshooting">Troubleshooting</a> page for more.</p></body></html># Installation Guide

PhishGuard can be installed from the Chrome Web Store (once published) or loaded from source for development and testing.

## Option 1: Chrome Web Store

> Coming soon. Once published, this will be the easiest way to install PhishGuard — one click, automatic updates, no developer mode required.

## Option 2: Install from Source (Developer Mode)

Use this method if you want the latest unreleased changes, or if you're contributing to the project.

### Prerequisites

- [[Node.js](https://nodejs.org/)](https://nodejs.org/) 18 or later and npm
- Google Chrome or Microsoft Edge (any Chromium-based browser)
- [[Git](https://git-scm.com/)](https://git-scm.com/)

### Steps

1. **Clone the repository**

   ```bash
   git clone https://github.com/Archit147/Phishguard.git
   cd Phishguard
   ```

2. **Install dependencies**

   ```bash
   npm install
   ```

3. **Build the extension**

   ```bash
   npm run build
   ```

   This produces a production-ready build in the `dist/` folder.

4. **Load it into your browser**

   - Open `chrome://extensions` (or `edge://extensions` in Edge)
   - Enable **Developer mode** using the toggle in the top-right corner
   - Click **Load unpacked**
   - Select the `dist/` folder from the cloned repository

5. **Pin the extension**

   Click the puzzle-piece icon in your browser toolbar and pin PhishGuard so it's always visible.

6. **Verify it's working**

   Visit any site — PhishGuard's icon should be active in your toolbar. Open the popup to confirm it reports the current page's risk score.

## Updating

If you installed from source, pull the latest changes and rebuild:

```bash
git pull
npm install
npm run build
```

Then go to `chrome://extensions`, find PhishGuard, and click the reload icon.

## Uninstalling

Go to `chrome://extensions` (or `edge://extensions`), find PhishGuard, and click **Remove**. No PhishGuard data is stored outside your local browser profile, so removing the extension removes everything.

## Troubleshooting Installation

| Problem | Fix |
|---|---|
| "Manifest file is missing or unreadable" | Make sure you selected the `dist/` folder, not the repo root, after running `npm run build` |
| Extension loads but does nothing | Check `chrome://extensions` for errors, and open the background service worker's console for logs |
| Build fails | Confirm you're on Node.js 18+ with `node -v`, then delete `node_modules` and run `npm install` again |

See the [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) page for more.