# Audit Your Vibe Coded Software

A universal audit skill for any website, service, app or firmware — built for vibe-coded software. It verifies whether your software is functional, secure, reliable under load, observable, compliant, and safe to release, then gives a clear **Publish / Do Not Publish** verdict.

## What's inside

```
.
├── README.md
├── LICENSE
└── skills/
    └── audit-vibe-software/
        ├── SKILL.md      # The full skill: 4 audit areas + publish gate + testing taxonomy
        └── skill.yaml    # Skill metadata (name, description, category)
```

## What the skill covers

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

## Install

### Claude Code / OpenCode / Antigravity

Copy the skill folder into your skills directory:

```bash
# Example: OpenCode / Claude Code skills folder
cp -r skills/audit-vibe-software ~/.config/opencode/skills/
```

Or clone the whole repo and point your tool at it:

```bash
git clone https://github.com/Adeen469/Audit-your-vibe-coded-software.git
```

### Use it

Ask your AI assistant to audit your software, for example:

> Use the audit-vibe-software skill and audit my app — is it ready to publish?

The skill audits all four areas, runs the publish gate, and ends with a Publish / Do Not Publish verdict listing every blocking issue by name.

## Companion skills

- [Build Secured Vibe Code Websites](https://github.com/Adeen469/Build-Secured-Vibe-Code-Websites) (`vibe-site-security`) — deep security audit for vibe-coded websites
- [Plan Your Website With AI](https://github.com/Adeen469/Plan-your-website-with-AI) (`vibe-site-planner`) — plan a website before building it
- [Organise Yours Code](https://github.com/Adeen469/Organise-Yours-Code) (`organise-code`, `remove-unwanted-files`) — organize any codebase & clean unneeded files

## License

MIT — see [LICENSE](LICENSE).

## Author

Ansari Mohammed Adeen Sufyan ([@Adeen469](https://github.com/Adeen469))
