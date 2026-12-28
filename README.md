# Stream Inspector

**Making streaming failures easier to investigate.**

Stream Inspector is an independent engineering initiative exploring a reusable, debug-only diagnostics toolkit for Android video-streaming applications.

Built with Kotlin and Jetpack Compose, it brings application-level and playback events into a single correlated timeline, helping developers and QA engineers understand what happened during a streaming journey.

> **Latest accepted showcase baseline:** Stage 2A+ — Enhanced Diagnostics and Reporting (24 December 2026). Stage 2A was accepted on 21 December 2026 and remains documented below. AI-assisted diagnosis is a future objective, not a current application capability.

## Explore the showcase

- [Architecture and integration design](docs/ARCHITECTURE.md)
- [Diagnostic scenarios and exported reports](docs/DIAGNOSTIC_SCENARIOS.md)
- [Screenshots and visual evidence](docs/SCREENSHOTS.md)
- [Validation and release isolation](docs/VALIDATION.md)
- [Public roadmap](docs/PUBLIC_ROADMAP.md)
- [Attributions and third-party references](ATTRIBUTIONS.md)

## Why I started building this

A streaming failure can originate in several layers: content loading, API requests, images, entitlement checks or the player itself. Investigating these layers separately can make it difficult to reconstruct the sequence of events surrounding a failure.

I wanted to explore whether a reusable diagnostics toolkit could make that sequence easier to understand, without requiring developers to leave the application or introduce diagnostic code into release builds.

## What the toolkit demonstrates

- An in-app, floating inspector built with Jetpack Compose.
- Structured events across six diagnostic categories: screen, content, API, image, entitlement and playback.
- Journey-based event correlation with operation identifiers and relative timestamps.
- First observed failure highlighting, without claiming to establish root cause.
- Redacted, shareable plain-text diagnostic reports.
- Debug-only integration with verified release isolation.

## What's new in Stage 2A+

Stage 2A+ builds on the independent streaming integration, preserving the original correlated event timeline and first observed failure detection while improving how evidence is presented and shared.

- **Structured analysis:** Overview, Operations, Playback and Timeline views, with a session summary and six-layer health indicators.
- **Operation evidence:** Request and check outcomes, durations and correlated identifiers.
- **Playback measurements:** Startup, time to first frame, initial buffering, rebuffer counts, durations and ratios. Unavailable or incomplete measurements are explicitly distinguished from valid zero values.
- **Evidence-based findings:** Deterministic rules surface recorded observations, confirmed playback failure or possible contributing factors. A confirmed failure establishes that playback failed, not its root cause.
- **Report export:** Privacy-conscious plain-text reporting and self-contained HTML export alongside the in-app inspector.

These capabilities are validated in controlled Android test scenarios. Entitlement remains mocked, and measured playback values are not performance benchmarks.

## Architecture

The original Android POC uses three modules:

| Module | Responsibility |
| --- | --- |
| `:inspector-core` | Platform-independent Kotlin/JVM diagnostic models, event correlation, state management, sanitization and reporting. |
| `:inspector-ui` | Compose-based floating inspector and reactive diagnostic timeline. |
| `:app` | Demo application with controlled diagnostic scenarios. |

A separate Android streaming reference application consumes the reusable inspector modules through a Gradle composite build. The integration uses debug-only dependencies and explicit diagnostic events.

The reference application uses Media3 for streaming playback, OkHttp for network requests and Coil for image loading. StateFlow connects the diagnostic engine to the inspector UI.

![Conceptual architecture of Stream Inspector and its independent host applications](assets/architecture/stream-inspector-architecture.png)

[Read the architecture details](docs/ARCHITECTURE.md).

## From simulated scenarios to real streaming

The reference application validates toolkit reuse with actual HLS and DASH playback, HTTPS metadata requests and image loading. Entitlement is represented by a local mock rule, not a real subscription service.

The following examples are from the accepted Stage 2A milestone; event totals are session-specific.

| Verified scenario | Diagnostic outcome |
| --- | --- |
| Successful playback | 12 events, no warnings or errors; playback start recorded. |
| Mock entitlement denial | 10 events; entitlement denial highlighted before playback. |
| Playback failure | 12 events; an image warning and a later playback error recorded in the same journey. |

In the failure scenario, the inspector identifies `playback_failed` as the first recorded error. An earlier image warning is preserved as contextual evidence; the timeline does not establish a causal relationship between the two.

## Diagnostic evidence

Historical Stage 2A emulator captures of the controlled broken-stream scenario. The timeline preserves an image warning and a successful API event, then highlights the first recorded playback error.

| Correlated events | First observed failure |
| --- | --- |
| ![Correlated diagnostic timeline](assets/screenshots/correlated-diagnostic-timeline.png) | ![First observed playback failure](assets/screenshots/first-observed-playback-failure.png) |

The images show two positions in one journey. The exported broken-stream report is a separate capture of the same scenario with a different mock profile.

[Successful playback report](sample-reports/successful-playback.txt) · [Mock entitlement denial report](sample-reports/entitlement-denied.txt) · [Playback failure report](sample-reports/playback-failure.txt)

## Validation

### Latest accepted results — Stage 2A+

| Validation | Result |
| --- | --- |
| Toolkit automated tests | 340/340 passed |
| Reference application automated tests | 90/90 passed |
| Combined automated regression | **430/430 passed** |
| Manual acceptance checks | **10/10 passed** |
| Debug-only integration and release isolation | Verified |

Stage 2A+ was accepted on 24 December 2026. The automated totals are milestone-specific, not cumulative counts across releases. See [validation](docs/VALIDATION.md) for the historical baseline and qualifications.

### Historical accepted results — Stage 2A

The following results refer to the accepted Stage 2A baseline, rather than ongoing development:

| Validation | Result |
| --- | --- |
| Toolkit automated tests | 169/169 passed |
| Reference application automated tests | 27/27 passed |
| Combined automated regression | 196/196 passed |
| Manual acceptance checks | 8/8 passed |
| HLS and DASH playback | Verified on an Android emulator |
| Debug-only integration and release isolation | Verified in both applications |

The automated regression was completed with emulator clipboard sharing disabled to avoid a documented environmental race.

## Privacy and engineering boundaries

Diagnostic reports use controlled event names, validated attributes and synthetic or aliased identifiers. Sensitive fields are excluded or redacted according to the toolkit's rules. Pattern-based sanitization has limitations, so reports should always be reviewed before sharing.

This is an Android proof of concept, not a production-ready SDK. Physical-device validation, representative real-world playback performance, measured investigation-time savings and formal security assessment are not established by the showcase. Playback metrics from controlled tests are not production benchmarks. No AI-driven diagnosis or real subscription integration has been implemented.

## What's next

The initiative is being developed in verified milestones. Planned directions include:

- AI feasibility experiments using redacted diagnostic evidence.
- Authorized integration into real streaming applications.
- Evidence-based AI-assisted failure analysis and troubleshooting recommendations.
- Remote browser-based diagnostics.
- Future cross-platform feasibility exploration.

These are roadmap objectives, not delivered features.

## About this showcase

This repository is intended to document the engineering approach, architecture, validation and sample diagnostic evidence. It is not a distribution channel for the application, SDK source code or video files.

Created by **Swapna Singh** as a personal technical engineering initiative.

Feedback on Android architecture, streaming diagnostics and privacy-conscious debugging approaches is welcome.
