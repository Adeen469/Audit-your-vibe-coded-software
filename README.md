# Audit Your Vibe Coded Software

A universal audit skill for any website, service, app or firmware — built for vibe-coded software. It verifies whether your software is functional, secure, reliable under load, observable, compliant, and safe to release, then gives a clear **Publish / Do Not Publish** verdict.

## What's inside

```
.
├── README.md
├── LICENSE
└── skills/
    ├── audit-vibe-software/
    │   ├── SKILL.md      # The full skill: 4 audit areas + publish gate + testing taxonomy
    │   └── skill.yaml    # Skill metadata (name, description, category)
    ├── autocannon-load-test/
    │   ├── SKILL.md      # Load-test with Autocannon (100 users, latency, errors)
    │   └── skill.yaml
    ├── lighthouse-speed-test/
    │   ├── SKILL.md      # Speed-test with Google Lighthouse (Core Web Vitals)
    │   └── skill.yaml
    └── gitleaks-secrets-scan/
        ├── SKILL.md      # Scan git history for leaked secrets with Gitleaks
        └── skill.yaml
    └── legal-risks-check/
        ├── SKILL.md      # Laws that fine vibe-coded apps (DPDP, GDPR, CIPA, CAN-SPAM + 12 more)
        └── skill.yaml
```

## Skills in this repo

### 1. audit-vibe-software — Universal Audit & Publish Gate

**Audit areas (4)**

1. **Functional & edge-case audit** — core journeys end-to-end, invalid & boundary inputs, empty/loading/error states, platform & device compatibility
2. **Security & data protection audit** — server-side auth & authorization, injection defense (SQL/NoSQL, XSS, CSRF, SSRF, path traversal), secrets hygiene, HTTPS/headers/dependencies
3. **Performance, scalability & reliability audit** — latency & resource use, N+1 queries, concurrency & abuse limits, timeouts/retries/fallbacks, migrations & backups
4. **Observability, legal & release readiness** — structured logs, error tracking, health endpoints, alerts, SEO & accessibility, privacy/terms/consent, rollback readiness

**Publish gate (4 checks)**

1. **Automated CI gate** — lint, type-check, unit/integration tests, security/dependency checks, clean build
2. **Staging verification** — production-like staging, end-to-end flows, permission checks, migrations
3. **Severity triage** — Critical/High blockers (auth bypass, data loss, broken core flows, missing rollback) resolved & re-verified
4. **Launch & post-publish check** — clean deploy, live smoke checks, error/latency/log monitoring

**Testing taxonomy (how organizations test)**

- **Static testing** — inspection (5 steps), walkthrough, technical review (self/peer), static analysis & linting
- **Dynamic testing by level** — unit (drivers/stubs), integration (top-down, bottom-up, sandwich, big bang), system, acceptance (alpha/beta)
- **Black-box & white-box** — coverage metrics (statement, path, decision, function), cyclomatic complexity, BVA, equivalence partitioning, decision tables, state transitions, gray-box
- **Functional & non-functional** — smoke, sanity, regression, exploratory/retesting, load & stress, security (CIA + non-repudiation), client-server/distributed, GUI/usability/accessibility, operational
- **Governance** — test plan & entry/exit criteria, test case database, defect lifecycle (New → Open → Assign → Test → Verified → Closed), reporting & metrics, manual vs automation in CI/CD

### 2. autocannon-load-test — Load Test Before Launch

Simulate real users with Autocannon and find out if your app survives traffic.

- **Run** — `npx autocannon <url>`, `npx autocannon -c 100 -d 10 <url>` (100 users, 10 seconds)
- **Read** — average + p50/p90/p95/p99 latency, requests/sec, errors, timeouts, 4xx/5xx counts
- **Verdict** — Pass / Slow / Fails Under Load (e.g. avg 1,860 ms at 100 users = launch blocker)
- **Fix** — slow queries & N+1, caching, rate limits, connection pools, background jobs — then re-test with the same settings

### 3. lighthouse-speed-test — Speed Test Like Google Does

Speed-test any website with Google Lighthouse on a cheap phone + slow 4G.

