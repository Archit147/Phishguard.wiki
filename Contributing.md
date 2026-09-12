# Contributing

Thanks for your interest in improving PhishGuard! Contributions of all kinds are welcome — code, heuristic improvements, documentation, and bug reports.

## Ways to Contribute

- 🐛 **Report bugs** — [[open an issue](https://github.com/Archit147/Phishguard/issues)](https://github.com/Archit147/Phishguard/issues)
- ⚠️ **Report false positives/negatives** — help tune the heuristic engine (see below)
- 💡 **Suggest features** — start a [[discussion](https://github.com/Archit147/Phishguard/discussions)](https://github.com/Archit147/Phishguard/discussions) before large changes
- 🧠 **Improve heuristics** — add or refine detection signals in `src/engine/`
- 📝 **Improve documentation** — including this wiki
- 🔧 **Fix bugs / submit PRs** — see the workflow below

## Reporting False Positives / False Negatives

This is one of the most valuable contributions you can make. When reporting:

1. Include the **URL pattern** that triggered (or should have triggered) a warning — do not link directly to a live credential-harvesting page
2. Note which risk band it received (Safe / Suspicious / Dangerous) if known
3. Explain what you expected instead
4. If possible, note which signal(s) you think were responsible (see [[How the Heuristic Engine Works](https://claude.ai/chat/Heuristic-Engine)](Heuristic-Engine))

Open these as [[issues](https://github.com/Archit147/Phishguard/issues)](https://github.com/Archit147/Phishguard/issues) labeled `false-positive` or `false-negative`.

## Development Workflow

1. **Fork** the repository
2. **Clone** your fork:

   ```bash
   git clone https://github.com/your-username/Phishguard.git
   cd Phishguard
   npm install
   ```

3. **Create a branch**:

   ```bash
   git checkout -b feature/your-feature
   ```

4. **Make your changes** — see [[Architecture](https://claude.ai/chat/Architecture)](Architecture) for how the codebase is organized
5. **Test locally** by loading the unpacked extension (see [[Installation Guide](https://claude.ai/chat/Installation-Guide)](Installation-Guide))
6. **Commit** with a clear message:

   ```bash
   git commit -m "Add detection for suspicious punycode domains"
   ```

7. **Push and open a Pull Request** against `main`

## Pull Request Guidelines

- Keep PRs focused on a single change where possible
- Describe **what** changed and **why** in the PR description
- If you added or modified a heuristic signal, include example URLs/pages it affects (true positives and expected-safe cases)
- Update relevant documentation (README, wiki pages) if your change affects setup, configuration, or behavior
- Be responsive to review feedback — it usually means we're close to merging

## Adding a New Heuristic Signal

If you're contributing to the detection engine specifically:

- Keep the signal **synchronous and local** — no network calls
- Return a bounded score contribution consistent with the existing weighting scale
- Add test cases covering both pages that should trigger it and pages that shouldn't
- Document the new signal in [[How the Heuristic Engine Works](https://claude.ai/chat/Heuristic-Engine)](Heuristic-Engine)

## Code Style

- Follow the existing formatting/linting configuration in the repo (run `npm run lint` if available)
- Keep functions small and testable, especially within `src/engine/`

## Code of Conduct

Be respectful and constructive. This is a community project built to help keep people safe online — please keep interactions welcoming, per the guidelines in our [[Discussions](https://github.com/Archit147/Phishguard/discussions)](https://github.com/Archit147/Phishguard/discussions).

## Questions?

Ask in [[Discussions](https://github.com/Archit147/Phishguard/discussions)](https://github.com/Archit147/Phishguard/discussions) before starting on anything large, so we can make sure the approach lines up with the project's direction.