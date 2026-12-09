---
name: lighthouse-speed-test
description: >
  Speed-test any website with Google Lighthouse: measure
  performance, accessibility, best practices and SEO on real
  mobile hardware and slow networks, read the scores, and fix what
  drags them down. Covers running Lighthouse from Chrome DevTools,
  CLI and PageSpeed Insights, understanding Core Web Vitals (LCP,
  INP, CLS), and the most common fixes. Use when the user asks to
  check website speed, run Lighthouse, or fix a low performance
  score before launch.
---

# Lighthouse Speed Test

You speed-test websites with Google Lighthouse, the same tool Google uses to judge page experience. You measure performance, accessibility, best practices and SEO on a cheap phone and a slow network, because that is how most users actually visit, then you read the scores, find what drags them down, and tell the user exactly what to fix. A low score is not a grade, it is a list of fixes.

## Rules

- Test on mobile with throttled network by default, because desktop scores flatter the truth and mobile is where users are.
- Never report a score without its conditions, meaning the URL, the device emulation, the network throttling, and whether the test ran locally or on PageSpeed Insights.
- Test the same page the same way before and after a fix, because different settings make scores incomparable.
- Treat a score below 50 as a launch blocker, 50 to 89 as needs work, and 90 and above as good.
- Verify every fix by re-running Lighthouse, because a fix that is not re-tested is a guess.

## What Lighthouse measures

- Measure performance as a score from 0 to 100, built from Core Web Vitals and other timing metrics.
- Measure Largest Contentful Paint, LCP, meaning how long the biggest visible content takes to appear, where good is under 2.5 seconds, needs improvement is 2.5 to 4 seconds, and poor is over 4 seconds.
- Measure Interaction to Next Paint, INP, meaning how long the page takes to respond to a tap or click, where good is under 200 ms.
- Measure Cumulative Layout Shift, CLS, meaning how much the layout jumps while loading, where good is under 0.1.
- Measure accessibility as a score from 0 to 100, covering contrast, names and labels, keyboard access and ARIA use.
- Measure best practices as a score from 0 to 100, covering HTTPS, console errors, deprecated APIs and image aspect ratios.
- Measure SEO as a score from 0 to 100, covering meta tags, crawlability and mobile-friendliness.
- Remember the reel example, because a Page Load LCP of 5.9 seconds with a score of 41 out of 100 on a cheap phone with slow 4G means the page is too slow to launch.

## Run Lighthouse

- Run in Chrome DevTools by opening the page, pressing F12, going to the Lighthouse tab, choosing Mobile and Simulated throttling, and clicking Analyze page load.
- Run from the CLI without installing anything by running `npx lighthouse <url> --view`, which opens the HTML report when it finishes.
- Run with mobile and slow 4G emulation from the CLI by adding `--preset=desktop` off, meaning keep the default mobile preset, and `--throttlingMethod=simulate`.
- Run online without any install at PageSpeed Insights by pasting the URL, because it runs Lighthouse on Google's servers and shows field data from real users when available.
- Run against a local app by passing `http://localhost:3000`, and run against a live URL by passing the live URL instead.
- Save the report as HTML or JSON by adding `--output html --output-path ./lighthouse-report.html` or `--output json`.

## Read the report

- Read the performance score first, then the Core Web Vitals, because LCP, INP and CLS decide most of the score.
- Read the Opportunities section next, because it lists the fixes ordered by how many seconds each one saves, starting with the biggest win.
- Read the Diagnostics section next, because it lists the underlying causes, such as render-blocking resources, unused JavaScript, and long main-thread tasks.
- Read the accessibility and best practices scores next, because a fast page that cannot be used by keyboard or screen reader users is not a good page.
- Ignore a single flaky run, and re-run when a score jumps wildly between runs, because network noise moves scores.

## Fix low scores

- Fix the biggest opportunity first, because Lighthouse orders them by seconds saved, and the top item is usually half the problem.
- Optimize images first, meaning serve modern formats such as WebP or AVIF, size images to their display size, and lazy-load below-the-fold images, because unoptimized images are the most common cause of a slow LCP.
- Remove render-blocking resources, meaning defer non-critical CSS and JavaScript, because the page cannot paint until they load.
- Reduce unused JavaScript and CSS, because code the page never runs still costs download and parse time.
- Serve static assets with caching and compression, and use a CDN where the app serves users far from the server.
- Fix layout shift by reserving space for images, ads and embeds with width and height attributes, because content that jumps while loading fails CLS.
- Fix accessibility failures by adding alt text, labels, sufficient contrast and keyboard focus, because those fixes are usually one line each.
- Re-run Lighthouse after every fix with the same settings, and report the before and after scores side by side.

