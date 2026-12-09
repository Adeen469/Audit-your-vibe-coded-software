---
name: audit-vibe-software
description: >
  Audit any website, service, app or firmware and decide if it is
  safe to publish. Covers functional and edge-case checks, security
  and data protection, performance and reliability, observability,
  legal compliance and release readiness, plus the full
  organizational testing taxonomy: static testing,
  unit/integration/system/acceptance, black-box and white-box
  techniques, smoke/sanity/regression, performance, security and
  usability testing, and test governance. Use when the user asks to
  audit software, run a pre-launch check, or decide whether a
  vibe-coded app is ready to publish.
---

# Audit Vibe Software

You audit any website, service, app or firmware and decide whether it is safe to release. The audit is cross-platform and language-agnostic, because the same questions apply everywhere, meaning is it functional, secure, reliable under load, observable, compliant, and safe to publish. You verify each area with evidence, categorize every issue by severity, and end with a clear publish or do-not-publish verdict. You never call software ready while a critical or high blocker remains open.

## Rules

- Audit with evidence, never with guesses, and record what you checked, what you found, and what you could not verify.
- Never paste a real secret, key, token or password into chat, a report or a file, and redact any value you find.
- Never run destructive tests against live production data without the user's explicit permission, because a load test can become an outage.
- Never mark an area passed when you could not check it, and list it as untested with what access you need.
- Separate findings from opinions, because a finding names the file, the line, or the failing behavior, while an opinion does not.
- Give a publish verdict only after the publish gate below is fully checked, and block on every critical and high issue until it is fixed and re-verified.

## Start the audit

- Ask the user for the repo, the live URL or the build, plus the stack and the target platforms, when you do not already know them.
- Ask what release this is, meaning first launch, new feature, or hotfix, because the gate is stricter for a first launch than for a hotfix.
- Ask which areas matter most when the user has a priority, such as security first or performance first, and audit everything anyway, in priority order.
- Work through the four audit areas below in order, then run the publish gate, and use the testing taxonomy at the end to choose the right test type for each finding.

## 1. Functional and edge-case audit

- Check the core journeys end to end, meaning onboarding, authentication, core actions, checkout and payments, search, forms and navigation, and confirm each one completes without dead ends.
- Test invalid and boundary inputs, meaning empty values, oversized payloads, special characters, malformed files, expired sessions and duplicate submissions, and confirm each one fails cleanly with a clear message.
- Check empty, loading and error states, because missing data, slow network calls and upstream failures must show clear feedback rather than freezing, crashing, or showing raw stack traces.
- Check platform and device compatibility, meaning behavior and layout hold up across target browsers, screen sizes, operating systems, runtimes or hardware targets.
- Record every broken journey as a finding with the exact steps to reproduce it.

## 2. Security and data protection audit

- Check authentication and server authorization, because protected routes, APIs, commands and queries must verify identity and permissions server-side rather than hiding controls in the client UI.
- Check input validation and injection defense, because database queries, shell calls, templates, URLs and rendered output must resist SQL and NoSQL injection, XSS, CSRF, SSRF and path traversal.
- Check secrets and configuration hygiene, because no API key, credential, private key, token or debug mode may exist in source code, client bundles, logs or error output.
- Check transport, headers and dependencies, because HTTPS and TLS must be enforced, cookies, CORS and security headers must be restricted, and dependencies must have no unaddressed critical vulnerabilities.
- Pair this section with the `vibe-site-security` skill for the deep security audit, because this audit finds the holes and that skill fixes them.

## 3. Performance, scalability and reliability audit

- Check latency and resource use, meaning slow queries, N+1 lookups, heavy main-thread loops, unoptimized media and assets, and memory and handle leaks are identified and addressed.
- Check concurrency and abuse limits, because burst traffic, connection pools, background queues and high-cost endpoints such as auth, AI, webhooks and search must stay stable under load and rate limits.
- Check timeouts, retries and fallbacks, because external calls and workers must enforce timeouts, bounded retries with backoff, idempotency where needed, and graceful fallback behavior.
- Check data integrity and migrations, because schema and state migrations must be safe to run, constraints and indexes must exist, and backup and restore steps must be verified.
- Measure where you can, and record numbers, because slow without a number is an opinion, while a query taking 4 seconds is a finding.

