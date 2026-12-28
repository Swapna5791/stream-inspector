# Stream Inspector — Validation

## Latest accepted milestone — Stage 2A+ (24 December 2026)

Stage 2A+ extends the accepted Stage 2A Android proof of concept. The original Stage 2A validation in the Scope and numbered sections below is retained unchanged as a historical record.

| Validation | Stage 2A (21 December 2026) | Stage 2A+ (24 December 2026) |
| --- | ---: | ---: |
| Inspector toolkit automated tests | 169/169 | 340/340 |
| Independent reference application automated tests | 27/27 | 90/90 |
| Combined automated regression | 196/196 | **430/430** |
| Manual acceptance checks | 8/8 | **10/10** |

Each column records a separately accepted milestone; counts are not additive across milestones. Stage 2A+ retains the debug-only integration and verified release isolation. These results summarize previously recorded acceptance; no tests were rerun for this documentation update.

### Enhanced diagnostic capabilities

- Structured inspector with Overview, Operations, Playback and Timeline tabs, layer-health indicators and rule-based findings.
- Session and operation timing; playback startup and time-to-first-frame measurements; initial buffering and rebuffering measurements, including duration and ratio.
- Explicit measurement statuses for unavailable or incomplete values, rather than silently substituting zero.
- Privacy-conscious, self-contained HTML report export alongside plain-text report copying.
- Recorded findings distinguish observations, confirmed playback failure and possible contributing factors. Findings do not establish a confirmed root cause.

### Evidence and interpretation limits

- The accepted milestone was validated using controlled Android scenarios, including an independent streaming reference application and mocked entitlement. An actual controlled playback failure is distinct from synthetic playback-measurement examples.
- A warning may precede the first recorded ERROR. First observed failure identifies the earliest recorded error, not necessarily the first unsuccessful operation or the root cause.
- Controlled synthetic playback measurements are not representative of typical streaming performance. No measured debugging-time savings, comparative superiority, production readiness, physical-device coverage or formal security certification is claimed.
- Diagnostic exports require asset-level privacy review and applicable third-party rights and usage checks before public sharing. No new recordings, reports, APKs or SDK source are included with this documentation update.
- AI-assisted interpretation is not a delivered application feature at this showcase baseline.

## Scope

This document records the accepted Stage 2A Android proof-of-concept baseline. It is a summary of the recorded engineering validation, not a new test execution, security certification or production-readiness assessment. Later development is outside this baseline.

## 1. Automated regression

| Project | Test suite | Passed | Total |
| --- | --- | ---: | ---: |
| Inspector toolkit | Core JVM | 109 | 109 |
| Inspector toolkit | UI JVM | 9 | 9 |
| Inspector toolkit | Demo app JVM | 17 | 17 |
| Inspector toolkit | Android instrumentation | 34 | 34 |
| **Toolkit subtotal** | | **169** | **169** |
| Independent reference app | JVM | 15 | 15 |
| Independent reference app | Android instrumentation | 12 | 12 |
| **Reference app subtotal** | | **27** | **27** |
| **Combined final regression** | | **196** | **196** |

The combined result consists of 150 JVM tests and 46 Android instrumentation tests. The original Stage 1 POC baseline was 158/158 automated tests; it is a historical milestone, not an additional set to add to the Stage 2A total.

### Test environment and stabilization

The final regression was run on an Android 15 emulator with host clipboard sharing disabled. Debug and release builds of both applications completed successfully.

An earlier regression returned 194/196. Two issues were investigated and resolved before the final accepted run:

- **Emulator clipboard race:** Host clipboard synchronization could replace the copied diagnostic report and remove its original label and sensitive-clip flag. Disabling emulator clipboard sharing resolved the failure without changing the toolkit or test assertions. The setting was restored after the run.
- **Variable external image response:** A missing-poster test depended on an external server returning HTTP 404. The automated test was made deterministic using a test-only HTTP 404 response, while retaining the real image fetcher, error callback, and classification logic. Live image loading remained separately verified. The broken-stream player error was not simulated by this interceptor.

