# Stream Inspector — Architecture

**Scope:** Accepted Stage 2A Android proof of concept.

Stream Inspector is designed as a reusable, debug-only toolkit rather than an application-specific logging feature. The architecture separates diagnostic logic from presentation and integrates through explicit events emitted by the host application.

![Stream Inspector architecture: two independent Android host applications feed a reusable Kotlin diagnostics core, with reactive Compose presentation and report copying.](../assets/architecture/stream-inspector-architecture.png)

The diagram is a conceptual representation of the implemented architecture, not an exhaustive class or sequence diagram. Each host owns its own inspector controller and diagnostic state; there is no shared runtime service between the applications.

## 1. Module boundaries

| Module | Responsibility |
| --- | --- |
| `:inspector-core` | Pure Kotlin/JVM diagnostic models, controlled event catalogue, journey and operation correlation, bounded in-memory history, sanitization, state and text report formatting. |
| `:inspector-ui` | Android library containing the Jetpack Compose floating inspector, reactive diagnostic timeline and report-copy interaction. |
| `:app` | Original Android demo application, hosting controlled diagnostic scenarios. |

The independent streaming reference application consumes the same two inspector libraries through a Gradle composite build with dependency substitution. It is a separate application, not a fourth module of the original project.

## 2. Integration design

The host application explicitly records diagnostic events at relevant application and SDK callbacks. The Stage 2A reference app integrates:

| Diagnostic category | Event source |
| --- | --- |
| Screen | Screen and rendering state transitions |
| Content | Content selection and metadata loading |
| API | OkHttp HTTPS metadata requests |
| Image | Coil image loading callbacks |
| Entitlement | Local mocked entitlement rule |
| Playback | Media3 player lifecycle and playback callbacks |

The reference application validates real HLS and DASH playback. The entitlement rule is simulated and is not a real subscription-service integration.

The inspector does not automatically intercept every network request or parse all application logs. Host applications must provide the relevant events.

## 3. Diagnostic data flow

1. A host starts a journey for the selected content or controlled test scenario.
2. Application callbacks emit structured events with the applicable journey and operation identifiers.
3. The diagnostic controller validates and sanitizes caller-supplied data, associates events with the active journey, and assigns ordered metadata. Stale journey events are ignored.
4. The in-memory history retains a bounded set of events. The first recorded error remains available even if its original event is evicted.
5. A read-only StateFlow exposes the diagnostic state to the Compose inspector.
6. The inspector presents the timeline and supports copying a redacted plain-text report.

For example, a missing poster can produce an image warning, while a later player callback records a playback error. Both are visible in the same journey. The earliest recorded error is highlighted as the first observed failure; this does not establish causality or a confirmed root cause.

## 4. Why these architectural decisions?

| Decision | Rationale |
| --- | --- |
| Platform-independent core | Keep diagnostic contracts and state logic separate from Android UI dependencies and enable JVM tests. |
| Explicit event integration | Give host applications control over the diagnostic evidence they supply. |
| Reactive Compose UI | Present diagnostic state as the current journey changes. |
| Journey and operation correlation | Keep asynchronous callbacks associated with the relevant content selection and operation. |
| Bounded in-memory history | Limit retained diagnostic history without introducing persistent storage. |
| Debug-only dependencies | Keep inspector implementation out of tested release builds. |
| Independent reference application | Validate reuse of the toolkit without copying its implementation into another app. |

## 5. Privacy and release isolation

The toolkit uses a controlled event catalogue, validated attributes and synthetic or aliased operation identifiers. Exported reports omit raw URLs, actual content identifiers, absolute timestamps and free-text exception messages in the reviewed samples. Pattern-based sanitization has limits, so every report should be reviewed before external sharing.

Both applications were built and inspected at the accepted Stage 2A baseline. Inspector modules were absent from the release runtime classpaths, and release APK DEX inspections found no inspector implementation classes. The reference app uses a no-op diagnostics path in release builds. Unsigned release builds were inspected, not installed.

There is no diagnostic backend, external AI integration or production analytics added by the toolkit at this baseline.

## 6. Validation and boundaries

- Combined automated regression: 196/196 passed (toolkit 169, reference app 27).
- Manual acceptance: 8/8 checks passed.
- HLS and DASH playback verified on an Android emulator.
- Automated regression completed with emulator clipboard sharing disabled because of a documented clipboard race.

The architecture has not yet been validated on physical devices, across multiple enterprise applications or on other platforms. Runtime rebuffering verification, detailed performance measurements, HTML export and AI-assisted diagnosis are not established at this baseline.

Future capabilities will be documented separately as they are implemented and verified.