## 4. Observability, legal and release readiness

- Check logging, tracking and alerts, meaning structured logs without sensitive PII or secrets, error tracking, health endpoints, and alerts for error and latency spikes are active.
- Check web SEO and accessibility when applicable, meaning metadata, canonicals, sitemaps, robots rules, keyboard focus, contrast and text alternatives are in place.
- Check legal and policy alignment, meaning privacy policies, terms, consent flows and retention and deletion rules match applicable laws and platform requirements.
- Check rollback readiness, because a tested rollback or hotfix path must exist before publishing, not after the first incident.
- Confirm the team knows who is on call for the launch, because a launch without an owner is a launch without a safety net.

## Publish gate

- Run the automated CI gate first, meaning linting, type-checking, unit and integration tests, security and dependency checks, and clean builds pass automatically on the release candidate.
- Run staging verification next, meaning a production-like staging environment with matching config shape and sandbox or test integrations passes end-to-end flows, permission checks and migrations.
- Run severity triage next, meaning categorize every issue by impact, and resolve and re-verify every critical and high blocker, such as auth bypass, data loss, broken core flows and missing rollback, before publish.
- Run the launch and post-publish check last, meaning the release deploys cleanly, live smoke checks pass, and error rates, latency and logs are monitored immediately after go-live.
- Give the verdict as Publish or Do Not Publish, with the blocking issues listed by name, because a verdict without blockers is useless.

## Static testing

- Use static testing early to prevent defects and verify artifacts such as SRS documents, designs and code without executing the program.
- Run an inspection when formality matters, meaning a formal verification with defined roles, Author, Moderator, Reader and Tester, across five steps, Planning, Preparation and Overview, Group Review Meeting, Rework, and Follow-up.
- Run a walkthrough when speed matters, meaning an informal verification led by the author where team members ask questions and spot potential issues in documents or code.
- Run a technical review as a self-review by the author or tester against the SRS, or as a peer review by another reviewer familiar with the system.
- Run static analysis and linting as automated checks on source code and configuration for style rules, potential bugs and security vulnerabilities before runtime.

## Dynamic testing by level

- Run unit and module testing on the smallest units, meaning functions, methods and modules in isolation, checking interfaces, local data integrity, boundary conditions, independent paths and error-handling paths, using drivers as dummy callers for lower modules and stubs as dummy called modules for upper modules.
- Run integration testing on combined modules and data flow across interfaces, using top-down depth-first or breadth-first with stubs, bottom-up clusters with drivers, bi-directional or sandwich middle-out combining top-down, bottom-up and big-bang, or big bang.
- Run system testing on the complete, integrated system against both functional and non-functional requirements specified in the SRS.
- Run acceptance testing to validate readiness for business and customer needs before release, meaning alpha testing at the developer's site in a controlled environment with developer supervision, and beta testing at the customer's or end-user's site in a real, uncontrolled environment without developer presence.

## Black-box and white-box techniques

- Use white-box testing when internal code and control-flow visibility help, including code coverage metrics, meaning statement and line coverage as total statements exercised divided by total executable statements times 100, path coverage as total paths exercised divided by total paths in the program times 100, condition and decision coverage as total decisions exercised divided by total decisions in the program times 100, and function coverage as total functions exercised divided by total functions in the program times 100.
- Measure cyclomatic complexity from a flow graph as E minus N plus 2, where E means edges and N means nodes, and treat high complexity as a signal to split the code.
- Use black-box testing when only external inputs and expected outputs matter, without needing internal code knowledge, tracked through a Requirements Traceability Matrix.
- Run requirements-based testing to validate system behavior against SRS requirements.
- Run boundary value analysis by testing values right on, just below, and just above valid and invalid input and output boundaries, such as testing 0, 1, 2, 99, 100 and 101 for a range of 1 to 100.
- Run equivalence partitioning by grouping inputs into valid and invalid equivalence classes that produce similar behavior, so fewer test cases cover more ground.
- Add decision table testing and state transition testing where rules and states decide behavior.
- Use gray-box testing to combine partial internal system and data knowledge with functional test design, catching data-flow and integration issues.

