# Flipper Strength Gauge — Architecture

**Status:** Draft v0.1 for review · **Date:** 2026-12-30
**Reviewers:** senior software engineer (repo owner), mathematician (math engine owner)

---

## 1. Purpose

Pinball museum volunteers have no objective way to tell whether a flipper fires at the right strength. This project builds a handheld instrument that clips to a flipper, records a flip, compares it to a stored baseline for that specific flipper, and shows a simple verdict (OK / Marginal / Weak).

### Goals

- **Standalone handheld device.** The finished unit needs no other computer. A USB power cable is acceptable.
- **On-the-spot check.** A volunteer selects machine and flipper, fires the flipper a few times, and reads the verdict.
- **Per-flipper baselines.** A seasoned player confirms a flipper "feels right", and the device records it as the baseline. Later checks report how far below that baseline the flipper is.
- **Fast math iteration.** The mathematician can change the formula and re-run it on recorded flips in seconds, without the device, the machine, or reflashing.
- **Clean, reviewable codebase.** Isolated components, hardware behind interfaces, automated tests in CI.

### Non-goals (for now)

- Detecting flippers that are **too strong** (rare, explicitly out of scope).
- **History or trend tracking** over time. Baselines are stored, but individual checks aren't kept.
- **Wireless** connectivity.
- **Measuring with a ball on the flipper.** The first version is unloaded (see risk R3).
- Measuring the end-of-stroke **impact** spike. It saturates the sensor and mostly reflects the coil stop, not flipper strength.

---

## 2. Hardware

| Part | Role |
|---|---|
| SparkFun KX134 breakout (Qwiic) | 3-axis accelerometer, ±8/16/32/64 g, 16-bit, on-chip sample buffer, I2C |
| SparkFun Qwiic ↔ Grove adapter cable (100 mm) | Connects the sensor to the CoreS3's Port A |
| M5Stack CoreS3 Lite (ESP32-S3) | Processor, 320×240 touchscreen, USB-C, on-board flash |

### 2.1 Mandatory pre-connection check (blocks everything else)

Grove ports on M5Stack devices usually supply **5 V** on the power pin. Qwiic boards are **3.3 V**, and the KX134's maximum supply voltage is about 3.6 V.

1. Measure Port A's power pin to GND with a multimeter while the CoreS3 is powered.
2. Check the KX134 breakout's schematic for an on-board voltage regulator.
3. If the port supplies 5 V and the board has no regulator, **do not connect the sensor through the adapter as-is.** Power the sensor from a CoreS3 3.3 V pin instead. The I2C data lines are 3.3 V either way.

### 2.2 Sensor configuration

Configured at boot. The sensor does not keep its settings when powered off.

| Setting | Value | Rationale |
|---|---|---|
| Range | ±64 g | Avoids clipping during the stroke. Resolution is still about 2 mg. |
| Output data rate | 3200 Hz target, 6400 Hz stretch | Gives over 100 samples across a ~30 ms stroke. Limited by I2C bandwidth. |
| On-chip low-pass filter | Widest bandwidth / bypass | Filtering decisions belong in the math engine, not the sensor |
| Read mode | Sample buffer, drained in bursts | Even sample spacing. The processor's timing jitter doesn't affect sample timing. |
| I2C clock | 400 kHz, try 1 MHz | Confirm on hardware |

The sensor's actual sample rate can differ from nominal by a few percent. Firmware **measures** it by counting samples against the processor clock over a known interval and records the measured value with every capture. Anything that integrates over time (speed) depends on it.

### 2.3 Mounting (POC)

- **Position:** wedged between the bat and the rubber on the **back** (non-ball) face, about ¼" from the tip. The back face keeps the sensor clear of the ball if loaded tests are added later.
- **Radius:** measure pivot-shaft centre to the **chip** (not the board edge) and record it, because readings scale with this distance.
- **Orientation:** the same every time (which face out, cable direction toward the pivot). It will be fixed during the M0 fit check and documented with a photo in `docs/mounting.md`.
- **Cable:** taped along the bat to stop it pulling on the sensor. The CoreS3 rests on the apron.
- A 3D-printed clip is deferred until the repeatability study (M3) shows whether one is needed.

