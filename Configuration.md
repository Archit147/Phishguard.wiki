<html><head></head><body><h1>Configuration</h1>
<p>PhishGuard works out of the box with no setup required, but you can customize its behavior from the options page.</p>
<h2>Opening Settings</h2>
<ul>
<li>Click the PhishGuard icon in your toolbar, then <strong>Settings</strong></li>
<li>Or go to <code>chrome://extensions</code>, find PhishGuard, and click <strong>Extension options</strong></li>
</ul>
<h2>Whitelist Management</h2>
<p>If PhishGuard flags a site you trust, you can whitelist it so it's never flagged again.</p>
<p><strong>To whitelist a site:</strong></p>
<ol>
<li>When a warning appears, click <strong>Trust this site</strong></li>
<li>Or, from the options page, go to the <strong>Whitelist</strong> tab and add a domain manually</li>
</ol>
<p><strong>To remove a site from the whitelist:</strong></p>
<ol>
<li>Open the options page</li>
<li>Go to the <strong>Whitelist</strong> tab</li>
<li>Click <strong>Remove</strong> next to the domain</li>
</ol>
<blockquote>
<p>The whitelist is stored entirely locally in your browser profile. It's never synced to a server and isn't shared between devices unless your browser's own sync feature is enabled for extension storage.</p>
</blockquote>
<h2>Sensitivity</h2>
<p><em>(If supported by your build — check <code>src/options/</code> for the current implementation.)</em></p>
<p>You can adjust how aggressively the heuristic engine flags suspicious pages:</p>

Level | Behavior
-- | --
Relaxed | Only flags pages with strong, high-confidence signals — fewer interruptions, may miss borderline cases
Balanced (default) | The tuned default — recommended for most users
Strict | Flags on weaker signals too — more interruptions, better coverage of borderline/edge cases


<h2>Notifications</h2>
<p>You can choose whether PhishGuard shows a toolbar badge, a full warning overlay, or both when it detects a threat, from the <strong>Notifications</strong> tab in settings.</p>
<h2>Resetting Configuration</h2>
<p>To reset all settings and clear your whitelist:</p>
<ol>
<li>Open the options page</li>
<li>Go to <strong>Advanced</strong></li>
<li>Click <strong>Reset to defaults</strong></li>
</ol>
<p>This does not affect your browsing history or any other browser data — it only clears PhishGuard's own local storage.</p>
<h2>Data Storage</h2>
<p>All configuration (whitelist, sensitivity, notification preferences) is stored using the browser's local extension storage. See the <a href="https://github.com/Archit147/Phishguard#privacy">Privacy</a> section of the README for details on what is — and isn't — stored.</p></body></html># Configuration

PhishGuard works out of the box with no setup required, but you can customize its behavior from the options page.

## Opening Settings

- Click the PhishGuard icon in your toolbar, then **Settings**
- Or go to `chrome://extensions`, find PhishGuard, and click **Extension options**

## Whitelist Management

If PhishGuard flags a site you trust, you can whitelist it so it's never flagged again.

**To whitelist a site:**

1. When a warning appears, click **Trust this site**
2. Or, from the options page, go to the **Whitelist** tab and add a domain manually

**To remove a site from the whitelist:**

1. Open the options page
2. Go to the **Whitelist** tab
3. Click **Remove** next to the domain

> The whitelist is stored entirely locally in your browser profile. It's never synced to a server and isn't shared between devices unless your browser's own sync feature is enabled for extension storage.

## Sensitivity

*(If supported by your build — check `src/options/` for the current implementation.)*

You can adjust how aggressively the heuristic engine flags suspicious pages:

| Level | Behavior |
|---|---|
| **Relaxed** | Only flags pages with strong, high-confidence signals — fewer interruptions, may miss borderline cases |
| **Balanced** (default) | The tuned default — recommended for most users |
| **Strict** | Flags on weaker signals too — more interruptions, better coverage of borderline/edge cases |

## Notifications

You can choose whether PhishGuard shows a toolbar badge, a full warning overlay, or both when it detects a threat, from the **Notifications** tab in settings.

## Resetting Configuration

To reset all settings and clear your whitelist:

1. Open the options page
2. Go to **Advanced**
3. Click **Reset to defaults**

This does not affect your browsing history or any other browser data — it only clears PhishGuard's own local storage.

## Data Storage

All configuration (whitelist, sensitivity, notification preferences) is stored using the browser's local extension storage. See the [[Privacy](https://github.com/Archit147/Phishguard#privacy)](https://github.com/Archit147/Phishguard#privacy) section of the README for details on what is — and isn't — stored.