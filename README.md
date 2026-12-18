# Awesome-Digital-Session-Replay

# Top Digital Session Replay Ecosystem

**Curated List of SaaS/Commercial Products & Open-Source GitHub Projects**  
*Focused on DOM Recording & Playback, User Journey Diagnostics, Console & Network Waterfall Inspection, Privacy PII Masking & Frustration Signal Detection*  
**Last updated: December 2026**

This repository tracks notable **SaaS/commercial platforms** and **open-source projects** for **Digital Session Replay**. These tools reconstruct real user interactions across web and mobile applications—capturing DOM mutations, mouse movements, scrolls, taps, network request payloads, console logs, state store diffs, and frustration signals (rage clicks, dead clicks, error clicks) with strict privacy redaction to accelerate bug reproduction and UX optimization.

**Examples** include Dynatrace Session Replay, FullStory, LogRocket, Hotjar, Contentsquare, Microsoft Clarity, Quantum Metric, Glassbox, Sentry Replay, and PostHog (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosting, DOM serialization engines, privacy-first session replay suites, DevTools-integrated bug recorders, and mobile/web replay SDKs — ideal for frontend engineers, UX researchers, SREs, and privacy-conscious product teams.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Dynatrace Session Replay](https://dynatrace.com)**  
  Enterprise 4K-fidelity session replay solution integrated into Dynatrace DEM that links visual user playback directly to backend distributed traces, code-level errors, and AI root-cause diagnostics.

- **[FullStory](https://fullstory.com)**  
  Behavioral data and digital experience platform featuring high-accuracy DOM session replay, omni-search across user actions, frustration signal alerts, and conversion funnel analysis.

- **[LogRocket](https://logrocket.com)**  
  Developer-focused session replay and frontend monitoring platform combining pixel-perfect video playback with network request/response logs, Redux/Vuex state diffs, and JS stack traces.

- **[Hotjar (by Contentsquare)](https://hotjar.com)**  
  Popular user behavior insights tool providing intuitive session recordings, click/scroll heatmaps, rage-click filters, and contextual user feedback widgets.

- **[Contentsquare](https://contentsquare.com)**  
  Enterprise digital experience analytics platform pairing visual session replay with zone-based revenue heatmaps, journey analysis, and automated struggle scoring.

- **[Microsoft Clarity](https://microsoft.com)**  
  Free, high-scale behavioral analytics and session recording service offering instant DOM playback, heatmaps, dead-click/rage-click insights, and Google Analytics integration.

- **[Quantum Metric](https://quantummetric.com)**  
  Continuous product design platform connecting session replay directly to real-time revenue impact, API failures, and mobile/web UX friction metrics.

- **[Glassbox](https://glassbox.com)**  
  Enterprise session replay and customer experience intelligence suite capturing web and native mobile app gestures, struggle patterns, and compliance-ready audit trails.

- **[Sentry Session Replay](https://sentry.io)**  
  Developer-centric replay tool embedded inside Sentry that records video-like DOM reproductions of errors and performance bottlenecks alongside network waterfalls and breadcrumbs.

- **[PostHog Session Replay](https://posthog.com)**  
  Cloud-hosted and open-core product analytics suite uniting session recordings with console logs, network performance timing, feature flags, and event funnels.

## Open-Source GitHub Projects

- **[OpenReplay](https://github.com)**  
  Flagship self-hosted, open-source session replay and developer debugging suite featuring DOM playback, DevTools network/console/state inspection, co-browsing, and granular PII masking.

- **[rrweb (Record and Replay the Web)](https://github.com)**  
  Foundational open-source JavaScript library for serializing DOM snapshots and incremental mutations into lightweight event streams for high-fidelity browser playback.

- **[PostHog (Self-Hosted Open-Source Stack)](https://github.com)**  
  All-in-one open-source product and UX platform offering self-hosted session replay, network payload inspection, console log capture, heatmaps, and A/B experimentation.

- **[Highlight.io](https://github.com)**  
  Open-source, full-stack monitoring platform combining pixel-accurate session replay, frontend console/network DevTools, error monitoring, and OpenTelemetry backend tracing.

- **[HyperDX](https://github.com)**  
  Open-source observability platform built on ClickHouse and OpenTelemetry that correlates browser session replays directly with frontend logs and backend microservice spans.

- **[Microsoft Clarity Core SDK (`clarity-js`)](https://github.com)**  
  Open-source client-side TypeScript engine powering Microsoft Clarity's DOM mutation capture, layout tracking, pointer/scroll telemetry, and privacy masking rules.

- **[Sentry (Self-Hosted Replay & Performance)](https://github.com)**  
  Industry-standard open-source error and performance monitoring platform with integrated `rrweb`-powered session replay, DOM tree inspection, and network waterfall timelines.

- **[Matomo (with Heatmap & Session Recording Framework)](https://github.com)**  
  Leading self-hosted, privacy-compliant open-source web analytics platform extensible with session recording and heatmap tracking under full organizational data ownership.

- **[Timecat](https://github.com)**  
  Fast, open-source web page recording and replay engine written in TypeScript using virtual DOM snapshotting, audio/canvas capture, and high-ratio binary compression.

- **[Jamu / SessionStack Open Alternatives — LogChimp & BugReplay Tools (`dom-recorder`)](https://github.com)**  
  Community open-source DOM mutation recorders and lightweight replay players built for embedding visual bug reproduction directly into internal QA and support portals.

- **[Web-Vitals & PerformanceObserver Telemetry (`GoogleChrome/web-vitals`)](https://github.com)**  
  Official open-source library for capturing Core Web Vitals (INP, LCP, CLS) and Long Animation Frames (LoAF) to overlay real responsiveness metrics onto session replay timelines.

- **[Grafana Faro](https://github.com)**  
  Open-source frontend observability SDK built by Grafana Labs for capturing user interaction breadcrumbs, console logs, JS errors, and RUM spans into Grafana Loki and Tempo.

- **[Marker.io / Jam.dev Open Alternatives — Bird Eats Bug / Screenity](https://github.com)**  
  Open-source browser screen, camera, and annotation recording extension enabling QA engineers and users to capture interactive bug reports locally without cloud lock-in.

- **[Kap](https://github.com)**  
  Extensible open-source screen recorder built with web technology for macOS featuring plugin exports, trimming, and instant bug-reproduction sharing.

- **[OBS Studio](https://github.com)**  
  Industry-standard open-source recording and streaming suite frequently used in desktop/mobile UX usability labs for capturing synchronized multi-camera and screen sessions.

- **[Playwright Trace Viewer](https://github.com)**  
  Open-source interactive time-travel debugger and session trace player capturing DOM snapshots, network requests, console logs, and action timelines for automated browser runs.

- **[Cypress Time-Travel Debugger](https://github.com)**  
  Open-source frontend testing framework featuring interactive DOM snapshot playback at every step of a user journey alongside network stubbing and console inspection.

- **[Mitmproxy](https://github.com)**  
  Interactive open-source HTTP/HTTPS intercepting proxy capable of recording, inspecting, and replaying full API and browser network traffic sessions in real time.

- **[Redux DevTools](https://github.com)**  
  Essential open-source state time-travel debugging extension allowing developers to export, import, and replay exact application state action sequences.

- **[Countly (Community Edition)](https://github.com)**  
  Open-source web, mobile, and desktop analytics platform offering user journey flows, crash traces, custom event timelines, and privacy-by-design controls.

### Additional Strong Open-Source Options

- **[OpenTelemetry Browser SDK (`opentelemetry-js`)](https://github.com)** — Vendor-neutral open-source instrumentation connecting frontend user clicks and route transitions directly to backend microservice traces.
- **[Canvas2D / WebGL Recording (`spectorjs` by BabylonJS)](https://github.com)** — Open-source framework for capturing and replaying complex WebGL frames and canvas rendering states during visual debugging.
- **[Swetrix](https://github.com)** — Open-source, cookie-less web analytics and error tracking platform providing clean user flow breakdowns and session performance insights.
- **[Umami](https://github.com)** — Lightweight, privacy-first open-source web analytics platform offering real-time user journey funnels and custom interaction events.
