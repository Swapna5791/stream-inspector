# Stream Inspector — Diagnostic Scenarios

The three scenarios below demonstrate the accepted Stage 2A Android proof of concept. They were captured from an independent streaming reference application on an emulator, using the reusable debug-only Stream Inspector toolkit.

The linked reports are actual exported plain-text diagnostic samples, not invented examples. Their contents are preserved byte for byte; only descriptive filenames have been assigned for this showcase.

## Scenario overview

| Scenario | Retained events | INFO | WARNING | ERROR | First observed failure |
| --- | ---: | ---: | ---: | ---: | --- |
| Successful HLS playback | 12 | 12 | 0 | 0 | None recorded |
| Mock entitlement denial | 10 | 9 | 0 | 1 | `entitlement_denied` |
| Broken-stream playback | 12 | 10 | 1 | 1 | `playback_failed` |
| Total across the three samples | 34 | 31 | 1 | 2 | — |

Zero events were dropped in these three captures. This is a sample observation, not evidence that events can never be dropped.

## 1. Successful playback

**Setup:** Big Buck Bunny with the local mock Basic profile.

The reference app retrieves metadata, loads a poster, grants mock entitlement and starts actual HLS playback.

| Selected timeline evidence | Relative event timestamp |
| --- | ---: |
| `api_request_succeeded` (HTTP 200) | +1,494 ms |
| `image_loaded` | +1,614 ms |
| `entitlement_granted` | +14,131 ms |
| `player_initializing` | +14,131 ms |
| `playback_started` (PLAYING) | +16,290 ms |

The report records a successful playback journey without any retained warnings or errors. It demonstrates that the toolkit captures normal behavior as well as failures.

[View the original exported sample](../sample-reports/successful-playback.txt).

## 2. Mock entitlement denial

**Setup:** Tears of Steel selected with the local mock Basic profile.

Metadata and image loading succeed. A simulated entitlement rule denies access; the player is not started.

| Selected timeline evidence | Relative event timestamp |
| --- | ---: |
| `image_loaded` | +14 ms |
| `api_request_succeeded` (HTTP 200) | +103 ms |
| `entitlement_check_started` | +1,868 ms |
| `entitlement_denied` (DENIED) | +1,868 ms |

The first observed error is `entitlement_denied`, with the controlled code `ENTITLEMENT_NOT_SUBSCRIBED`. There are no playback events in this report. This demonstrates the distinction between an entitlement restriction and a player failure.

**Boundary:** This is a local mock profile and rule, not an actual subscription-service response or customer account.

[View the original exported sample](../sample-reports/entitlement-denied.txt).

## 3. Broken-stream playback

**Setup:** A deliberately broken local test playlist and a missing-poster scenario, with the mock Basic profile.

The image request fails with a warning, metadata loads successfully, mock entitlement is granted, and Media3 subsequently reports a playback error.

| Selected timeline evidence | Relative event timestamp |
| --- | ---: |
| `image_load_failed` (HTTP 404, WARNING) | +107 ms |
| `api_request_succeeded` (HTTP 200) | +115 ms |
| `entitlement_granted` | +1,658 ms |
| `player_initializing` | +1,658 ms |
| `playback_failed` (ERROR) | +1,711 ms |

The highlighted first observed failure is event #12, `playback_failed`. The earlier image warning remains available as contextual evidence. The report does not establish that the image warning caused the playback error, and does not export a confirmed root cause or a specific player error code for this event.

[View the original exported sample](../sample-reports/playback-failure.txt).

## How to interpret the reports

All timestamps in the tables are relative event offsets recorded in the corresponding journey. They may include user interaction time; they are not controlled latency benchmarks. Event attributes such as `durationMs` use measurement boundaries defined by the recording integration and should not be inferred by subtracting arbitrary timeline timestamps.

The toolkit organizes evidence through controlled event names, severity, journey context, operation identifiers and structured attributes. It highlights the earliest recorded error, not a confirmed root cause. No AI-assisted analysis is involved at this baseline.

Report values describe these specific captures only. The three samples do not constitute an exhaustive test suite, a verified performance improvement, nor physical-device or production validation.

## Privacy and publication

The reviewed reports contain synthetic or aliased operation identifiers, controlled names and validated attributes. The export omits actual content identifiers, raw URLs, absolute timestamps and free-text exception messages. The mock profile labels and test movie titles describe demo content rather than actual users or customer accounts.

Pattern-based sanitization cannot guarantee removal of all personal information. Review any report before sharing. These files are static documentation evidence only: no application binary, media asset or live streaming endpoint is distributed in them.