---

## 3. What is measured

The sensor reports acceleration only. Everything else is derived by the math engine. These are **starting hypotheses for the mathematician**, not requirements:

- **Push (tangential acceleration)** during the stroke: proportional to coil torque.
- **Peak angular speed** ω at the top of the arc: from radial acceleration (a = ω²r), or by integrating tangential acceleration.
- **Energy** ∝ ω².
- **Stroke time** from onset to end of stroke.

Rough scale, unverified: at r ≈ 50 mm and a peak ω of 40–50 rad/s, radial acceleration is about 10 g. The impact at end of stroke is much larger and is expected to clip.

**The bat's mass is not needed.** Each flipper is compared only with its own baseline, so the unknown moment of inertia cancels. Replacing the bat or rubber changes it slightly, so record a new baseline after either.

Gravity is mostly perpendicular to the plane the bat swings in. Playfield pitch (about 6.5°) adds an in-plane component of roughly 0.1 g that varies with bat angle.

---

## 4. Architecture overview

Ports-and-adapters design. Hardware and framework code lives at the edges, behind interfaces. Logic and math are plain C++17 with no Arduino or M5 dependencies, so they build and test on a laptop.

```
                    ┌─────────────────────────────────────────────┐
                    │           lib/math_engine  (pure C++)       │
                    │   OWNER: mathematician                      │
                    │   analyze_flip()   assess()                 │
                    └──────────────▲──────────────────▲───────────┘
                                   │                  │
              ┌────────────────────┴───┐      ┌───────┴──────────────────┐
              │  lib/core  (pure C++)  │      │  tools/replay (host CLI) │
              │  capture & trigger     │      │  recordings → metrics,   │
              │  session state machine │      │  traces (JSON)           │
              │  recording codec       │      └───────┬──────────────────┘
              │  ports (interfaces)    │              │
              └───▲──────▲──────▲──────┘      ┌───────▼──────────────────┐
                  │      │      │             │  tools/viz (Python)      │
   ┌──────────────┴┐ ┌───┴────┐ ┌┴──────────┐ │  charts for math work    │
   │ KX134 adapter │ │ M5 UI  │ │ storage / │ └──────────────────────────┘
   │ (I2C)         │ │adapter │ │ USB link  │
   └───────────────┘ └────────┘ └───────────┘
        src/ — Arduino / M5Unified specific; composed in src/main.cpp
```

### 4.1 Components

| Component | Location | Depends on | Responsibility |
|---|---|---|---|
| **Math engine** | `lib/math_engine` | C++17 std only | Turns a capture into metrics and baseline-vs-check flips into a verdict. All formulas live here. |
| **Core** | `lib/core` | math engine | Pre-trigger ring buffer, trigger detection, capture assembly, session flow (baseline / check), recording encode/decode. Defines the ports. |
| **Ports** | `lib/core/include/core/ports/` | — | `IAccelerometer`, `IClock`, `IStorage`, `IHostLink`, `ISessionView` |
| **Adapters** | `src/adapters/` | Arduino, M5Unified, SparkFun KX13X lib, LittleFS | Implement the ports on real hardware |
| **UI** | `src/ui/` | M5Unified/M5GFX | Renders session state. Converts touch input into session commands. |
| **Composition root** | `src/main.cpp` | everything | Builds the adapters, wires them into core, starts tasks. Contains no logic. |
| **Replay tool** | `tools/replay/` | core, math engine | Host CLI: runs the math engine over recording files and writes metrics and traces |
| **Capture tool** | `tools/capture/` (Python) | pyserial | Reads the device's USB stream, adds context (machine, flipper, radius, label), saves recordings |
| **Viz** | `tools/viz/` (Python) | Plotly/matplotlib | Charts raw axes, derived series, metrics and baseline comparisons |

Dependency rule: **arrows point inward only.** `lib/` never includes Arduino or M5 headers. CI enforces this by building `lib/` on the host.

