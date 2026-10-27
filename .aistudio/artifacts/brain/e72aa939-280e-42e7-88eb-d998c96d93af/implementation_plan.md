# Smart Safety Helmet — Live Telemetry Console & Reader View

A self-contained, single-page industrial telemetry dashboard and technical documentation reader for an ESP32-S3 Smart Safety Helmet, pairing a dark slate 2x2 executive analytics aesthetic with strict Firebase Realtime Database (`helmet/live`) streaming and a client-side Demo simulator.

## User Review & Critical Decisions

> [!IMPORTANT]
> The following architectural and UX choices have been aligned based on your preferences and the reference specification:

- **Confirmed Decision 1 — Default Startup Mode**: Launches in **Demo Mode** by default with 60 seconds of prefilled telemetry history and a visible amber `DEMO DATA` indicator so the 2x2 console is immediately alive upon opening, while allowing one-click switching to **Live Mode** (which strictly listens to Firebase RTDB and never synthesizes fallback values).
- **Confirmed Decision 2 — Custom SVG & Canvas Chart Engine**: Uses custom high-DPI SVG and HTML5 Canvas rendering for all four visualizations (pill-shaped stacked bars, gradient spline with area fill, concentric safety limit rings, and layered proximity stream chart with vertical Min/Avg markers) to match the reference visual style without external chart library bloat.
- **Confirmed Decision 3 — Standard Industrial Safety Thresholds in `CONFIG`**: Pre-configured in the top `CONFIG` block with `IMPACT_G: 2.5`, `TILT_DEG: 45` (sustained for 3s), `TEMP_MAX: 38`, `GAS_CLEAN_KOHM: 100`, `GAS_BAD_KOHM: 25`, `WARN_CM: 120`, and `DANGER_CM: 50`.

---

## 1. Overview & Core Concept

- **What It Does**: Displays real-time wearable safety telemetry from an ESP32-S3 industrial helmet equipped with an MPU6500 6-axis IMU, BME688 environmental/gas sensor, and front/rear LiDAR sensor, alongside a built-in **Reader View** that documents the hardware, architecture, alert logic, and project scope.
- **Target Audience / Persona**: Industrial safety supervisors, control room operators, and engineering evaluators inspecting live helmet telemetry on a desktop monitor or wall-mounted TV display.
- **Key Value**: Combines instant glanceability from a distance (lightweight large numerals, semantic three-color data encoding, and zero visual clutter) with strict telemetry integrity in Live mode and a self-running showcase in Demo mode.

---

## 2. User Experience & Visual Design

- **Key User Flows**:
  1. **Instant Demo Inspection**: Opening the page renders the 2x2 Console in Demo mode with 60 seconds of smooth historical data, updating at 1 Hz and injecting a realistic anomaly every ~25 seconds (impact spike, approaching obstacle, or VOC gas drop) that triggers the slim red alert banner and ring threshold highlights.
  2. **Live RTDB Telemetry Streaming**: Clicking `Live` in the header segmented control tears down the Demo generator, clears rolling buffers, and attaches a modular Firebase v10 `onValue` listener to `helmet/live`. Before the first packet arrives, readouts display `--` and the connection pill reads `Waiting for helmet...`. If no update arrives for 5 seconds (measured by local receive time), the status pill transitions to `No signal`.
  3. **Series Switching & Threshold Monitoring**: Within the **Environment** card, clicking the `Temp | Humidity | Pressure | Gas` pill tabs smoothly transitions the 60-second spline curve and top-right live readout.
  4. **Console ↔ Reader View Swap**: Clicking the header `Console / Reader` swap button smoothly transitions between the 2x2 telemetry grid and the single-column technical documentation page, syncing the active state with `location.hash` (`#console` or `#reader`) for direct linking.

