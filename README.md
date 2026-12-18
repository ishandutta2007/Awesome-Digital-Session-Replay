<p align="center">
  <img src="assets/banner.svg" alt="Awesome Digital Session Replay â€” Curated SaaS & Open-Source DOM Recording, Playback & UX Diagnostics" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/ishandutta2007/Awssome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007/Awesome-Digital-Session-Replay/stargazers"><img src="https://img.shields.io/github/stars/ishandutta2007/Awesome-Digital-Session-Replay?style=flat-square&color=gold" alt="GitHub_Stars" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# ðŸŽ¬ Awesome Digital Session Replay

## ðŸš€ Top Digital Session Replay Ecosystem: SaaS Platforms & Open-Source DOM Recording Tools

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  

*Focused on DOM Recording & Playback, User Journey Diagnostics, Console & Network Waterfall Inspection, Privacy PII Masking & Frustration Signal Detection*  

**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Digital Session Replay**. These tools reconstruct real user interactions across web and mobile applicationsâ€”capturing DOM mutations, mouse movements, scrolls, taps, network request payloads, console logs, state store diffs, and frustration signals (rage clicks, dead clicks, error clicks) with strict privacy redaction to accelerate bug reproduction and UX optimization.

**Examples** include Microsoft Clarity, Dynatrace Session Replay, Contentsquare, Hotjar, Sentry Replay, FullStory, PostHog, LogRocket, Quantum Metric, and Glassbox.

**Open-source emphasis**: This section is heavily expanded with major active projects for self-hosting, DOM serialization engines, privacy-first session replay suites, DevTools-integrated bug recorders, and mobile/web replay SDKs â€” ideal for frontend engineers, UX researchers, SREs, and privacy-conscious product teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## ðŸ“‘ Table of Contents

