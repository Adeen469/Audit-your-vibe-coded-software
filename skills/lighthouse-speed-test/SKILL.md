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

## Available connectors

- Use the Vercel connector for deployments and the GitHub connector for repo reads when the app lives on Vercel or GitHub.
