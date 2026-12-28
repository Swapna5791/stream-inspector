# Stream Inspector — Public Roadmap

**Making streaming failures easier to investigate.**

Stream Inspector is an independent engineering initiative exploring reusable, debug-only streaming diagnostics, starting with Android. The long-term goal is to help developers and QA engineers understand streaming failures through correlated diagnostic evidence, actionable reporting and, eventually, AI-assisted troubleshooting.

This public roadmap describes the accepted Stage 2A+ showcase baseline (24 December 2026), retains the prior accepted milestones and outlines the intended development sequence. Future objectives are subject to feasibility, validation and applicable permissions. They are not release commitments or descriptions of current capabilities.

## Milestone overview

| Milestone | Status at the showcase baseline |
| --- | --- |
| Stage 1 — Android Diagnostics POC | Completed and accepted |
| Stage 2A — Independent Streaming Integration | Technically accepted |
| Stage 2A+ — Enhanced Diagnostics and Reporting | Completed and accepted (24 December 2026) |
| AI Feasibility POC | Separate feasibility exploration; not a delivered application capability |
| Stage 2B — Real Streaming Application Integration | Planned, subject to authorized application access |
| Stage 3 — Streaming Failure Intelligence | Planned, conditional on AI feasibility results |
| POC 2 — Remote Browser-Based Diagnostics | Deferred until after Stage 3 |

## Completed milestones

### Stage 1 — Reusable Android diagnostics toolkit

- Modular Kotlin/JVM diagnostic core and Jetpack Compose inspector UI.
- Six diagnostic categories, controlled event catalogue and correlated journey timeline.
- First observed failure highlighting and redacted plain-text report copying.
- Three controlled simulated scenarios.
- Debug-only integration and release isolation.
- Accepted validation: **158/158 automated tests and 7/7 manual checks**.

### Stage 2A — Independent streaming reference application

- Reuse the inspector modules from a separate Android application.
- Real HTTPS metadata and image requests, actual HLS and DASH playback.
- Local mock entitlement rules and an actual playback error scenario.
- Lifecycle hardening, correlated diagnostic journeys and redacted reports.
- Accepted combined regression: **196/196 automated tests and 8/8 manual checks**.

See [architecture](ARCHITECTURE.md), [diagnostic scenarios](DIAGNOSTIC_SCENARIOS.md) and [validation](VALIDATION.md) for the verified baseline and its limitations. The Stage 1 results are historical, not additional tests to add to Stage 2A.

### 1. Stage 2A+ — Enhanced diagnostics and reporting

Accepted on 24 December 2026, building on Stage 2A without changing its historical validation record.

- Session timestamps and operation duration reporting.
- Playback startup and time-to-first-frame measurements with defined boundaries.
- Initial buffering and rebuffering metrics, including duration and ratio.
- Structured Overview, Operations, Playback and Timeline views, layer health and rule-based findings.
- Privacy-conscious, self-contained HTML report export alongside plain-text copying.
- Explicit measurement statuses for unavailable or incomplete values, distinct from genuine zero values.
- Debug-only integration and verified release isolation.
- Accepted combined regression: **430/430 automated tests and 10/10 manual checks**.

The validation totals are specific to each accepted milestone and are not cumulative. Controlled playback evidence does not establish typical streaming performance or measured investigation-time savings. Deterministic findings do not confirm root cause.

See [validation](VALIDATION.md) for the accepted Stage 2A+ results and the preserved historical Stage 2A baseline.

## Planned development direction

### 2. AI feasibility POC

Explore whether AI can provide useful troubleshooting assistance using approved, redacted reports from controlled scenarios.

- Separate observed facts, possible causes and missing evidence.
- Evaluate the usefulness and accuracy of suggested debugging actions.
- Measure unsupported statements, latency and privacy considerations.
- Use the evaluation results to decide whether deeper integration is justified.

This is an experiment, not an existing AI feature or a commitment to an external AI provider.

### 3. Stage 2B — Real streaming application integration

Validate integration into an authorized existing streaming application.

- Evaluate explicit diagnostic events and optional adapters.
- Measure integration effort and runtime overhead.
- Compare investigation workflows against existing debugging tools using documented measurements.
- Assess reusability and maintainability.

No client or enterprise integration, verified investigation-time savings or comparative superiority is claimed at the showcase baseline.

### 4. Stage 3 — Streaming failure intelligence

Subject to the feasibility study, explore integrated, evidence-based AI-assisted diagnosis.

- Correlate failure evidence across application and playback layers.
- Suggest possible causes with supporting observations and actionable next steps.
- Identify missing evidence and communicate uncertainty.
- Evaluate diagnostic accuracy, privacy, latency and cost.

The first observed error is not automatically the root cause. AI-assisted conclusions must be supported by evidence, and uncertain findings must be presented as hypotheses.

Future branding: **Stream Inspector AI** will be introduced only after AI capabilities have actually been implemented and successfully verified. Until then, the public project name remains **Stream Inspector**.

### 5. POC 2 — Remote browser-based diagnostics

Explore authorized device-to-browser diagnostic visibility after Stage 3.

- Local-network-first connectivity and event visibility.
- Restricted, authenticated sessions with explicit start, stop and expiry.
- Secure transport, report viewing and export feasibility.
- Physical-device and network compatibility checks.
- Debug-only operation and verified release isolation.

Remote connectivity is a proposed capability, not an existing feature. No unauthenticated or internet-facing diagnostic endpoint is planned.

## Longer-term exploration

React Native, Android TV, Kotlin Multiplatform and iOS are potential feasibility areas. No cross-platform compatibility or implementation is asserted. Any expansion will depend on evidence, scope and further validation.

## Engineering principles

- Preserve modular, maintainable architecture and debug-only integration.
- Prefer explicit, controlled diagnostic events and privacy-conscious reporting.
- Keep observed evidence separate from inferred causes.
- Validate each milestone before showcasing it as delivered.
- Avoid production-readiness, security-guarantee or performance claims without supporting evidence.

## Public showcase approach

The documentation, architecture and diagnostic evidence will evolve through milestone-based showcases. Public materials are reviewed for privacy and applicable third-party attribution and usage conditions. This roadmap does not announce a public SDK release, provide an APK, distribute streaming media or promise availability dates.
