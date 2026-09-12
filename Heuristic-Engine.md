<html><head></head><body><h1>How the Heuristic Engine Works</h1>
<p>PhishGuard doesn't rely on a blacklist of known-bad domains. Instead, it runs a local scoring engine against every page you visit, evaluating a set of independent signals and combining them into a single risk score — all in milliseconds, entirely on your device.</p>
<h2>The Pipeline</h2>
<pre><code>Page Load → Capture (DOM + URL) → Signal Checks → Weighted Score (0–100) → Decision
</code></pre>
<ol>
<li><strong>Capture</strong> — the content script reads the page's DOM structure and full URL directly from the browser, in memory only.</li>
<li><strong>Signal checks</strong> — each signal below runs independently and returns a score contribution.</li>
<li><strong>Aggregate</strong> — contributions are summed into a single 0–100 risk score.</li>
<li><strong>Decision</strong> — the score is mapped to an action (see <a href="https://claude.ai/chat/a104c5c1-e3ca-47a1-beca-15c6810fede7#score-bands">Score Bands</a> below).</li>
</ol>
<h2>Signals Used</h2>

Signal | What it checks | Why it matters
-- | -- | --
Typosquatting / homograph detection | Character substitutions (amaz0n.com, paypa1.com), lookalike Unicode characters | Attackers register near-identical domains to trick users at a glance
Domain age & registration pattern | How recently the domain was registered | Phishing domains are frequently only days old
SSL certificate validation | Whether a valid certificate is present, and whether it's extended-validation | Missing or generic certificates are a common (though not definitive) red flag
Hidden credential-harvesting forms | Forms that collect login data but aren't visually tied to a legitimate branded page | A core pattern in credential-phishing attacks
Suspicious redirect chains | Multiple redirects before landing on the final page | Used to obscure the true destination
Keyword density analysis | Urgency-driven language ("verify your account now", "suspended") | A classic social-engineering pattern in phishing copy


<h2>Tuning &amp; False Positives</h2>
<p>The scoring weights are tuned to minimize false positives on legitimate sites while still catching zero-day attacks. If you hit a false positive:</p>
<ol>
<li>Click <strong>Trust this site</strong> on the warning to whitelist it locally (see <a href="https://claude.ai/chat/Configuration">Configuration</a>)</li>
<li>Optionally, <a href="https://github.com/Archit147/Phishguard/issues">open an issue</a> with the domain and which signal(s) likely triggered it, so the heuristics can be improved for everyone</li>
</ol>
<h2>Extending the Engine</h2>
<p>Contributors adding new signals should:</p>
<ul>
<li>Keep all analysis synchronous and local — no network calls from the engine</li>
<li>Return a bounded score contribution (not an unbounded value) so the 0–100 scale stays meaningful</li>
<li>Include test cases for both true positives and expected-safe pages</li>
</ul>
<p>See <a href="https://claude.ai/chat/Contributing">Contributing</a> for the full process.</p></body></html># How the Heuristic Engine Works

PhishGuard doesn't rely on a blacklist of known-bad domains. Instead, it runs a local scoring engine against every page you visit, evaluating a set of independent signals and combining them into a single risk score — all in milliseconds, entirely on your device.

## The Pipeline

```
Page Load → Capture (DOM + URL) → Signal Checks → Weighted Score (0–100) → Decision
```

1. **Capture** — the content script reads the page's DOM structure and full URL directly from the browser, in memory only.
2. **Signal checks** — each signal below runs independently and returns a score contribution.
3. **Aggregate** — contributions are summed into a single 0–100 risk score.
4. **Decision** — the score is mapped to an action (see [[Score Bands](https://claude.ai/chat/a104c5c1-e3ca-47a1-beca-15c6810fede7#score-bands)](#score-bands) below).

## Signals Used

| Signal | What it checks | Why it matters |
|---|---|---|
| **Typosquatting / homograph detection** | Character substitutions (`amaz0n.com`, `paypa1.com`), lookalike Unicode characters | Attackers register near-identical domains to trick users at a glance |
| **Domain age & registration pattern** | How recently the domain was registered | Phishing domains are frequently only days old |
| **SSL certificate validation** | Whether a valid certificate is present, and whether it's extended-validation | Missing or generic certificates are a common (though not definitive) red flag |
| **Hidden credential-harvesting forms** | Forms that collect login data but aren't visually tied to a legitimate branded page | A core pattern in credential-phishing attacks |
| **Suspicious redirect chains** | Multiple redirects before landing on the final page | Used to obscure the true destination |
| **Keyword density analysis** | Urgency-driven language ("verify your account now", "suspended") | A classic social-engineering pattern in phishing copy |

*(This list reflects the categories shown in the product demo — see the source in `src/engine/` for the exact current signal set and weights.)*

## Score Bands

| Score | Verdict | Action |
|---|---|---|
| 0–30 | ✅ Safe | No interruption |
| 30–60 | ⚠️ Suspicious | Warning banner shown |
| 60–100 | 🚫 Dangerous | Full-screen block before any page interaction |

## Why Local Heuristics Instead of a Blacklist?

| | Local Heuristics (PhishGuard) | Blacklist Lookup |
|---|---|---|
| New/unlisted attacks | ✅ Detected immediately | ❌ Missed until reported |
| Response time | Instant, no network call | Depends on network latency |
| Privacy | Nothing leaves your device | URLs sent to a third-party server |
| Works offline | ✅ Yes | ❌ No |

## Tuning & False Positives

The scoring weights are tuned to minimize false positives on legitimate sites while still catching zero-day attacks. If you hit a false positive:

1. Click **Trust this site** on the warning to whitelist it locally (see [[Configuration](https://claude.ai/chat/Configuration)](Configuration))
2. Optionally, [[open an issue](https://github.com/Archit147/Phishguard/issues)](https://github.com/Archit147/Phishguard/issues) with the domain and which signal(s) likely triggered it, so the heuristics can be improved for everyone

## Extending the Engine

Contributors adding new signals should:

- Keep all analysis synchronous and local — no network calls from the engine
- Return a bounded score contribution (not an unbounded value) so the 0–100 scale stays meaningful
- Include test cases for both true positives and expected-safe pages

See [[Contributing](https://claude.ai/chat/Contributing)](Contributing) for the full process.