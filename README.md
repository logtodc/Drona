# Project Drona Type 1

A scratch-built 101.5 mm FR4 nano quadcopter engineered around an ESP32-C3 SuperMini, MPU6050 (a 6-axis IMU sensor), and 8520 coreless brushed DC motors, paired with a custom Progressive Web App (PWA) BLE flight controller hosted by this GitHub Page.

## Project Highlights

1. **Custom Airframe & Power Stage:** Hand-built FR4 X-frame with AO3400 low-side MOSFET motor drivers, separated power/ground junctions, and a resistor-divider 1S LiPo voltage-sense line.
2. **Custom PWA Controller:** Replaced third-party BLE app limits (timers, widget caps, watermarks) with a self-hosted web interface (`controller.html`, `manifest.json`, `sw.js`) featuring live telemetry, PID/trim controls, and a Demo mode.
3. **Defensive Failsafes:** State-machine protection with a 15-second BLE disconnection grace window before automated VTOL landing, plus hardware-level IMU jerk/impact detection for immediate motor cutoff.

## Hardware Architecture

1. **Flight Computer**  
   Component: ESP32-C3 SuperMini  
   Job: BLE comms, control loop, state machine

2. **IMU Sensor**  
   Component: MPU6050 (I²C: SDA/SCL)  
   Job: Attitude & Displacement estimation

3. **Motors**  
   Component: 8520 coreless brushed motors  
   Job: Propulsion

4. **MOSFETs & Motor Pin Mapping**  
   Component: AO3400 to GPIO 3, 4, 5, 10  
   Job: Thrust and Arm control

5. **Battery Sense**  
   Component: 100kΩ Resistor divider → GPIO 0  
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
   Job: Connect/Disconnect battery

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
 ├── BLE drops → 15s grace period → Auto VTOL land
 └── IMU collision detected → Immediate Disarm

## User Manual: Drona Controller

### 1. Before you start
- **Phone:** use Chrome on Android and open the GitHub Pages link over HTTPS. Web Bluetooth does not work in other browsers.
- **Install:** use "Add to Home screen" to install it as an app. After that it works offline.
- **After an update:** reload the page twice, or clear the site data, because the installed app caches the old version.
- **Power:** never connect USB and the battery at the same time. The battery is wired to the board's 5V pad.
- **Safety:** keep props off for bench tests, and keep your hand near DISARM during the first flights.

### 2. Connecting
1. Switch the drone on with a charged 1S battery.
2. Tap **Connect** (top left) and choose **Drona**.
3. The status dot turns green and reads "connected, safe".
4. If the link drops, the page retries up to 10 times.

### 3. Top bar
- **Connect / Disconnect:** manage the Bluetooth link.
- **Tune:** open the tuning page (section 8).
- **Layout:** drag and resize widgets. Use the checkboxes to hide or show widgets, **Mirror left/right** for left-handed use, **Reset** for the default layout, and **Done** to finish.
- **Demo:** try the screen with no drone. Nothing is sent.
- **Fullscreen:** switches to full screen in landscape.

### 4. The flight screen
- **Height slider:** the VTOL target height from 1 to 5 ft. It stays where you leave it.
- **Throttle slider:** marked at 30, 50 and 80%. It stays where you leave it. The drone limits how fast throttle can rise, but throttle can drop instantly.
- **Drone graphic:** live motor output for M1–M4. During VTOL it is replaced by the hover pads (section 7).
- **Horizon:** live roll and pitch.
- **Info panel:** see section 9.
- **VTOL | ARM:** VTOL is on the left and ARM on the right.
- **Yaw slider:** turns the drone. It springs back to the centre when you let go.
- **Roll/Pitch stick:** tilts the drone. The tilt is limited to 20° by default.

### 5. Arming and disarming
1. Connect, and set the throttle to zero.
2. Tap **ARM**. The button turns into a red **DISARM**.
3. If the drone refuses, the button flips back and a message gives the reason. The drone won't arm with a low battery (under about 3.5 V at rest) or without a working sensor.
4. Tap **DISARM** at any time. The motors stop immediately. After any disarm, tap ARM again to re-arm.