### 4.2 Runtime model on the device

- **Acquisition task.** A high-priority FreeRTOS task on its own core. It drains the sensor buffer every few milliseconds into the pre-trigger ring buffer and runs trigger detection. A completed capture goes to a FreeRTOS queue.
- **Main task.** Arduino `loop()`. Takes captures from the queue, runs the session logic and math engine, updates the UI, and sends to the host link.
- **No other shared mutable state** between the two tasks.
- **Sensor buffer overflow** marks the capture invalid. Bad data is never passed on silently.

### 4.3 Capture and trigger

- **Trigger:** in-plane acceleration magnitude crosses a threshold, using the direction of tangential acceleration so the up-stroke is captured, not the return.
- **Window:** about 20 ms before the trigger and about 80 ms after (about 320 samples at 3200 Hz). Configurable.
- **Re-arm:** after a quiet period. Test protocol: **hold the flipper button for about 1 s** so the return stroke falls outside the window.
- **Clipping:** any sample at full scale is flagged in the capture. The math engine decides what to do with it.
- The trigger is a coarse detector only. The math engine finds the precise onset using the pre-trigger samples.

---

## 5. Math engine contract

This is the only interface the mathematician needs to know. It is one header, `lib/math_engine/include/math_engine/math_engine.h`, plus whatever `.cpp` files they add under `lib/math_engine/src/`.

```cpp
namespace math_engine {

// Bump when the meaning of outputs changes. Recorded alongside results.
constexpr int kVersion = 1;
constexpr size_t kMaxSamples = 1024;
constexpr size_t kMaxExtras  = 8;

struct RawSample { int16_t x, y, z; };          // sensor frame, raw counts

struct CaptureView {
  const RawSample* samples;
  size_t  count;                 // <= kMaxSamples
  size_t  trigger_index;
  float   sample_rate_hz;        // measured, not nominal
  float   counts_per_g;          // 512 at ±64 g
  float   radius_mm;             // pivot centre to chip
  bool    clipped;               // any sample at full scale
};

struct NamedValue { const char* name; float value; };

struct FlipMetrics {
  bool        valid;
  const char* invalid_reason;    // static string; nullptr when valid
  float       primary;           // the number compared against baseline
  NamedValue  extras[kMaxExtras];// diagnostics; appear in charts automatically
  uint8_t     extras_count;
};

enum class Verdict { Ok, Marginal, Weak, Inconclusive };

struct Assessment {
  Verdict     verdict;
  float       percent_of_baseline;
  float       deviations_below;  // in units the math engine defines
  const char* explanation;       // static string
};

// Optional hook for intermediate series (e.g. ω(t)). Null on the device;
// the replay tool supplies one that writes JSON for the charts.
class TraceSink {
 public:
  virtual ~TraceSink() = default;
  virtual void series(const char* name, const float* values, size_t n) = 0;
};

FlipMetrics analyze_flip(const CaptureView& capture, TraceSink* trace);

Assessment assess(const FlipMetrics* baseline, size_t baseline_count,
                  const FlipMetrics* check,    size_t check_count);

}  // namespace math_engine
```

### Rules for the math engine

- C++17 standard library only. No Arduino, M5 or I/O.
- **No heap allocation.** Use fixed-size buffers sized by `kMaxSamples`, because the same code runs on the device.
- Pure functions: same input, same output.
- Frame handling, filtering, onset detection, units and thresholds (OK / Marginal / Weak) **all live here.** Nobody else changes them.
- Adding a diagnostic needs no change outside `lib/math_engine`. Add it to `extras` or emit a trace and it appears in the charts.

### Mathematician's loop (no device required)

```
edit lib/math_engine/src/*.cpp
  → pio test -e native                 # unit + golden tests
  → pio run -e replay && run replay over recordings/
  → python tools/viz/...               # charts
```

---

## 6. Data

### 6.1 Device → host link (development)

USB serial, **newline-delimited JSON**. Every line has a `type` (`capture`, `log`, `status`). It's readable in a plain serial monitor and parsed by `tools/capture`. Bandwidth isn't an issue because captures are short and only sent when a flip occurs.

