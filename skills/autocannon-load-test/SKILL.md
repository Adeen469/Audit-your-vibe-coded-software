---
name: autocannon-load-test
description: >
  Load-test any website or API with Autocannon before launch:
  simulate real users, measure latency, throughput and errors, and
  find the breaking point. Covers installation with npx, running
  tests against local and live URLs, reading results (latency
  percentiles, requests per second, errors, timeouts), and fixing
  slow endpoints. Use when the user asks to load-test an app, check
  if it handles 100 users, or run a pre-launch performance check.
---

# Autocannon Load Test

You load-test websites and APIs with Autocannon before launch, because an app that works for one user can fall over for one hundred. You simulate real traffic, measure latency, throughput and errors, find the breaking point, and tell the user exactly what to fix. You never run a load test against a live production site without the user's explicit permission, because a load test can become an outage.

## Rules

- Test staging or local first, and test production only with the user's explicit permission and at off-peak hours.
- Never run a destructive load test against a third-party API or a site the user does not own.
- Never report a single number without its context, meaning the URL, the connections, the duration, and whether the test ran locally or over the network.
- Treat latency percentiles as the truth, not the average, because an average hides the slow requests users actually feel.
- Verify every fix by re-running the same test with the same settings, because a fix that is not re-tested is a guess.

## What Autocannon measures

- Measure latency, meaning how long each request takes, reported as average and as percentiles, p50, p90, p95 and p99.
- Measure throughput, meaning requests per second the server actually served.
- Measure errors and timeouts, meaning how many requests failed, timed out, or returned 4xx and 5xx status codes.
- Measure behavior under concurrency, meaning how latency and errors change as simultaneous users rise from 10 to 100 to 1,000.
- Remember the reel example, because a test with 100 users for 10 seconds showing an average latency of 1,860 ms means the app is slow at 100 users, and that is a launch blocker, not a detail.

## Install and run

- Run without installing anything by using `npx autocannon <url>`, because npx fetches the tool on demand.
- Install globally when the user runs it often by running `npm install -g autocannon`.
- Run a basic test against a local app by running `npx autocannon http://localhost:3000`, and against a live URL by passing the live URL instead.
- Simulate 100 users for 10 seconds by running `npx autocannon -c 100 -d 10 <url>`, where `-c` sets connections and `-d` sets duration in seconds.
- Test a specific route or API endpoint by passing its full URL, and test with a request body or headers by passing a JSON request file with `--input`.
- Save the results as JSON for the report by adding `--json`.

## Read the results

- Read average latency first, and flag anything above 500 ms on a simple page as slow, and anything above 2,000 ms as a blocker.
- Read the p95 and p99 latency next, because the slowest 5 percent of requests decide the user experience, and a p99 of several seconds means some users wait forever.
- Read requests per second next, and compare it with the expected traffic, because a server doing 20 requests per second cannot serve 100 simultaneous users.
- Read errors and timeouts next, because any error rate above zero on a healthy endpoint means something is failing under load, and timeouts mean the server stopped answering.
- Read 4xx and 5xx counts separately, because 4xx errors usually mean bad requests from the test, while 5xx errors mean the server is breaking.

## Fix slow results

- Fix slow database queries first, because N+1 lookups and missing indexes are the most common cause of high latency under load.
- Add caching for repeated reads, meaning page caches, API response caches and database query caches, because a cached response costs almost nothing.
- Add rate limiting and connection limits, because an unprotected endpoint lets one abusive client starve everyone else.
- Check the server resources, meaning CPU, memory and connection pool size, because a pool of 10 database connections cannot serve 100 simultaneous users.
- Split heavy work into background jobs and queues, because a request that waits for an AI call or an email will always be slow.
- Re-run the same test after every fix with the same connections and duration, and report the before and after numbers side by side.

## Report the test

- List the test settings first, meaning URL, connections, duration, and where the test ran from.
- List the results next, meaning average, p50, p90, p95 and p99 latency, requests per second, errors, timeouts and status code counts.
- Give a verdict, meaning Pass, Slow, or Fails Under Load, with the exact threshold it missed.
- List the fixes in priority order, starting with the one that removes the most latency.
- Pair this skill with the `lighthouse-speed-test` skill for page speed and the `audit-vibe-software` skill for the full publish gate, because load, speed and the full audit together decide launch readiness.