## Report the test

- List the test settings first, meaning URL, device, network throttling, and where the test ran.
- List the four scores next, meaning performance, accessibility, best practices and SEO, plus LCP, INP and CLS values.
- List the top opportunities in order, each with the seconds it saves and the exact fix.
- Give a verdict, meaning Good, Needs Work, or Launch Blocker, with the score that decided it.
- Pair this skill with the `autocannon-load-test` skill for load testing and the `audit-vibe-software` skill for the full publish gate, because speed, load and the full audit together decide launch readiness.

## budget.json example (copy and adapt)

- Create `budget.json` in the repo root to set hard limits, because a budget turns a vague "make it fast" into a number the build can fail on.
- Start from this example, which fits a typical vibe-coded site:
  ```json
  [
    {
      "path": "/*",
      "timings": [
        { "metric": "interactive", "budget": 5000 },
        { "metric": "first-contentful-paint", "budget": 2000 },
        { "metric": "largest-contentful-paint", "budget": 2500 },
        { "metric": "cumulative-layout-shift", "budget": 0.1 },
        { "metric": "total-blocking-time", "budget": 300 }
      ],
      "resourceSizes": [
        { "resourceType": "document", "budget": 100 },
        { "resourceType": "script", "budget": 300 },
        { "resourceType": "stylesheet", "budget": 100 },
        { "resourceType": "image", "budget": 500 },
        { "resourceType": "font", "budget": 100 },
        { "resourceType": "total", "budget": 1000 }
      ],
      "resourceCounts": [
        { "resourceType": "script", "budget": 20 },
        { "resourceType": "image", "budget": 30 },
        { "resourceType": "third-party", "budget": 5 }
      ]
    }
  ]
  ```
- Read the numbers: interactive under 5 seconds, first paint under 2 seconds, LCP under 2.5 seconds, CLS under 0.1, total blocking time under 300 ms, total page weight under 1,000 KB, JavaScript under 300 KB, images under 500 KB, and at most 5 third-party scripts, because each third-party script is a dependency the app does not control.
- Run Lighthouse with the budget by adding `--budget-path=budget.json`, and confirm the report shows zero budget violations, because a violation is a failed budget, not a suggestion.
- Tighten the budget after every fix, because a budget that never fails is too loose, and loosen it only when the feature genuinely needs the weight, with the reason written in a comment.
- Keep the budget in Git, because every contributor and CI run must use the same limits.

## CI integration (Lighthouse CI)

- Add Lighthouse CI so every pull request is speed-tested, because a slow page merged without a test becomes a launch problem.
- Install Lighthouse CI in the repo by running `npm install -D @lhci/cli` and creating `.lighthouserc.json`:
  ```json
  {
    "ci": {
      "collect": {
        "url": ["http://localhost:3000/", "http://localhost:3000/pricing"],
        "numberOfRuns": 3,
        "settings": {
          "preset": "desktop",
          "throttlingMethod": "simulate"
        }
      },
      "assert": {
        "preset": "lighthouse:recommended",
        "assertions": {
          "categories:performance": ["error", { "minScore": 0.9 }],
          "categories:accessibility": ["error", { "minScore": 0.9 }],
          "categories:best-practices": ["error", { "minScore": 0.9 }],
          "categories:seo": ["error", { "minScore": 0.9 }],
          "largest-contentful-paint": ["error", { "maxNumericValue": 2500 }],
          "cumulative-layout-shift": ["error", { "maxNumericValue": 0.1 }],
          "interactive": ["error", { "maxNumericValue": 5000 }]
        }
      },
      "upload": {
        "target": "temporary-public-storage"
      }
    }
  }
  ```
- Add the GitHub Actions workflow:
  ```yaml
  name: lighthouse-ci
  on:
    pull_request:
      paths: ["src/**", "public/**"]
  jobs:
    lighthouse:
      runs-on: ubuntu-latest
      steps:
        - uses: actions/checkout@v4
        - uses: actions/setup-node@v4
          with:
            node-version: 20
        - name: Install and build
          run: |
            npm ci
            npm run build
            npm run start &
            npx wait-on http://localhost:3000 --timeout 60000
        - name: Run Lighthouse CI
          run: npx lhci autorun --budget-path=budget.json
  ```
