# Project Drona Type 1

A scratch-built 101.5 mm FR4 nano quadcopter engineered around an ESP32-C3 SuperMini, MPU6050 (6-axis IMU), and 8520 coreless brushed DC motors, paired with a custom Progressive Web App (PWA) BLE flight controller hosted via GitHub Pages.

## Project Highlights

1. **Custom Airframe & Power Stage:** Hand-built FR4 X-frame with AO3400 low-side MOSFET motor drivers, separated power/ground junctions, and a resistor-divider 1S LiPo voltage-sense line.
2. **Custom PWA Controller:** Replaced third-party BLE app limits (timers, widget caps, watermarks) with a self-hosted web interface (`controller.html`, `manifest.json`, `sw.js`) featuring live telemetry, PID/trim controls, and a Demo mode.
3. **Defensive Failsafes:** State-machine protection with a 0.3s BLE link-loss grace window, tilt cutoff (>65°), IMU collision/jerk detection, and low-voltage protection to prevent uncontrolled flight or hardware damage.

## Hardware Architecture

1. **Flight Computer**  
   Component: ESP32-C3 SuperMini  
   Job: BLE comms, control loop, state machine

2. **IMU Sensor**  
   Component: MPU6050 (I²C: SDA/SCL)  
   Job: Attitude & displacement estimation

3. **Motors**  
   Component: 8520 coreless brushed motors  
   Job: Propulsion

4. **MOSFETs & Motor Pin Mapping**  
   Component: AO3400 to GPIO 3, 4, 5, 10  
   Job: Thrust and arm control

5. **Battery Sense**  
   Component: 100kΩ resistor divider → GPIO 0  
   Job: Battery voltage reading & charge estimation

6. **Battery**  
   Component: 1S LiPo cell  
   Job: Powering entire circuit

7. **Frame**  
   Material: FR4 fiberglass  
   Job: Mounting point for all subsystems

8. **Charging System**  
   Component: TP4056 module  
   Job: Charge the LiPo battery

9. **Connectors**  
   Component: JST 2.0 2-pin plugs  
   Job: Connect/disconnect battery

## Controller & Repository Layout

1. **`controller.html`** — Flight Controller
2. **`manifest.json`** — PWA metadata and install configuration
3. **`sw.js`** — Service worker for offline resilience
4. **`icon-192.png`** — App icon (192×192)
5. **`icon-512.png`** — App icon (512×512)
6. **`icon-maskable-512.png`** — Maskable app icon (512×512)

## Failsafe State Machine

```text
ARMED / FLIGHT
 ├── BLE drops → 0.3s grace period → Motor cutoff / Auto-disarm (or VTOL failsafe if enabled)
 ├── Tilt > 65° → Immediate motor cutoff
 └── IMU collision detected → Immediate Disarm
```

