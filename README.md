# Common mistakes when building on the web

- 🚩 Problems I see too often, and how to avoid them
- 💡 Tools and ideas you could try today

---

## Organise the basics

### 🔑 Who owns the codebase?

- **Business owner?** Make sure you have access to git
- **Freelancer?** Make sure you handover properly, to avoid being a bottleneck

### 👥 Who is the team Owner?

- Avoid a bus count of 1
- Consider a backup account or shared email

### 💳 Who is paying?

- Backup payment methods are ideal

---

## Timing is everything

### 🗓️ Big event coming up?

- Give yourself breathing room. Deploy and test early
- Consider feature flags
- DNS can take a while. Panic refreshing isn't fun

---

## Keep it simple

### 🍺 Does this make our beer taste better?

- More customisation, more responsibility

### ✈️ Are we cargo culting?

- Agile, microservices, fancy devops pipelines, legacy requirements
- Maybe we've forgotten the `why` behind the ritual

---

## Expensive code

### 🏠 High bandwidth or invocations on initial `/` load

- Reduce above-the-fold assets, cautiously load videos
- Avoid lazy loading hero, it tanks FCP

### 🐋 Big functions that do too much, especially `[[...slug]]`

- Split or refactor as needed
- Shorten `maxDuration` to fail faster
- Cache duplicate API calls, maybe with AI Gateway

### 🚪 Middleware everywhere

- Strict matcher rules, to only invoke when necessary

![Example matcher rule for proxy.ts](public/matcher-rule.png)

### 🌏 Long roundtrips

- Consolidate compute and data regions
- Limit network layers

![Regional network topology showing long vs short roundtrips](public/region-bounce.avif)

### 🥸 Image Optimisation with unique tokens

- Use clean image URLs without params or disable optimisation

### 🙈 Unauthenticated UGC

- Avoid file uploads without basic KYC

---

## Avoiding uncomfortable conversations

- The XY Problem
- Do we actually need another analytics script?
  - Maybe marketing needs access to existing dashboards
- Do we actually need a custom network architecture?
  - Maybe these are old requirements from a legacy platform

---

## Driving blind

### 💸 Spend Management

- Customise your usage thresholds

![Spend management UI](public/spend-management.png)

### 🔔 Notifications don't have to be emails

- Slack, webhooks, mobile, whatever works for you

![Alerts and firehose slack channels](public/alerts.png)

### 👀 Check Edge Requests sometimes

- Users consuming the most, might be spending the least
- WAF can help

![Edge requests metrics per path](public/edge-requests.png)

### 🦾 Performance and accessibility

- Continuous benchmarks, not just an annual audit

![Lighthouse CI GitHub repo](public/lighthouse-ci.png)
![Speed Insights UI](public/speed-insights.png)

---

## Things worth trying

### 🌊 Fluid Compute

![Traditional serverless scaling](public/fluid-serverless-light-desktop.svg)
![Fluid CPU scaling](public/fluid-cpu-light-desktop.svg)

### 🏷️ Skew Protection

![Skew protection threshold UI](public/skew-threshold.png)

### 🐌 Rolling Releases

![Rolling releases UI](public/rolling.png)

### ⚡Enhanced Builds Machines

![Enhanced build machines activation UI](public/enhanced-machine.png)

Maybe with `VERCEL_BUILD_SYSTEM_REPORT=1` environment variable

### Tooling:

- 🔍 `@next/bundle-analyzer`
- 🛠️ Vercel Toolbar browser extension
- 🤖 PR review Agent
- 🤖 Talk to your codebase
  - Claude Code, Cursor, Codex, Aider, etc
  - Try with Vercel MCP and v0 API

---

# Have fun! 😊

✅ [vercel.com/docs/production-checklist](https://vercel.com/docs/production-checklist)
