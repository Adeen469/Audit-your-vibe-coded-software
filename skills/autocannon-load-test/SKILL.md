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

## Available connectors

- Use the Vercel connector for deployments and the GitHub connector for repo reads when the app lives on Vercel or GitHub.