## Sample output, line by line

- Run `npx autocannon -c 100 -d 10 https://staging.your-site.com` and read the output below, because each line answers a different question.
- Sample output from a slow app, with the reading after each line:
  ```
  Running 10s test @ https://staging.your-site.com
  100 connections

  ┌─────────┬──────┬──────┬───────┬───────┬────────┬─────────┬───────┐
  │ Stat    │ 2.5% │ 50%  │ 97.5% │ 99%   │ Avg    │ Stdev   │ Max   │
  ├─────────┼──────┼──────┼───────┼───────┼────────┼─────────┼───────┤
  │ Latency │ 12ms │ 240ms│ 2100ms│ 3800ms│ 1860ms │ 900ms   │ 5200ms│
  └─────────┴──────┴──────┴───────┴───────┴────────┴─────────┴───────┘
  ┌───────────┬─────────┐
  │ Stat      │ 1%      │
  ├───────────┼─────────┤
  │ Req/Sec   │ 52      │
  ├───────────┼─────────┤
  │ Bytes/Sec │ 310 kB  │
  └───────────┴─────────┘

  Req/Bytes counts sampled once per second.
  # of requests: 520
  # of errors: 12
  # of timeouts: 8
  ```
- Read the 50 percent line first, meaning the median request took 240 ms, which is acceptable, because half the users waited under a quarter of a second.
- Read the 97.5 percent line next, meaning 2.5 percent of requests took over 2,100 ms, which is the real problem, because the slowest users waited over 2 seconds.
- Read the 99 percent line next, meaning 1 percent of requests took over 3,800 ms, which is a launch blocker, because 1 in 100 users waited almost 4 seconds.
- Read the average next, meaning 1,860 ms, which matches the reel example, and flag it as slow, because the average is above the 500 ms threshold for a simple page.
- Read the max next, meaning 5,200 ms, which is the worst single request, and investigate it, because a 5-second request usually means a database timeout or a cold start.
- Read requests per second next, meaning 52, which is too low for 100 connections, because a healthy server should serve at least 100 requests per second at 100 connections, and 52 means the server is the bottleneck.
- Read errors next, meaning 12 errors out of 520 requests, which is a 2.3 percent error rate, and flag it as a failure, because any error rate above zero on a healthy endpoint means something is breaking under load.
- Read timeouts next, meaning 8 timeouts, which is a failure, because a timeout means the server stopped answering, and 8 out of 520 means 1.5 percent of users got nothing.
- Verdict for this output: Fails Under Load, because the average is 1,860 ms, p99 is 3,800 ms, and there are 12 errors plus 8 timeouts, and the fix starts with the slowest database query.
- Compare with a passing output, meaning average under 200 ms, p95 under 500 ms, p99 under 1,000 ms, zero errors, zero timeouts, and requests per second at least equal to the connection count.

## Ramp test ladder

- Run the ladder instead of a single test, because a single test at 100 users hides where the app starts breaking.
- Run 10 connections for 10 seconds, then 50, then 100, then 250, then 500, then 1,000, and record the average, p95, p99, requests per second, errors and timeouts at each step:
  ```bash
  for c in 10 50 100 250 500 1000; do
    echo "=== $c connections ==="
    npx autocannon -c $c -d 10 --json https://staging.your-site.com
  done
  ```
- Read the ladder for the breaking point, meaning the connection count where p95 crosses 500 ms or errors appear, because that count is the app's real capacity.
- A healthy ladder looks like 10 connections at 80 ms average, 50 at 120 ms, 100 at 200 ms, 250 at 350 ms, 500 at 600 ms, and 1,000 at 1,200 ms with zero errors, which means the app degrades gracefully.
- A broken ladder looks like 10 at 90 ms, 50 at 400 ms, 100 at 1,860 ms with 12 errors, and 250 at 5,000 ms with 40 percent errors, which means the app breaks at 100 users and the breaking point is between 50 and 100.
- Fix the breaking point, not the top of the ladder, because the first step that fails is the bottleneck, and fixing it moves the whole ladder up.

## CI integration (GitHub Actions)

