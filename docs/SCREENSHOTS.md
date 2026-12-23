# Stream Inspector — Diagnostic Screenshots

These original Android emulator captures illustrate the accepted Stage 2A broken-stream scenario. They show two positions in the same diagnostic timeline, not two separate test runs. Both are unmodified captures, renamed only for clarity.

## 1. Correlated API and image events

![Stream Inspector timeline showing an image warning and a successful API request in the broken-stream journey](../assets/screenshots/correlated-diagnostic-timeline.png)

The inspector retains the image-loading warning (HTTP 404) alongside the successful metadata request (HTTP 200). The displayed 107 ms duration is one recorded request, not a performance benchmark or evidence of measured improvement.

The journey summary shows 12 retained events, zero dropped events and `playback_failed` as the first observed failure. The image warning is context, not proof of the cause of the playback failure.

## 2. First observed playback failure

![Stream Inspector highlighting the playback_failed event following player initialization](../assets/screenshots/first-observed-playback-failure.png)

The timeline displays player initialization followed by event 12, `playback_failed`, highlighted as the earliest recorded ERROR. The preceding entitlement state refers to a local mock rule. The inspector does not establish root cause.

The playback surface is blank because this is a controlled broken-stream test. The screenshots also show the Copy report action and the journey's event summary.

## Supporting evidence

The linked broken-stream report is a separate capture of the same scenario using the mock Basic profile; the screenshots use the mock Premium profile. Individual timing values can differ between captures.

- [Broken-stream diagnostic report](../sample-reports/playback-failure.txt)
- [All three diagnostic scenarios](DIAGNOSTIC_SCENARIOS.md)
- [Stage 2A validation](VALIDATION.md)
- [Third-party references](../ATTRIBUTIONS.md)

The selected captures retain ordinary Android status-bar icons and a clock. They show no third-party film frame, poster image, article extract, raw URL, credential or actual customer account information. The scenario and profile labels describe test data. These captures document the Stage 2A baseline, not future AI or enhanced reporting capabilities.