### 6.2 Recording format v1

One JSON file per captured flip. The device sends the sensor and capture blocks. The capture tool adds `context` and `received_at`.

```json
{
  "format": "flipper-capture",
  "version": 1,
  "received_at": "2026-12-30T14:02:11Z",
  "device":  { "firmware": "0.1.0", "sensor": "KX134" },
  "sensor":  { "range_g": 64, "counts_per_g": 512,
               "odr_hz_nominal": 3200, "odr_hz_measured": 3187.4,
               "lpf": "bypass" },
  "capture": { "trigger_index": 64, "overflow": false, "clipped": false },
  "context": { "machine_id": "twilight-zone-01", "flipper": "lower_left",
               "radius_mm": 52.0, "mount": "back-wedge-v1",
               "coil_state": "warm", "label": "baseline", "notes": "" },
  "samples": { "x": [ ... ], "y": [ ... ], "z": [ ... ] }
}
```

`label` is one of `baseline`, `check`, `known_weak` or `experiment`. Raw counts are stored, never converted values, so any later change to scaling or calibration can be re-applied.

### 6.3 Baselines on the device

- Stored as **raw captures** (about 2 KB each, 10–20 flips per flipper) in LittleFS on the internal flash, **not** as computed statistics.
- Metrics are recomputed with the current math engine when a flipper is selected. A formula update applies to every existing baseline automatically, with no data migration.
- Sizing: about 40 KB per flipper. 50 machines × 3 flippers is about 6 MB, which fits a LittleFS partition on the 16 MB flash.
- The machine list is a JSON file uploaded from the laptop. Typing machine names on the touchscreen isn't needed.

---

## 7. Device user flow (end state)

```
Home → pick machine → pick flipper → [ Record baseline | Check ]
  Record baseline: fire N times (≈15) → confirm → saved
  Check:           fire M times (≈5)  → verdict screen
                   (green OK / amber Marginal / red Weak / grey Inconclusive,
                    plus % of baseline)
Dev mode: every capture is streamed to the laptop; last-flip metrics shown
```

Only dev mode is needed for the POC.

---

## 8. Build, repository and tooling

**Framework decision:** Arduino framework via PlatformIO.

- Faster first results for a first-time firmware developer.
- SparkFun's KX134 library and most M5Stack examples target Arduino.
- No performance ceiling, because Arduino-ESP32 runs on ESP-IDF and its APIs (FreeRTOS, I2C driver, timers, NVS) can be called directly.
- Low cost to reverse. Only `src/` touches the framework, and migrating would mean rewriting the adapters only, or moving to ESP-IDF with Arduino as a component.

**Toolchain to verify at setup:** PlatformIO's official `espressif32` platform has historically lagged on Arduino-ESP32 3.x, and the community `pioarduino` platform filled the gap. Check the current state at setup, pin exact platform and library versions in `platformio.ini`, and set `-std=gnu++17` explicitly.

```
flipper-force-gauge/
├── platformio.ini          # envs: cores3, native (tests), replay (host tool)
├── README.md
├── docs/
│   ├── architecture.md
│   └── mounting.md
├── lib/
│   ├── math_engine/        # OWNER: mathematician — pure C++17
│   │   ├── include/math_engine/math_engine.h
│   │   └── src/
│   └── core/               # pure C++17 — capture, session, codec, ports
│       ├── include/core/...
│       └── src/
├── src/                    # Arduino / M5 specific
│   ├── main.cpp            # composition root
│   ├── adapters/           # kx134_accelerometer, littlefs_storage, serial_link, clock
│   └── ui/
├── test/
│   ├── test_core/
│   ├── test_math_engine/
│   └── golden/             # recordings + expected outputs (regression)
├── tools/
│   ├── replay/             # host CLI (C++)
│   ├── capture/            # Python: serial → recording files
│   └── viz/                # Python: charts
└── recordings/             # working dataset (git vs LFS: open decision)
```

### Testing