- Add this workflow so every pull request is load-tested against staging, because a slow endpoint merged without a test becomes a launch problem:
  ```yaml
  name: load-test
  on:
    pull_request:
      paths: ["src/app/api/**", "src/lib/**"]
  jobs:
    autocannon:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v4
        - uses: actions/setup-node@v4
          with:
            node-version: 20
        - name: Start staging app
          run: |
            npm ci
            npm run build
            npm run start &
            npx wait-on http://localhost:3000 --timeout 60000
        - name: Load test 100 users, 10 seconds
          run: npx autocannon -c 100 -d 10 --json http://localhost:3000 > load-test.json
        - name: Check thresholds
          run: |
            node scripts/check-load-test.js load-test.json \
              --max-avg 500 --max-p95 800 --max-p99 1500 --max-errors 0
  ```
- Set the gate at average under 500 ms, p95 under 800 ms, p99 under 1,500 ms, and zero errors, because a pull request that makes the app slower must not merge.
- Write `scripts/check-load-test.js` to read the JSON output, compare each number with the threshold, and exit 1 when any threshold is missed, because a gate that does not fail the build is a suggestion, not a gate.
- Upload `load-test.json` as a CI artifact so the reviewer can read the percentiles, and run the test against staging, not production, because a load test against production can become an outage.
- Run the test only when API or library code changes, because a docs-only change does not need a load test, and the `paths` filter above does that.
- Keep the test under 60 seconds in CI, because a 10-second test plus a 30-second build fits in a normal pull request check, and a 5-minute test gets skipped.

## Worked example: test, fix, re-test

- Take a sample API at `https://staging.notevault.app/api/notes` and run the ladder.
- Before: 10 connections at 90 ms average, 50 at 420 ms, 100 at 1,860 ms with 12 errors and 8 timeouts, so the breaking point is between 50 and 100 users, and the verdict is Fails Under Load.
- Diagnosis: the slowest query is a notes list query taking 4.1 seconds, because it has no index on `user_id` and it fetches every column including a 2 MB attachment blob.
- Fix: add an index on `user_id`, select only the columns the list needs, and cache the list for 60 seconds per user, which takes 1 hour of work.
- After: 10 connections at 70 ms, 50 at 110 ms, 100 at 180 ms with zero errors, 250 at 320 ms, 500 at 580 ms, so the breaking point moved from 100 users to beyond 500 users, and the verdict is Pass.
- Report the before and after side by side, with the same connections and duration, because a fix without a before and after number is a guess.

## Numbers that decide the verdict

- Average latency: under 200 ms is good, 200 to 500 ms is acceptable, over 500 ms is slow, over 2,000 ms is a blocker.
- p95 latency: under 500 ms is good, 500 to 1,000 ms needs work, over 1,000 ms is a blocker.
- p99 latency: under 1,000 ms is good, over 2,000 ms is a blocker, because the slowest 1 percent of users decide the reputation.
- Requests per second: at least equal to the connection count on a healthy server, meaning 100 connections should serve at least 100 requests per second.
- Errors: zero on a healthy endpoint, because any error rate above zero means something is failing under load.
- Timeouts: zero, because a timeout means the server stopped answering.
- Database pool: at least 20 connections for 100 simultaneous users, because a pool of 10 cannot serve 100 users.
- Test duration: 10 seconds for a quick check, 30 seconds for a serious check, and 60 seconds when the app warms up slowly.

## Pass/fail checklist

- [ ] Test run on staging or local first, production only with explicit permission at off-peak hours
- [ ] Ladder run at 10, 50, 100, 250, 500 and 1,000 connections, breaking point recorded
- [ ] Average, p50, p90, p95 and p99 latency recorded with the test settings
- [ ] Requests per second compared with the expected traffic
- [ ] Errors and timeouts counted separately, zero on a healthy endpoint
- [ ] Slowest query found and fixed, with the before and after numbers side by side
- [ ] Same test re-run after every fix with the same connections and duration
- [ ] CI workflow added, failing the pull request when a threshold is missed
- [ ] Verdict given as Pass, Slow or Fails Under Load, with the exact threshold it missed

## Available connectors

- Use the Vercel connector for deployments and the GitHub connector for repo reads when the app lives on Vercel or GitHub.