- **Visual Identity & Theme**:
  - *Aesthetic Direction*: Minimalist dark slate analytics console inspired by precision executive telemetry cards—subtle diagonal surface gradients, faint hairline borders, rounded pill geometry, and zero heavy gridlines.
  - *Color Palette & Mood*:
    - Page Canvas (`--bg-page`): `#1a1e23`
    - Card Surface (`--bg-card`): `linear-gradient(135deg, #2b333b 0%, #22282e 100%)` with `1px solid rgba(255, 255, 255, 0.05)` and `10px` border radius
    - Primary Text (`--text-main`): `#E9EEF3`
    - Muted Text (`--text-muted`): `#7C8794`
    - Three Data Colors: Amber `#F4B860`, Light Blue `#87B0CA`, Steel Blue `#4A7288`
    - Alert Accent (`--danger`): `#E8685C` (reserved strictly for active alert banners, danger markers, and safety limit rings exceeding 85%)
  - *Typography & Hierarchy*: System sans-serif stack (`Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, sans-serif`) with `tabular-nums` for all live metrics. Card titles are `12px–13px` semibold white (`#E9EEF3`), axis labels/legends/captions are `9px–11px` muted (`#7C8794`), and hero readouts use a clean light weight (`300`).
  - *Component Styling & Layout*: Full-viewport flex/grid architecture on desktop (`> 900px`) featuring a compact header, conditional slim alert banner, and a balanced `2x2` card grid that collapses cleanly into a single vertical column below `900px`.

- **Interactive Feedback & Motion**:
  - Smooth `300ms–500ms` cubic-bezier transitions on SVG ring stroke offsets, bar heights, and numeric readouts.
  - Full compliance with `@media (prefers-reduced-motion: reduce)` to disable non-essential animations when requested by the operating system.

---

## 3. Key Product Decisions & Trade-Offs

- **Decision 1: Strict Separation Between Live RTDB and Demo Mode**
  - *Chosen Approach*: Maintain mutually exclusive lifecycle controllers for `Live` and `Demo` modes. Switching modes immediately unsubscribes the active listener/timer and resets the 60-second memory buffer.
  - *Why*: Prevents synthetic demo numbers from ever contaminating real hardware tests or misleading operators when the ESP32-S3 disconnects.
  - *Alternatives Considered*: Automatic fallback from Live to Demo on timeout—rejected because it violates strict hardware observability requirements.

- **Decision 2: Self-Contained Single-File Architecture with Top `CONFIG` Block**
  - *Chosen Approach*: Deliver the complete HTML, CSS, SVG/Canvas chart renderers, Firebase v10 modular ESM integration, and Reader View copy inside a single standalone `index.html` governed by a clearly documented `CONFIG` constant at the top of the script.
  - *Why*: Allows zero-build portability while running seamlessly on port 3000 in the preview environment.

---

## 4. Technical Architecture & Data Strategy *(Technical Reference)*

- **Architecture & Component Diagram**:

