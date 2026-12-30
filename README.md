# Intro to Drona Type 1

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