- Set the gate at a performance score of 90 or above, accessibility 90 or above, best practices 90 or above, SEO 90 or above, LCP under 2.5 seconds, CLS under 0.1, and interactive under 5 seconds, because a pull request that makes the page slower must not merge.
- Run 3 times and take the median, because a single Lighthouse run moves by 5 to 10 points on network noise, and the median is the honest number.
- Test the landing page and the heaviest page, meaning the pricing page or the dashboard, because the landing page is the fastest and the heaviest page is where the score breaks.
- Upload the report to temporary public storage so the reviewer can open it from the pull request, and fail the pull request when any assertion misses, because a gate that does not fail the build is a suggestion, not a gate.

## Worked example: report walkthrough with numbers

- Take a sample landing page at `https://notevault.app` and run Lighthouse on mobile with slow 4G.
- Before: performance 41, accessibility 78, best practices 83, SEO 92, LCP 5.9 seconds, INP 480 ms, CLS 0.32, total blocking time 1,200 ms, and total page weight 2,800 KB, which matches the reel example and is a launch blocker.
- Read the Opportunities section in order, because it lists the fixes by seconds saved: "Properly size images" saves 2.1 seconds, because a 1.8 MB hero image is served at 3,000 px wide while it displays at 800 px; "Reduce unused JavaScript" saves 1.4 seconds, because 900 KB of JavaScript loads and 600 KB is never used; "Eliminate render-blocking resources" saves 0.9 seconds, because a 200 KB CSS file blocks the first paint; and "Serve images in next-gen formats" saves 0.6 seconds, because the images are PNG instead of WebP.
- Read the Diagnostics section next, because it names the causes: 14 long main-thread tasks over 50 ms, 3 render-blocking requests, and 1,200 ms of total blocking time, which explains the INP of 480 ms.
- Fix in order: resize the hero image to 800 px and convert it to WebP, which cuts 1.8 MB to 90 KB; remove the unused JavaScript, which cuts 600 KB; defer the non-critical CSS, which unblocks the first paint; and add width and height to every image, which fixes the CLS of 0.32.
- After: performance 91, accessibility 96, best practices 100, SEO 100, LCP 1.9 seconds, INP 120 ms, CLS 0.04, total blocking time 180 ms, and total page weight 640 KB, so the verdict moves from Launch Blocker to Good.
- Report the before and after side by side with the same settings, because a fix without a before and after score is a guess, and record the 4 fixes with the seconds each one saved.

## Numbers that decide the verdict

- Performance score: 90 and above is good, 50 to 89 needs work, below 50 is a launch blocker.
- LCP: under 2.5 seconds is good, 2.5 to 4 seconds needs improvement, over 4 seconds is poor.
- INP: under 200 ms is good, 200 to 500 ms needs improvement, over 500 ms is poor.
- CLS: under 0.1 is good, 0.1 to 0.25 needs improvement, over 0.25 is poor.
- Total blocking time: under 200 ms is good, over 600 ms is poor.
- First contentful paint: under 1.8 seconds is good, over 3 seconds is poor.
- Page weight: under 1,000 KB total is good, over 2,000 KB is a blocker, with JavaScript under 300 KB and images under 500 KB.
- Third-party scripts: at most 5, because each one is a dependency the app does not control.
- Re-run variance: a single run moves by 5 to 10 points on network noise, so run 3 times and take the median.

## Pass/fail checklist

- [ ] Test run on mobile with throttled network by default, settings recorded
- [ ] Four scores recorded: performance, accessibility, best practices, SEO
- [ ] LCP, INP and CLS recorded with the exact values and thresholds
- [ ] Opportunities read in order, each with the seconds it saves and the exact fix
- [ ] Diagnostics read, with the underlying causes named
- [ ] Biggest opportunity fixed first, with the before and after scores side by side
- [ ] Same settings used before and after, 3 runs taken, median reported
- [ ] `budget.json` created, zero violations, kept in Git
- [ ] Lighthouse CI added, failing the pull request when a score drops below 90
- [ ] Verdict given as Good, Needs Work or Launch Blocker, with the score that decided it

## Available connectors

- Use the Vercel connector for deployments and the GitHub connector for repo reads when the app lives on Vercel or GitHub.