```
┌────────────────────────────────────────────────────────────────────────────┐
│                        TOP-LEVEL CONFIG BLOCK (JS)                         │
│  • firebaseConfig & DB_PATH ("helmet/live")                                │
│  • Thresholds (IMPACT_G, TILT_DEG, TEMP_MAX, GAS_CLEAN_KOHM, WARN/DANGER)  │
│  • Reader View Content & [PLACEHOLDERS]                                    │
└───────────────────┬────────────────────────────────────┬───────────────────┘
                    │                                    │
       ┌────────────▼─────────────┐         ┌────────────▼─────────────┐
       │   LIVE RTDB CONTROLLER   │         │  DEMO 1Hz SYNTHESIZER    │
       │  • Firebase v10 ESM CDN  │         │  • 60s History Prefill   │
       │  • onValue(ref(db,path)) │         │  • Sine/Walk + ~25s      │
       │  • 5s Local Watchdog     │         │    Anomaly Injector      │
       └────────────┬─────────────┘         └────────────┬─────────────┘
                    └─────────────────┬──────────────────┘
                                      ▼
┌────────────────────────────────────────────────────────────────────────────┐
│                   60-SECOND ROLLING TELEMETRY BUFFER                       │
│  • Computes |a| (g), Pitch/Roll (deg), 4s Motion Buckets (14 bars),        │
│    10s Peak Impact, Window Min/Avg LiDAR, & 3s Sustained Tilt Timer        │
└─────────┬────────────────────────────────────────────────────────┬─────────┘
          │                                                        │
          ▼ (#console)                                             ▼ (#reader)
┌─────────────────────────────────────────┐    ┌─────────────────────────────┐
│           LIVE CONSOLE VIEW             │    │         READER VIEW         │
│ ┌─────────────────────────────────────┐ │    │ • Sticky Desktop TOC        │
│ │ Header: Brand | Pill | Mode | Swap  │ │    │ • 10 Structured Sections    │
│ ├─────────────────────────────────────┤ │    │ • Hardware Cards (ESP32-S3, │
│ │ Conditional Slim Red Alert Banner   │ │    │   MPU6500, BME688, LiDAR)   │
│ ├──────────────────┬──────────────────┤ │    │ • Inline SVG Architecture   │
│ │ 1. Motion/Impact │ 2. Environment   │ │    │   Pipeline Diagram          │
│ │ (14 Pill Bars +  │ (Gradient Spline │ │    │ • Dynamic Thresholds Table  │
│ │  |a|,Pitch,Roll) │  + 4 Pill Tabs)  │ │    │   bound to CONFIG           │
│ ├──────────────────┼──────────────────┤ │    └─────────────────────────────┘
│ │ 3. Safety Limits │ 4. Proximity     │ │
│ │ (3 SVG Rings +   │ (Layered Area +  │ │
│ │  Right Legend)   │  Min/Avg Markers)│ │
│ └──────────────────┴──────────────────┘ │
└─────────────────────────────────────────┘
```

- **Data Model & State**:
  - **Incoming Packet Schema**: `{ imu: { ax, ay, az, gx, gy, gz }, env: { temp, hum, pres, gas }, lidar: { front, rear? } }`.
  - **Derived Telemetry**:
    - Acceleration Magnitude: $|a| = \sqrt{a_x^2 + a_y^2 + a_z^2}$ (in $g$)
    - Pitch: $\text{atan2}(-a_x, \sqrt{a_y^2 + a_z^2}) \times \frac{180}{\pi}$, Roll: $\text{atan2}(a_y, a_z) \times \frac{180}{\pi}$
    - Gyro Rate Magnitude: $\sqrt{g_x^2 + g_y^2 + g_z^2}$ (in $\text{deg/s}$)
    - 14 Time Buckets (~4 seconds each): Tracks bucket average $|a|$ (Amber `#F4B860`) and peak-above-average delta (Light Blue `#87B0CA`).
    - Safety Limit Ratios (0–100%): Heat (`temp / TEMP_MAX`), Air pollution index derived from `(GAS_CLEAN_KOHM - gas) / (GAS_CLEAN_KOHM - GAS_BAD_KOHM)`, and Impact (`peak10s_g / IMPACT_G`).

- **Interactive Component & State Mapping**:
  - **Mode Segmented Control (`[ Live | Demo ]`)**: Switches active data source, clears buffers, resets alert state, updates the header connection pill (`Live - connected` / `Waiting for helmet...` / `No signal` / `Demo`), and shows/hides the persistent `DEMO DATA` badge.
  - **View Swap Button (`Console / Reader`) & Hash Router**: Listens to button clicks and `window.onhashchange` (`#console` vs `#reader`) to toggle views with a smooth fade/slide transition.
  - **Environment Series Pill Tabs (`Temp | Humidity | Pressure | Gas`)**: Updates active series state, rescales the 60-second spline path and area fill, and updates the top-right unit readout.
  - **Client-Side Alert Evaluator**: Evaluates all 5 conditions on each tick (Impact $\ge \text{IMPACT\_G}$, $|\text{pitch}|$ or $|\text{roll}| > \text{TILT\_DEG}$ continuously for $3\text{s}$, Front LiDAR $< \text{DANGER\_CM}$, Temp $> \text{TEMP\_MAX}$, and Gas $< \text{GAS\_BAD\_KOHM}$) and reveals or auto-clears the `aria-live="polite"` red alert banner.