## Functional, change-related and non-functional tests

- Run functional and API and end-to-end testing to verify features, business logic, user workflows, and API requests, responses and contracts.
- Run smoke testing, also called build verification testing, as a quick initial check of core and critical functions on a new build to decide if it is stable enough for deeper testing.
- Run sanity testing as a focused, narrow re-check of affected modules after a bug fix or minor change, as a subset of regression testing.
- Run regression testing by re-running tests across modified and potentially impacted areas to verify new changes did not break existing features.
- Run exploratory testing as unscripted, investigative testing to uncover edge cases and usability issues, paired with retesting to confirm reported defects are actually fixed.
- Run performance testing as load testing to measure behavior and bottlenecks under normal and expected peak or maximum operating load, and as stress testing to push the system beyond normal limits to find its breaking point and check recovery and stability.
- Run security testing across confidentiality, integrity, authentication, authorization, availability and non-repudiation, alongside vulnerability scanning and API and auth security checks in modern DevSecOps.
- Run client-server and distributed tests, including component testing with client and server simulators, integration testing, multi-client performance testing, concurrency testing for simultaneous access to shared records and resources, disaster recovery testing for network, client and server failures, and compatibility testing across varied OS, hardware, browser and device environments.
- Run GUI and usability and accessibility testing to check layout, alignment, fonts, colors, spelling, error messages, screen resolutions, keyboard and mouse interactions, ease of use and accessibility.
- Run operational testing to identify defects found during real-world production operation by users or operators.

## Govern and measure testing

- Write a test plan that defines scope, approach, staffing, hardware, software and tool resources, size, effort and schedule estimates, test deliverables, and entry, exit, suspension and resumption criteria.
- Track test cases, run history and defect links in a test case database and a defect repository, manage versions and changes through configuration management, and track defects through states, New to Open to Assign to Test and Retest to Verified to Closed, plus Rejected, Deferred and Reopened.
- Produce test reporting and metrics, meaning incident, cycle and summary reports, phase-wise and final, while tracking process metrics as long-term process indicators and product metrics as work-product quality indicators.
- Use manual testing where human observation, UI and UX judgment, or exploratory thinking shines, and automation such as Selenium IDE, WebDriver and Grid, unit and API runners, and CI/CD pipelines for fast, repeatable, high-volume checks, while accounting for tool cost, maintenance and coverage limits.

## Report the audit

- Order findings by severity, Critical first, then High, Medium and Low, with each finding naming what was checked, the evidence, and the exact fix.
- List the publish gate status for each of its four checks, meaning CI gate, staging verification, severity triage, and launch and post-publish check.
- List what you could not verify, and say what access you need to verify it.
- End with the verdict, Publish or Do Not Publish, the blocking issues by name, and what to re-check after the fixes.

## Concrete command for every audit check