*(Note: Verify this matches your firmware's automatic cut-offs listed in the manual below.)*

---

## User Manual: Drona Controller

### 1. Setup & Safety
* **Browser / App:** Open the GitHub Pages HTTPS link in **Chrome on Android** (required for Web Bluetooth). Tap **Add to Home screen** for offline use. After an update, reload twice or clear site data to bypass the cache.
* **Power warning:** **Never connect USB and the battery at the same time** (the battery is wired to the board's 5V pad).
* **Bench safety:** Remove props for bench tests. Keep a finger near **DISARM** on early flights.

### 2. Connecting & Top Bar
1. Power on the drone with a charged 1S battery.
2. Tap **Connect** (top left) → select **Drona**. The dot turns green (`connected, safe`). Auto-retries up to 10 times on drop.

* **Tune:** Open tuning/calibration (disarmed only).
* **Layout:** Drag/resize/toggle widgets, **Mirror left/right**, **Reset**, or **Done**.
* **Demo:** Simulate the UI with no drone connected.
* **Fullscreen:** Landscape full-screen toggle.

### 3. Flight Screen Controls
* **Height / Throttle sliders:** Stay where set. Height sets the VTOL target (1–5 ft). Throttle rises at a limited rate but drops instantly.
* **Drone graphic:** Live M1–M4 motor output (swaps to **hover pads** during VTOL).
* **Horizon / Info panel:** Live roll/pitch, battery, state, hover throttle, lowest voltage, and last reset reason.
* **VTOL | ARM:** Left = VTOL, Right = ARM/DISARM.
* **Yaw / Roll-Pitch:** Yaw springs back to center; Roll/Pitch defaults to a 20° tilt limit.

### 4. Arming & Automatic Cut-offs
1. Connect with throttle at **0%**, then tap **ARM** (turns into red **DISARM**).
2. Arming is blocked if battery is below **~3.5 V** (rest) or the IMU fails.
3. Tap **DISARM** anytime for instant stop.

**Automatic motor cut-offs:**
* No control packet for **0.3 s** (link lost)
* Tilt past **65°** (added in latest update)
* IMU collision / jerk detection
* Battery below **2.8 V** for **1 s**
* Completion of a VTOL landing

### 5. Flying
* **Manual:** Arm → slowly raise throttle (motors idle at ~8%). Use Roll/Pitch and Yaw to steer. Lower throttle to land (VTOL button resets to grey below ~10%).
* **VTOL (experimental):** Arm at 0% throttle → set height → tap **VTOL** (`TAKING OFF` → `HOVER`). Tap **VTOL** again while red to land (`LANDING` → disarms ~1 s after settling). Touch the throttle slider anytime to take manual control (`MANUAL`).
  * *Note:* There is **no height sensor**—height is estimated. Adjust hover throttle manually if it climbs or sinks.
* **Hover pads (during VTOL):**
  * **X arrow pad:** 0.25° lean trim per tap (tap opposite to drift; saves on disarm).
  * **▲ / ▼:** Adjust hover throttle by ±1%.
  * **SET:** Save current throttle as hover throttle during a steady manual hover.

### 6. Tune Page (Disarmed Only)
* **PID / Limits:** `Rate P`, `Rate D`, `Angle P`, `Idle`, `Max angle` apply instantly—tap **Save to drone** to persist.
* **Gyro cal:** Place drone flat and still, then run.
* **Level cal:** Place flat → **Lvl 1** → rotate 180° in place → **Lvl 2** → **Save to drone**.
* **Lean pad (round X):** 0.5° ground-drift trim per tap (auto-saved).
* **Flight data:** Tap **Fetch** → once **Copy** turns **green** (grey = empty, red = incomplete), copy the CSV. Stores the last **2.2 s** of flight on disarm (lost on brownout/reset).

### 7. Info Panel Reference
* **Battery / Lowest V:** Live voltage (sags under load) and lowest raw reading since arming.
* **State:** `ARMED` or `SAFE`, plus last disarm reason (including link loss, tilt cutoff, or collision).
* **Height / Hover thr:** Estimated VTOL height (cm) and saved hover throttle.
* **Last reset:** `BROWNOUT` = supply dipped; `Power-on` = full power cycle.

### 8. Pre-Flight Checklist
1. Battery fully charged; connectors fully seated.
2. Props tight and correctly oriented (**M1, M3: CCW** | **M2, M4: CW**).
3. Gyro cal and Level cal completed on a flat surface.
4. Area clear; finger ready on **DISARM**.

### 9. Troubleshooting
* **Won't connect:** Power-cycle drone, close other BLE apps, enable Bluetooth & Location.
* **Won't arm:** Check status message (zero throttle, charge battery, or check IMU).
* **Drifts:** Adjust Lean pad first, then Hover pad.
* **Falls & reconnects:** Check **Last reset** for `BROWNOUT` and inspect battery/wiring.
* **Copy stays red / Old UI:** Tap **Fetch** again / reload twice or clear site data.