| Level | What | Where |
|---|---|---|
| Unit | Ring buffer, trigger, session state machine, codec round-trip | `pio test -e native`, CI |
| Unit | Math engine on **synthetic flips** (generated rotation with known ω, r, noise) | `pio test -e native`, CI |
| Golden | Replay a fixed set of real recordings and compare against expected outputs within tolerance. The mathematician updates expectations deliberately when the math changes. | CI |
| Boundary | `lib/` builds on the host with no Arduino headers | CI |
| Hardware | Bring-up checklist (voltage, I2C scan, sensor ID register, measured sample rate) | Manual, per milestone |

**GitLab CI:** build the firmware, run native tests and golden replay, check formatting with clang-format (C++) and ruff (Python).

---

## 9. Ownership

| Area | Owner |
|---|---|
| `lib/math_engine`, its tests, golden expectations, thresholds | Mathematician |
| `lib/core`, `src/`, `tools/`, charts, mounting procedure | Firmware / tools lead |
| Repository, CI, code standards, architecture review | Senior software engineer |

---

## 10. Milestones

| # | Milestone | Exit criteria |
|---|---|---|
| **M0** | Safety and bring-up | Port A voltage verified, sensor found on I2C, ID register read, raw samples printed, mount fit-checked and photographed |
| **M1** | Acquisition | Buffer-based sampling at target rate, measured sample rate, trigger and pre-trigger capture, NDJSON stream, capture tool saving recordings |
| **M2** | Analysis loop | Math engine skeleton with placeholder metrics (peak in-plane accel, stroke time), replay tool, charts, synthetic-flip and golden tests, CI green |
| **M3** | Repeatability and validity study | See below. **Decision gate:** is the wedge good enough, or is a 3D-printed clip needed? |
| **M4** | Math iteration | Mathematician-led. A primary metric and thresholds are chosen. |
| **M5** | On-device flow | Machine list, baseline recording, check, verdict screen, LittleFS storage |
| **M6** | Hardening | Power/battery, strain relief, enclosure or clip, volunteer instructions |

### M3 study design

1. **Repeatability.** On one flipper: mount, fire 10 times, remount, repeat 5 times. Compare the spread between mounts with the spread within a mount.
2. **Coil temperature.** Fire 10 times with the coil cold, play for about 10 minutes, then fire 10 times warm.
3. **Validity.** Flippers the seasoned player calls good vs flippers they call weak. Does the metric separate them?

---

## 11. Risks

| ID | Risk | Mitigation |
|---|---|---|
| R1 | 5 V on Port A damages the sensor | Mandatory check in §2.1 before first connection |
| R2 | Mounting variability is as large as the effect being measured (≈5–10 % from a ⅛" shift) | Record the radius with every capture; M3 repeatability gate; 3D-printed clip if needed; the math engine may be able to estimate the radius from the two in-plane axes |
| R3 | Unloaded test misses faults that only appear under load (bat slipping on shaft, worn linkage) | M3 validity study against flippers known to be weak; back-face mount keeps a ball test possible later |
| R4 | Coil temperature shifts readings, and baselines are recorded warm | M3 temperature test; record `coil_state`; protocol may need a warm-up |
| R5 | I2C bandwidth caps the sample rate | 3200 Hz is enough for stroke metrics; impact is out of scope |
| R6 | Cable pulls on or moves the sensor | Tape the cable along the bat; longer cable; strain relief in M6 |
| R7 | Math engine too slow or memory-heavy for the device | No-heap rule; CI could measure run time on the device later; a check is only a handful of flips, so the time budget is generous |

---

## 12. Open decisions

1. **Recordings in git, Git LFS, or outside the repo.** Golden recordings belong in `test/golden/` regardless. *Owner: senior engineer.*
2. **PlatformIO platform and Arduino-ESP32 version** to pin (see §8). *Owner: senior engineer.*
3. **Whether the CoreS3 Lite has a microSD slot or battery.** Neither is required for the POC. *Owner: firmware lead, at M0.*
4. **Baseline and check flip counts (N, M)** and the "Marginal" band. *Owner: mathematician, after M3.*