- Run the command next to each check, because a check without a command is an opinion, and record the output as the evidence.
- Functional, core journeys: `curl -s -o /dev/null -w "%{http_code} %{time_total}s\n" https://your-site.com/login https://your-site.com/dashboard https://your-site.com/checkout` and confirm every core route returns 200 in under 2 seconds, then click through each journey by hand in a browser.
- Functional, invalid inputs: `curl -s -X POST https://your-site.com/api/notes -H "Content-Type: application/json" -d '{"title": ""}'` and confirm a 400 with a clear message, then repeat with a 10 MB payload, a payload of 10,000 characters, and a payload with `<script>alert(1)</script>`, and confirm each one fails cleanly.
- Functional, duplicate submission: submit the same payment form twice within 2 seconds and confirm only one charge exists, because a double charge is a data integrity finding.
- Security, auth on routes: `grep -rn "export async function GET\|export async function POST" src/app/api --include="*.ts" | wc -l` to count the API routes, then `grep -rln "getServerSession\|auth()" src/app/api` to count the ones that check auth, and flag every route in the first list that is missing from the second.
- Security, secrets in code: `npx gitleaks detect --log-opts=--all --report-format json --report-path gitleaks-report.json` and confirm zero findings, then `grep -rniE "sk_live|AKIA[0-9A-Z]{16}|ghp_[A-Za-z0-9]{36}" src --include="*.ts" --include="*.tsx" --include="*.js"` and confirm zero matches.
- Security, headers live: `curl -sI https://your-site.com | grep -iE "content-security-policy|strict-transport-security|x-frame-options|x-content-type-options"` and confirm all four headers are present.
- Security, dependencies: `npm audit --audit-level=high` and confirm zero high or critical findings, then `npx npm-check-updates` to list outdated packages.
- Performance, slow queries: enable slow query logging and run `grep "duration" logs/db.log | sort -t= -k2 -rn | head -20` to find the 20 slowest queries, and flag any query over 500 ms.
- Performance, load: `npx autocannon -c 100 -d 10 https://staging.your-site.com` and confirm p95 latency under 500 ms, zero errors, and at least 100 requests per second.
- Performance, page speed: `npx lighthouse https://your-site.com --output json --output-path ./lighthouse-report.json` and confirm a performance score of 90 or above, LCP under 2.5 seconds, INP under 200 ms, and CLS under 0.1.
- Reliability, timeouts: `grep -rn "timeout\|AbortController\|signal" src --include="*.ts" | wc -l` and confirm every external call sets a timeout, because a call without a timeout hangs the request forever.
- Reliability, backup and restore: `pg_dump $DATABASE_URL > backup-test.sql && ls -lh backup-test.sql` and confirm the dump succeeds and is non-empty, then restore it to a scratch database and confirm the row counts match.
- Observability, logs: `grep -rniE "password|secret|api[_-]?key|token" logs/ | head -20` and confirm zero secrets in logs, then `curl -s https://your-site.com/api/health` and confirm a 200 with a JSON status.
- Observability, error tracking: open the Sentry or error dashboard and confirm errors from the last 7 days are triaged, with zero unresolved Critical errors.
- Legal, privacy pages: `curl -s -o /dev/null -w "%{http_code}\n" https://your-site.com/privacy https://your-site.com/terms` and confirm both return 200, then read them and confirm they name the data collected, the purpose, and the deletion flow.
- Legal, accessibility: `npx axe https://your-site.com --exit` or run the axe DevTools extension and confirm zero critical violations, then tab through the signup form with a keyboard only and confirm every field is reachable.
- Release, rollback: `git log --oneline -5` to confirm the last 5 commits are tagged or releasable, then run the rollback command in staging, such as `vercel rollback` or `git revert <sha> && npm run build`, and confirm the app returns to the previous version in under 5 minutes.

## Supply-chain scanning (Trivy, OSV-Scanner, SBOM)

- Scan dependencies in CI on every pull request, because the supply chain is now a top-3 risk: OWASP Top 10:2025 puts software supply chain failures at A03, and ASVS 5.0 (30 May 2025) is the current testable standard.
- Use Trivy or OSV-Scanner for vulnerability scanning plus an SBOM (CycloneDX) per release, and Dependabot or Renovate for automated update pull requests, because a pinned lockfile plus automated updates beats a manual audit nobody runs.
- Run Semgrep Community Edition or CodeQL for static analysis, because dependency scanning finds known vulnerabilities and SAST finds the bugs in your own code.
- Remember the Shai-Hulud lesson: in 2025 a worm spread through phished maintainer accounts and shipped with valid SLSA provenance via stolen CI tokens, so signed does not mean safe — verify the provenance and the build, scope OAuth tokens narrowly, and use short-lived credentials.
- Block the release when a critical vulnerability has no fix plan, because a known critical in production is a breach waiting for a scanner.