Targeted mutation checks also confirmed that forcing entitlement grant, reverting player-error classification, or restoring the incompatible mock-profile label caused the corresponding tests to fail.

## 2. Manual acceptance

All eight user-performed checks passed:

| # | Acceptance check | Result |
| --- | --- | --- |
| 1 | Live metadata and poster load; actual HLS video plays using the mock Basic profile. | Pass |
| 2 | Successful journey contains 12 events and no recorded failure. | Pass |
| 3 | Mock entitlement denial appears before player startup. | Pass |
| 4 | Actual DASH video plays using the mock Premium profile. | Pass |
| 5 | Broken test playlist produces a playback error, with the earlier image warning preserved in the inspector. | Pass |
| 6 | Copied diagnostic report has correct content and no raw URLs in the reviewed sample. | Pass |
| 7 | Playback and diagnostic state survive rotation; playback pauses when the app moves to the background. | Pass |
| 8 | A spot check confirms an original simulated demo scenario still works. | Pass |

The entitlement profiles are local test rules, not integration with a live subscription service.

## 3. Release isolation

Both projects used debug-only inspector dependencies. Release runtime classpaths excluded the inspector modules. APK inspection examined every DEX file with debug builds as a positive control.

| APK | DEX files | Inspector-core classes | Inspector-ui classes | Inspector integration classes | Checked inspector string markers |
| --- | ---: | ---: | ---: | ---: | ---: |
| Toolkit demo — release | 2 | 0 | 0 | 0 | 0 |
| Toolkit demo — debug | 14 | 38 | 47 | 3 | 15 |
| Reference app — release | 3 | 0 | 0 | 0 | 0 |
| Reference app — debug | 18 | 38 | 47 | 3 | 15 |

Sixteen string markers were checked; 15 were applicable to each debug APK because one belonged only to the other application. All applicable debug markers were present, and none of the checked markers appeared in either release APK.

The reference release uses a no-op diagnostics implementation and a pass-through host. Merged release manifests contained no inspector-specific permissions. Release APKs were unchanged after the final test stabilization. Unsigned release APKs were inspected, not installed.

## 4. Additional behavior validated

- Journey and operation correlation: ordered events and stale-callback handling.
- Runtime lifecycle: rotation retains the player and controller; backgrounding pauses playback; leaving the player, selecting new content, or finishing the activity releases it.
- Process death: a fresh session starts with no retained diagnostic events, by design.
- Privacy: controlled event names, validated attributes and redacted report samples. No inspector runtime report persistence or upload was introduced in the reference app.
- Report copying: sensitive clipboard flag tested under the controlled emulator configuration.

Library-generated Media3 logcat messages are outside the inspector's captured diagnostic events. With emulator clipboard sharing enabled, a copied report can also reach the host computer's clipboard.

## 5. Sample evidence

The [diagnostic scenarios](DIAGNOSTIC_SCENARIOS.md) document links to three actual exported reports: successful playback, mock entitlement denial and playback failure. Together they contain 34 recorded events, with no dropped events in those specific captures.

These reports illustrate diagnostic behavior; they are not exhaustive test logs or performance benchmarks. First observed failure does not establish root cause.

## 6. Limitations of the accepted baseline

- Android emulator validation only; physical-device testing was not established.
- Unsigned release APKs were inspected but not installed.
- Post-start buffering event support exists, but runtime rebuffering verification was pending.
- Detailed playback performance metrics and HTML reporting are not part of this accepted baseline.
- No real entitlement service, AI-assisted diagnosis, remote browser diagnostics or cross-platform validation.
- Third-party network responses can vary; external test-stream host permissions for public live use remain unresolved.
- Pattern-based sanitization does not guarantee removal of all sensitive information; reports require review before sharing.
- No quantified debugging time savings, production-scale behavior, formal security assessment or comparative superiority has been established.

## 7. Interpretation

The accepted results support a technically validated, reusable Android diagnostics proof of concept, including real streaming integration and release isolation. They do not establish production readiness or unrestricted external distribution. All subsequent capabilities require their own implementation and verification.