**Automatic motor cut-offs:**
- no control packet for 0.3 s (link lost)
- leaning past 65°
- battery below 2.8 V for 1 s
- finishing a VTOL landing

### 6. Flying
**Manual flight:**
1. Arm, then raise the throttle slowly. The motors spin up at about 8% (idle).
2. Use the stick to tilt and the yaw slider to turn.
3. To land, lower the throttle slowly. Below about 10% the VTOL button turns grey again.

**VTOL flight (experimental):**
- **Take off:** arm with the throttle at zero, set the height slider, then tap **VTOL**. It turns red and reads TAKING OFF, then HOVER.
- **Take manual control:** touch the throttle slider. The VTOL button reads MANUAL and stays red while you fly.
- **Land:** tap **VTOL** while it's red. It turns green and reads LANDING. The drone sinks gently and disarms about 1 s after it stops sinking. Touch the throttle to cancel.
- **The height is a guess, not a measurement.** There is no height sensor. If the drone climbs or sinks on its own, nudge the hover throttle (section 7), take the throttle, or land.
- **Tilt corrections:** the roll/pitch stick and the yaw slider work in VTOL too.

### 7. Hover pads (during VTOL)
- **Arrow pad (X shape):** each tap leans the drone 0.25° that way. If it drifts right, tap the left arrow. Changes work in flight and are saved when you disarm.
- **▲ / ▼:** raise or lower the hover throttle by 1%. Use ▲ if the drone sinks or won't lift off.
- **SET:** saves your current throttle as the hover throttle. Use it during a steady manual hover.

### 8. Tune page
Everything here works only while the drone is disarmed.
- **Sliders:** Rate P, Rate D, Angle P, Idle, Max angle. Changes apply instantly. Tap **Save to drone** to keep them.
- **Gyro cal:** keep the drone still and flat.
- **Level cal (Lvl 1 | Lvl 2):**
  1. Place the drone on a flat surface and tap **Lvl 1**.
  2. Turn the drone 180° in the same spot and tap **Lvl 2**.
  3. Tap **Save to drone**.
- **Lean pad (round X):** each tap trims the lean by 0.5° and is saved. Use it to correct drift on the ground.
- **Flight data:**
  1. Tap **Fetch**.
  2. **Copy** is grey with no data, red when incomplete, and green when ready.
  3. Tap Copy when it is green and paste the CSV where you need it.
  - The log holds the last 2.2 s of the flight, saved when you disarm. A flight that ended in a reset isn't saved.

### 9. Info panel
- **Battery:** voltage and a rough percentage. The reading sags under load, so it shows lower in flight than at rest.
- **State:** ARMED or SAFE, with the reason for the last disarm.
- **Height:** the VTOL guess in cm. It is not a measurement.
- **Hover thr:** the stored hover throttle.
- **Lowest V:** the lowest raw battery reading since arming.
- **Last reset:** why the chip last restarted. BROWNOUT means the supply dipped. "Power-on" means power was fully cut.

### 10. Pre-flight checklist
1. The battery is fully charged.
2. The props are on tight and in the right direction (M1 and M3 CCW, M2 and M4 CW).
3. The connectors are fully seated.
4. Do Gyro cal and level cal on a flat surface.
5. The area is clear, and you're ready to tap DISARM.

### 11. Troubleshooting
- **Won't connect:** switch the drone off and on, close other apps using Bluetooth, and check that Bluetooth and location are on.
- **Won't arm:** read the message. Zero the throttle, charge the battery, or check the IMU.
- **Drifts on its own:** use the lean pad, then the hover pad.
- **Drone falls and the page reconnects:** check "Last reset" in the Info panel. See the battery and wiring notes.
- **Copy stays red:** tap Fetch again.
- **Old screen after an update:** reload twice or clear the site data.