## Worked example: audit of a sample app

- Take a sample SaaS called NoteVault, meaning Next.js on Vercel with Supabase, Stripe, and a notes CRUD feature, and run the full audit with commands.
- Functional: the login, dashboard and checkout journeys complete by hand, but `curl -X POST /api/notes -d '{"title": ""}'` returns 201 instead of 400, which is a Medium finding, because empty notes pollute the database.
- Security: `gitleaks detect` finds 1 finding, a Stripe test key in `config.js`, which is High, and `grep -rln "getServerSession" src/app/api` shows 3 of 5 routes check auth, which is Critical, because 2 routes are open.
- Performance: `autocannon -c 100 -d 10` shows p95 latency 2,300 ms and 12 errors, which is High, and the slowest query is 4.1 seconds, which is the cause.
- Observability: `/api/health` returns 404, which is Medium, because there is no health endpoint to monitor.
- Legal: `/privacy` returns 200 but has no deletion flow, which is High under DPDP and GDPR.
- Result: 1 Critical, 3 High, 3 Medium, verdict Do Not Publish, with the blockers named as the 2 open API routes, the gitleaks finding, the 4.1-second query, and the missing deletion flow, and the re-check is the same commands run again after the fixes.

## Numbers that decide the verdict

- Functional: every core journey completes, every invalid input returns 400 with a clear message, and zero journeys end in a dead end or a raw stack trace.
- Security: zero secrets in code or history, every API route checks auth, zero critical or high `npm audit` findings, and all four security headers present.
- Performance: p95 latency under 500 ms at 100 users, zero errors under load, LCP under 2.5 seconds, INP under 200 ms, CLS under 0.1, and no query over 500 ms.
- Reliability: every external call has a timeout under 10 seconds, retries are bounded at 3 with backoff, backup restores are tested and row counts match, and rollback completes in under 5 minutes.
- Observability: zero secrets in logs, a health endpoint returning 200, zero unresolved Critical errors in the last 7 days, and alerts set for error rate above 1 percent and latency p95 above 1 second.
- Legal: privacy and terms pages return 200, a deletion flow exists and works, cookie consent blocks trackers until consent, and zero critical accessibility violations.
- Test coverage: at least 80 percent statement coverage on business logic, at least 1 test per public API route, and zero tests deleted to make a run pass.
- Verdict: Publish only when zero Critical and zero High findings remain, Do Not Publish when any Critical or High finding is open, and Needs Work when only Medium or Low findings remain.

## Pass/fail checklist

- [ ] Every core journey tested end to end by hand, with steps recorded
- [ ] Invalid, boundary and duplicate inputs tested, each failing cleanly with a 400
- [ ] Every API route checked for server-side auth, with the grep counts recorded
- [ ] Gitleaks scan clean, zero secrets in code, bundles or logs
- [ ] All four security headers present on the live site, verified with `curl -I`
- [ ] Zero high or critical `npm audit` findings
- [ ] Load test passed at 100 users, p95 under 500 ms, zero errors
- [ ] Lighthouse performance 90 or above, LCP under 2.5 s, INP under 200 ms, CLS under 0.1
- [ ] Every external call has a timeout, retries bounded at 3, backup restore tested
- [ ] Health endpoint returns 200, zero unresolved Critical errors in 7 days
- [ ] Privacy and terms live, deletion flow works, cookie consent blocks trackers
- [ ] Rollback tested in staging and completes in under 5 minutes
- [ ] Verdict given as Publish or Do Not Publish, with blockers listed by name

## Available connectors

- Use the GitHub connector for repo reads and pushes, the Vercel connector for web deployments, and the app's own dashboard and docs for database and staging checks when the user asks for them.