- **Run** — Chrome DevTools → Lighthouse tab, `npx lighthouse <url> --view`, or PageSpeed Insights
- **Read** — Performance / Accessibility / Best Practices / SEO scores + Core Web Vitals (LCP < 2.5s, INP < 200ms, CLS < 0.1)
- **Verdict** — Good (90+), Needs Work (50–89), Launch Blocker (< 50) — e.g. LCP 5.9s, score 41/100 = too slow to launch
- **Fix** — optimize images (WebP/AVIF, lazy-load), remove render-blocking JS/CSS, caching + CDN, fix layout shift, alt text & contrast

### 4. gitleaks-secrets-scan — Find Leaked Secrets in Git History

Scan any Git repo for leaked secrets with Gitleaks — API keys, tokens, private keys and passwords hiding in code, config and full git history.

- **Install** — Windows (`choco install gitleaks`), Mac (`brew install gitleaks`), Linux (binary / `go install`), Docker
- **Scan** — `gitleaks detect` (working tree), `gitleaks detect --log-opts=--all` (full history), `gitleaks protect --staged` (pre-commit)
- **Fix a leak** — revoke the key first, then remove from history (`git filter-repo` / BFG), add to `.gitignore`, replace with env vars, re-scan to zero

### 5. legal-risks-check — Laws That Can Fine Your App

Check a vibe-coded app against 16 laws that actually fine founders. For each law: who it applies to, what it requires, the maximum penalty, a real case, and the exact check.

- **India** — DPDP Act 2023 (max ₹250 crore, child consent, duties from 13 May 2027), IT Act 2000 + IT Rules 2021 (grievance officer, takedown), Consumer Protection E-Commerce Rules 2020 + Dark Patterns Guidelines 2023
- **EU** — GDPR (max €20M / 4% turnover; Google Fonts case: €100 damages, Munich 2022), EU AI Act (max €35M / 7%; transparency duties already apply), DSA / DMA (max 6% / 10% turnover)
- **USA** — CIPA (session replay, $5,000 per violation, courts split), CAN-SPAM ($53,088 per email), COPPA (under-13, parental consent), TCPA (SMS, $500–$1,500 per message), BIPA (biometrics, $1,000–$5,000 per violation), CCPA / CPRA (California privacy), ADA (accessibility)
- **UK** — Online Safety Act 2023 (age checks, £18M / 10% turnover)
- **Global privacy** — LGPD (Brazil), PIPEDA (Canada), POPIA (South Africa), PDPA (Singapore)

Includes a priority order (fix per-violation penalties first) and a Ready / Needs Work / Do Not Launch verdict. Not legal advice — take real legal advice before relying on it.

## Install

### Claude Code / OpenCode / Antigravity

Copy the skill folder into your skills directory:

```bash
# Example: OpenCode / Claude Code skills folder
cp -r skills/audit-vibe-software skills/autocannon-load-test skills/lighthouse-speed-test skills/gitleaks-secrets-scan skills/legal-risks-check ~/.config/opencode/skills/
```

Or clone the whole repo and point your tool at it:

```bash
git clone https://github.com/Adeen469/Audit-your-vibe-coded-software.git
```

### Use it

Ask your AI assistant to audit your software, for example:

> Use the audit-vibe-software skill and audit my app — is it ready to publish?

Or run one of the three pre-launch checks from the reel:

> Use the autocannon-load-test skill and load-test my app with 100 users.
>
> Use the lighthouse-speed-test skill and check my site speed on mobile.
>
> Use the gitleaks-secrets-scan skill and check git history for leaked secrets.
>
> Use the legal-risks-check skill and check which laws apply to my app before launch.

The skill audits all four areas, runs the publish gate, and ends with a Publish / Do Not Publish verdict listing every blocking issue by name.

## Companion skills

- [Build Secured Vibe Code Websites](https://github.com/Adeen469/Build-Secured-Vibe-Code-Websites) (`vibe-site-security`) — deep security audit for vibe-coded websites
- [Plan Your Website With AI](https://github.com/Adeen469/Plan-your-website-with-AI) (`vibe-site-planner`) — plan a website before building it
- [Organise Yours Code](https://github.com/Adeen469/Organise-Yours-Code) (`organise-code`, `remove-unwanted-files`) — organize any codebase & clean unneeded files

## License

MIT — see [LICENSE](LICENSE).

## Author

Ansari Mohammed Adeen Sufyan ([@Adeen469](https://github.com/Adeen469))