- [ðŸ“Š Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [â˜ï¸ SaaS/Hosted Platforms](#ï¸-saashosted-platforms)
- [ðŸ› ï¸ Open-Source GitHub Projects](#ï¸-open-source-github-projects)
- [â­ Star History](#-star-history)
- [ðŸ’– Support](#-support)
- [ðŸ¤ How to Contribute](#-how-to-contribute)
- [âš–ï¸ Disclaimer](#ï¸-disclaimer)



## ðŸ“Š Sector Overview & Market Dynamics

The global **digital session replay software market** is estimated at **$340Mâ€“$460M** for standalone session replay tools (and **$1.4B+** when including broader digital experience intelligence suites) in 2025â€“2026, growing at a **12.5%â€“14% CAGR**. The sector is **moderately to highly fragmented**â€”rather than a winner-take-all monopoly, it is split across free high-scale disruptors (Microsoft Clarity), developer-focused PLG platforms (PostHog, Sentry, LogRocket), SMB UX suites (Hotjar), and enterprise experience platforms (Dynatrace, Contentsquare, FullStory, Quantum Metric, Glassbox).

## â˜ï¸ SaaS/Hosted Platforms

| Platform | Description | Starting Price | Free Tier / Trial Limits | Company Size (Valuation / Revenue) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Clarity](https://microsoft.com)** | Free, high-scale behavioral analytics and session recording service offering instant DOM playback, heatmaps, dead-click/rage-click insights, and Google Analytics integration. | **$0/month** (100% free; no paid tiers) | **Free forever:** up to **100,000 sessions/project/day**, **unlimited** projects/team members/heatmaps, and **90-day data retention**. | **Microsoft Corp** (~$3T+ market cap; free product) |
| **[Dynatrace Session Replay](https://dynatrace.com)** | Enterprise 4K-fidelity session replay solution integrated into Dynatrace DEM that links visual user playback directly to backend distributed traces, code-level errors, and AI root-cause diagnostics. | **$0.0045 per session replay** (~$4.50 per 1,000 sessions) | **15-day free trial** with full platform access (no permanent free tier; standard trial usage limits apply). | **~$13.9B market cap** ($2.02B FY26 revenue; NYSE: DT) |
| **[Contentsquare](https://contentsquare.com)** | Enterprise digital experience analytics platform pairing visual session replay with zone-based revenue heatmaps, journey analysis, and automated struggle scoring. | **$39â€“$40+/month** billed annually ($49/month monthly; Growth plan) | **Free forever:** up to **200,000 monthly sessions**, **~10,000 session replays/month**, **1 project**, unlimited users, and **1-month data retention** (plus 14â€“15 day Growth trial). | **~$5.6B valuation** (~$350Mâ€“$550M est. ARR) |
| **[Hotjar (by Contentsquare)](https://hotjar.com)** | Popular user behavior insights tool providing intuitive session recordings, click/scroll heatmaps, rage-click filters, and contextual user feedback widgets. | **$39/month** billed annually ($49/month monthly; Growth plan starting at 7,000 sessions/month) | **Free forever:** up to **200,000 monthly sessions** tracked, **10,000 session replays/month** (5% cap), **100 survey responses/month**, and **1-month data retention**. | **Acquired by Contentsquare** (~$5.6B parent valuation; ~$40M ARR at acquisition) |
| **[Sentry Session Replay](https://sentry.io)** | Developer-centric replay tool embedded inside Sentry that records video-like DOM reproductions of errors and performance bottlenecks alongside network waterfalls and breadcrumbs. | **$26/month** billed annually ($29/month monthly; Team plan + $0.00375 per extra replay) | **Free forever (Developer plan):** **50 session replays/month**, **5,000 errors/month**, and **1 user** (hard cap, no overages). | **~$3B valuation** (~$120Mâ€“$130M+ ARR) |
| **[FullStory](https://fullstory.com)** | Behavioral data and digital experience platform featuring high-accuracy DOM session replay, omni-search across user actions, frustration signal alerts, and conversion funnel analysis. | **Custom quote** (Business/Advanced/Enterprise tiers based on session volume) | **Free forever:** up to **30,000 sessions/month**, **10 users**, **5,000 server-side events/month**, and **1-year data retention**. | **~$1.8B valuation** (~$95Mâ€“$140M est. ARR) |
| **[PostHog Session Replay](https://posthog.com)** | Cloud-hosted and open-core product analytics suite uniting session recordings with console logs, network performance timing, feature flags, and event funnels. | **$0.0050 per web recording** (5kâ€“15k/mo) / **$0.0100 per mobile recording** (2.5kâ€“15k/mo) | **Free forever:** **5,000 web recordings/month** and **2,500 mobile recordings/month** ($0 base fee). | **~$1.4B valuation** (~$50Mâ€“$108M est. ARR) |
| **[LogRocket](https://logrocket.com)** | Developer-focused session replay and frontend monitoring platform combining pixel-perfect video playback with network request/response logs, Redux/Vuex state diffs, and JS stack traces. | **$83/month** (Core plan, billed annually for 10,000 sessions/month) | **Free forever:** **1,000 recorded sessions/month** and **1-month data retention** (plus 14-day free trial on paid tiers). | **~$1.1Bâ€“$1.6B est. valuation** (~$100Mâ€“$115M est. ARR) |
| **[Quantum Metric](https://quantummetric.com)** | Continuous product design platform connecting session replay directly to real-time revenue impact, API failures, and mobile/web UX friction metrics. | **~$25,000/year** (estimated enterprise base pricing) | **30-day evaluation trial** (sales-gated PoC) restricted to **1 digital property**; no permanent free tier. | **~$1.1Bâ€“$1.6B est. valuation** (~$100M+ ARR) |
| **[Glassbox](https://glassbox.com)** | Enterprise session replay and customer experience intelligence suite capturing web and native mobile app gestures, struggle patterns, and compliance-ready audit trails. | **~$200,000+/year** (median enterprise ACV; entry packages ~2Mâ€“3M sessions/month) | **Sales-gated PoC trial only** after demo (no self-serve free trial or permanent free tier). | **~$330M valuation** (~$57Mâ€“$60M ARR) |



## ðŸ› ï¸ Open-Source GitHub Projects

- **[Playwright Trace Viewer](https://github.com/microsoft/playwright)** [![GitHub Repo stars](https://img.shields.io/github/stars/microsoft/playwright?style=social&color=white)](https://github.com/microsoft/playwright/stargazers) â€” Open-source interactive time-travel debugger and session trace player capturing DOM snapshots, network requests, console logs, and action timelines for automated browser runs.
- **[OBS Studio](https://github.com/obsproject/obs-studio)** [![GitHub Repo stars](https://img.shields.io/github/stars/obsproject/obs-studio?style=social&color=white)](https://github.com/obsproject/obs-studio/stargazers) â€” Industry-standard open-source recording and streaming suite frequently used in desktop/mobile UX usability labs for capturing synchronized multi-camera and screen sessions.
- **[Cypress Time-Travel Debugger](https://github.com/cypress-io/cypress)** [![GitHub Repo stars](https://img.shields.io/github/stars/cypress-io/cypress?style=social&color=white)](https://github.com/cypress-io/cypress/stargazers) â€” Open-source frontend testing framework featuring interactive DOM snapshot playback at every step of a user journey alongside network stubbing and console inspection.
- **[Mitmproxy](https://github.com/mitmproxy/mitmproxy)** [![GitHub Repo stars](https://img.shields.io/github/stars/mitmproxy/mitmproxy?style=social&color=white)](https://github.com/mitmproxy/mitmproxy/stargazers) â€” Interactive open-source HTTP/HTTPS intercepting proxy capable of recording, inspecting, and replaying full API and browser network traffic sessions in real time.
- **[Sentry (Self-Hosted)](https://github.com/getsentry/sentry)** [![GitHub Repo stars](https://img.shields.io/github/stars/getsentry/sentry?style=social&color=white)](https://github.com/getsentry/sentry/stargazers) â€” Developer-first error tracking and performance monitoring platform with built-in DOM session replay, network waterfalls, and breadcrumbs.
- **[PostHog (Self-Hosted Open-Source Stack)](https://github.com/PostHog/posthog)** [![GitHub Repo stars](https://img.shields.io/github/stars/PostHog/posthog?style=social&color=white)](https://github.com/PostHog/posthog/stargazers) â€” All-in-one open-source product and UX platform offering self-hosted session replay, network payload inspection, console log capture, heatmaps, and A/B experimentation.
- **[Umami](https://github.com/umami-software/umami)** [![GitHub Repo stars](https://img.shields.io/github/stars/umami-software/umami?style=social&color=white)](https://github.com/umami-software/umami/stargazers) â€” Lightweight, privacy-first open-source web analytics platform offering real-time user journey funnels and custom interaction events.
- **[Matomo](https://github.com/matomo-org/matomo)** [![GitHub Repo stars](https://img.shields.io/github/stars/matomo-org/matomo?style=social&color=white)](https://github.com/matomo-org/matomo/stargazers) â€” Leading self-hosted, privacy-compliant open-source web analytics platform extensible with session recording and heatmap tracking under full organizational data ownership.
- **[rrweb (Record and Replay the Web)](https://github.com/rrweb-io/rrweb)** [![GitHub Repo stars](https://img.shields.io/github/stars/rrweb-io/rrweb?style=social&color=white)](https://github.com/rrweb-io/rrweb/stargazers) â€” Foundational open-source JavaScript library for serializing DOM snapshots and incremental mutations into lightweight event streams for high-fidelity browser playback.
- **[Kap](https://github.com/wulkano/kap)** [![GitHub Repo stars](https://img.shields.io/github/stars/wulkano/kap?style=social&color=white)](https://github.com/wulkano/kap/stargazers) â€” Extensible open-source screen recorder built with web technology for macOS featuring plugin exports, trimming, and instant bug-reproduction sharing.
- **[Screenity](https://github.com/alyssaxuu/screenity)** [![GitHub Repo stars](https://img.shields.io/github/stars/alyssaxuu/screenity?style=social&color=white)](https://github.com/alyssaxuu/screenity/stargazers) â€” Open-source browser screen, camera, and annotation recording extension enabling QA engineers and users to capture interactive bug reports locally without cloud lock-in.
- **[Redux DevTools](https://github.com/reduxjs/redux-devtools)** [![GitHub Repo stars](https://img.shields.io/github/stars/reduxjs/redux-devtools?style=social&color=white)](https://github.com/reduxjs/redux-devtools/stargazers) â€” Essential open-source state time-travel debugging extension allowing developers to export, import, and replay exact application state action sequences.
- **[OpenReplay](https://github.com/openreplay/openreplay)** [![GitHub Repo stars](https://img.shields.io/github/stars/openreplay/openreplay?style=social&color=white)](https://github.com/openreplay/openreplay/stargazers) â€” Flagship self-hosted, open-source session replay and developer debugging suite featuring DOM playback, DevTools network/console/state inspection, co-browsing, and granular PII masking.
- **[Highlight.io](https://github.com/highlight/highlight)** [![GitHub Repo stars](https://img.shields.io/github/stars/highlight/highlight?style=social&color=white)](https://github.com/highlight/highlight/stargazers) â€” Open-source fullstack monitoring platform combining session replay, error monitoring, logging, and distributed tracing.
- **[Web-Vitals (`GoogleChrome/web-vitals`)](https://github.com/GoogleChrome/web-vitals)** [![GitHub Repo stars](https://img.shields.io/github/stars/GoogleChrome/web-vitals?style=social&color=white)](https://github.com/GoogleChrome/web-vitals/stargazers) â€” Official open-source library for capturing Core Web Vitals (INP, LCP, CLS) and Long Animation Frames (LoAF) to overlay real responsiveness metrics onto session replay timelines.
- **[Countly (Community Edition)](https://github.com/Countly/countly-server)** [![GitHub Repo stars](https://img.shields.io/github/stars/Countly/countly-server?style=social&color=white)](https://github.com/Countly/countly-server/stargazers) â€” Open-source web, mobile, and desktop analytics platform offering user journey flows, crash traces, custom event timelines, and privacy-by-design controls.
- **[OpenTelemetry Browser SDK (`opentelemetry-js`)](https://github.com/open-telemetry/opentelemetry-js)** [![GitHub Repo stars](https://img.shields.io/github/stars/open-telemetry/opentelemetry-js?style=social&color=white)](https://github.com/open-telemetry/opentelemetry-js/stargazers) â€” Vendor-neutral open-source instrumentation connecting frontend user clicks and route transitions directly to backend microservice traces.
- **[Timecat](https://github.com/oct16/TimeCat)** [![GitHub Repo stars](https://img.shields.io/github/stars/oct16/TimeCat?style=social&color=white)](https://github.com/oct16/TimeCat/stargazers) â€” Fast, open-source web page recording and replay engine written in TypeScript using virtual DOM snapshotting, audio/canvas capture, and high-ratio binary compression.
- **[Spector.js (Canvas2D / WebGL Recording)](https://github.com/BabylonJS/Spector.js)** [![GitHub Repo stars](https://img.shields.io/github/stars/BabylonJS/Spector.js?style=social&color=white)](https://github.com/BabylonJS/Spector.js/stargazers) â€” Open-source framework for capturing and replaying complex WebGL frames and canvas rendering states during visual debugging.
- **[Swetrix](https://github.com/Swetrix/swetrix)** [![GitHub Repo stars](https://img.shields.io/github/stars/Swetrix/swetrix?style=social&color=white)](https://github.com/Swetrix/swetrix/stargazers) â€” Open-source, cookie-less web analytics and error tracking platform providing clean user flow breakdowns and session performance insights.
- **[Grafana Faro](https://github.com/grafana/faro-web-sdk)** [![GitHub Repo stars](https://img.shields.io/github/stars/grafana/faro-web-sdk?style=social&color=white)](https://github.com/grafana/faro-web-sdk/stargazers) â€” Open-source frontend observability SDK built by Grafana Labs for capturing user interaction breadcrumbs, console logs, JS errors, and RUM spans into Grafana Loki and Tempo.

## â­ Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-Digital-Session-Replay&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-Digital-Session-Replay&type=date&legend=top-left)

## ðŸ’– Support

Thank you for checking out **Awesome Digital Session Replay**! ðŸ™Œ If you find this curated list helpful:

- â­ **Star** this repository to help others discover it
- ðŸ´ **Fork** it to customize or contribute new tools
- ðŸ“¢ **Share** it with your frontend, UX, and SRE teams

If you'd like to support my open-source work, you can buy me a coffee via my **[GitHub Sponsors Dashboard](https://github.com/sponsors/ishandutta2007)** â˜•.

## ðŸ¤ How to Contribute

Contributions are welcome! Please open a Pull Request to add new SaaS platforms or open-source session replay projects, update pricing/metrics, or fix broken links.

## âš–ï¸ Disclaimer

Pricing, free tier limits, and company valuations/revenues are based on publicly available information and third-party estimates as of 2026 and are subject to change.

