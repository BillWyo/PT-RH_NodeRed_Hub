# PT-RH_NodeRed_Hub — Automated Development Guide

## Version History

| Version | Date | Changes |
|---|---|---|
| 1.0 | 2026-05-05 | Initial template — plan, MQTT spec, 7-phase workflow |

---

## Project Idea

Receive barometric pressure (P), ambient temperature (T), and relative humidity (RH) from multiple ESP32_PTH sensor nodes over WiFi via MQTT. Aggregate and display all three channels as live time-series charts in a Node-RED dashboard running on a laptop or Raspberry Pi.

---

## Plan

1. Define the MQTT topic structure and JSON payload format used by all sensor nodes.
2. Modify the ESP32_PTH firmware to connect to WiFi and publish P/T/RH readings to the MQTT broker every 2 seconds.
3. Install and configure a Mosquitto MQTT broker on the hub laptop/RPi.
4. Install Node-RED on the hub machine with the dashboard and chart packages.
5. Build a Node-RED flow: subscribe to MQTT topics → parse JSON → feed three time-series charts (P, T, RH).
6. Test end-to-end with one ESP32_PTH node; confirm live data appears in the dashboard.
7. Extend to multiple sensor nodes; add per-device labeling to the charts.
8. *(Future)* Add Wunderground forecast and weather alert panel to the dashboard.

---

## Architecture

```
  ESP32_PTH node 1  ──┐
  ESP32_PTH node 2  ──┤──► WiFi ──► Mosquitto broker ──► Node-RED flow ──► Dashboard charts
  ESP32_PTH node N  ──┘              (hub laptop/RPi)      P / T / RH vs. time
```

---

## MQTT Specification

### Topic structure

```
pth/<device-id>
```

`<device-id>` is a short unique string defined per node in the firmware (e.g. `node-01`, `node-02`).

### Payload — JSON, published every 2 seconds

```json
{
  "device": "node-01",
  "P":  12.40,
  "T":  71.6,
  "RH": 33.0
}
```

| Field | Unit | Source |
|---|---|---|
| `P` | PSI | BMP280 |
| `T` | °F | DHT11 |
| `RH` | % | DHT11 |

> **Note:** BMP280 also provides a second temperature reading. It is omitted from the MQTT payload; DHT11 T is the primary ambient temperature. Retain BMP280 temperature in local serial output for diagnostics.

---

## Phase 1 — Modify ESP32_PTH Firmware: Add WiFi + MQTT

The existing ESP32_PTH firmware reads sensors and displays locally. This phase adds WiFi connectivity and MQTT publishing.

**Libraries to add in `platformio.ini`:**
```ini
lib_deps =
    adafruit/DHT sensor library@^1.4.6
    adafruit/Adafruit BMP280 Library@^2.6.8
    adafruit/Adafruit SSD1306@^2.5.15
    adafruit/Adafruit GFX Library@^1.11.9
    knolleary/PubSubClient@^2.8
```

**`src/main.cpp` additions:**

```cpp
#include <WiFi.h>
#include <PubSubClient.h>

#define DEVICE_ID    "node-01"          // unique per node
#define WIFI_SSID    "your-ssid"
#define WIFI_PASS    "your-password"
#define MQTT_HOST    "192.168.x.x"      // broker IP on local network
#define MQTT_PORT    1883
#define MQTT_TOPIC   "pth/" DEVICE_ID

WiFiClient   wifiClient;
PubSubClient mqtt(wifiClient);

void connectWiFi() {
  WiFi.begin(WIFI_SSID, WIFI_PASS);
  while (WiFi.status() != WL_CONNECTED) delay(500);
}

void connectMQTT() {
  while (!mqtt.connected()) {
    mqtt.connect(DEVICE_ID);
    delay(500);
  }
}

// Inside loop(), replace Serial.printf with:
void publishReadings(float P, float T, float RH) {
  if (!mqtt.connected()) connectMQTT();
  char payload[80];
  snprintf(payload, sizeof(payload),
           "{\"device\":\"%s\",\"P\":%.2f,\"T\":%.1f,\"RH\":%.1f}",
           DEVICE_ID, P, T, RH);
  mqtt.publish(MQTT_TOPIC, payload);
}
```

**Setup additions:**
```cpp
connectWiFi();
mqtt.setServer(MQTT_HOST, MQTT_PORT);
```

> [!WARNING]
> **PERMISSION REQUESTED** — Tool: `PowerShell` — Compile and upload modified firmware

```powershell
& "C:\Users\johan\.platformio\penv\Scripts\pio.exe" run --target upload
```

**Verify:** Serial monitor should show WiFi connected and MQTT publish succeeding. OLED display continues to show local readings unchanged.

---

## Phase 2 — Mosquitto MQTT Broker

Install and run Mosquitto on the hub laptop or Raspberry Pi.

### Windows

```powershell
winget install EclipseFoundation.Mosquitto
```

Default config allows local connections. To allow remote ESP32 nodes, edit `C:\Program Files\Mosquitto\mosquitto.conf`:

```
listener 1883
allow_anonymous true
```

Start the broker:
```powershell
net start mosquitto
```

### Raspberry Pi / Linux

```bash
sudo apt install mosquitto mosquitto-clients
sudo systemctl enable mosquitto
sudo systemctl start mosquitto
```

Add to `/etc/mosquitto/mosquitto.conf`:
```
listener 1883
allow_anonymous true
```

**Verify:** On the hub machine, subscribe to all PTH topics and confirm data arrives when a node is running:
```bash
mosquitto_sub -h localhost -t "pth/#" -v
```

Expected output (once per 2 s per node):
```
pth/node-01 {"device":"node-01","P":12.40,"T":71.6,"RH":33.0}
```

---

## Phase 3 — Node-RED Installation

### Windows or Raspberry Pi

```bash
npm install -g --unsafe-perm node-red
npm install -g node-red-dashboard
```

Start Node-RED:
```bash
node-red
```

Open the editor: [http://localhost:1880](http://localhost:1880)
Open the dashboard: [http://localhost:1880/ui](http://localhost:1880/ui)

> **Raspberry Pi note:** Use `sudo npm install -g` and configure Node-RED as a systemd service for auto-start on boot.

---

## Phase 4 — Node-RED Flow: MQTT → Charts

### Node palette required

| Package | Nodes used |
|---|---|
| `node-red-dashboard` | `ui_chart`, `ui_group`, `ui_tab` |
| Built-in | `mqtt in`, `json`, `function` |

### Flow structure (per sensor channel)

```
[mqtt in]  →  [json]  →  [function: extract P]  →  [ui_chart: Pressure]
                      →  [function: extract T]  →  [ui_chart: Temperature]
                      →  [function: extract RH] →  [ui_chart: Humidity]
```

### MQTT input node settings

| Setting | Value |
|---|---|
| Server | `localhost:1883` |
| Topic | `pth/#` |
| Output | `auto-detect (parsed JSON)` or use a `json` node downstream |

### Function nodes

**Extract Pressure:**
```javascript
return { payload: msg.payload.P, topic: msg.payload.device };
```

**Extract Temperature:**
```javascript
return { payload: msg.payload.T, topic: msg.payload.device };
```

**Extract Humidity:**
```javascript
return { payload: msg.payload.RH, topic: msg.payload.device };
```

Setting `msg.topic` to `device` causes the chart to display a separate series per node automatically.

### Chart node settings (same for all three)

| Setting | Value |
|---|---|
| Type | `Line chart` |
| X-axis | `Timestamp` |
| X-axis label | `Last 30 min` |
| Legend | `Show` |
| Interpolate | `Linear` |

### Dashboard layout

| Tab | Group | Chart |
|---|---|---|
| PT-RH Hub | Pressure | P (PSI) vs. time |
| PT-RH Hub | Temperature | T (°F) vs. time |
| PT-RH Hub | Humidity | RH (%) vs. time |

Export the completed flow as `flows.json` and commit it to the repository.

---

## Phase 5 — End-to-End Test

1. Start Mosquitto broker on hub machine.
2. Start Node-RED on hub machine; open dashboard at `http://localhost:1880/ui`.
3. Power one ESP32_PTH node with WiFi credentials and broker IP set correctly.
4. Confirm: node connects to WiFi → MQTT publish succeeds → data appears in all three charts within 2 seconds.
5. Check serial monitor on the ESP32 for any MQTT reconnect loops.

**Common issues:**

| Symptom | Likely cause | Fix |
|---|---|---|
| Node connects WiFi but not MQTT | Firewall blocking port 1883 | Open port 1883 or disable firewall for local subnet |
| Chart shows data for one series only | Topic wildcard not matching | Verify broker `allow_anonymous true` and listener on 0.0.0.0 |
| MQTT disconnect every ~60 s | PubSubClient keep-alive timeout | Call `mqtt.loop()` inside the main loop |
| No data in chart after restart | Node-RED chart buffer cleared | Expected — historical data is not persisted by default |

---

## Phase 6 — Multiple Sensor Nodes

1. Flash each additional ESP32_PTH node with a unique `DEVICE_ID` (e.g. `node-02`, `node-03`).
2. All nodes publish to `pth/<device-id>` — the single `pth/#` subscription in Node-RED receives all of them.
3. Each device appears as a separate series on each chart (driven by `msg.topic = device`).
4. No Node-RED flow changes required to add nodes.

---

## Phase 7 — Wunderground Integration *(Future)*

After the P/T/RH display is stable:

- Obtain a Wunderground Personal Weather Station API key.
- Add a Node-RED `http request` node polling the Wunderground API on a 5-minute interval.
- Parse the response and add a fourth dashboard panel showing:
  - Current conditions (icon + description)
  - Forecast (next 3 periods)
  - Active weather alerts (if any)

---

## Automated Skills Workflow

The same Claude Code skills used for PlatformIO projects apply to the ESP32_PTH firmware modifications in Phase 1.

| Step | Command | What it does |
|---|---|---|
| Modify firmware | Edit `src/main.cpp` | Add WiFi + MQTT code |
| Compile + upload | `/pio deploy` | Build, flash, open serial monitor |
| Push firmware changes | `/github push` | Commit and push to ESP32_PTH repo |

Node-RED flow development is done in the browser editor at `http://localhost:1880`. Export the flow JSON and commit it to this repository via `/github push`.

---

## Key Facts

| Item | Value |
|---|---|
| Hub software | Mosquitto 2.x + Node-RED 3.x |
| MQTT broker port | 1883 |
| MQTT topic pattern | `pth/<device-id>` |
| Payload format | JSON — `{device, P, T, RH}` |
| Publish interval | 2 seconds |
| Node-RED dashboard URL | `http://localhost:1880/ui` |
| Node-RED editor URL | `http://localhost:1880` |
| GitHub repo | https://github.com/BillWyo/PT-RH_NodeRed_Hub |
| ESP32_PTH repo | https://github.com/BillWyo/ESP32_PTH |
| PlatformIO CLI | `C:\Users\johan\.platformio\penv\Scripts\pio.exe` |

---

## Checklist

- [ ] MQTT topic structure and payload format agreed
- [ ] ESP32_PTH firmware updated with WiFi + MQTT (Phase 1)
- [ ] Firmware compiles and uploads successfully
- [ ] Node publishes to broker — confirmed with `mosquitto_sub`
- [ ] Mosquitto installed and running on hub machine (Phase 2)
- [ ] Node-RED installed with dashboard package (Phase 3)
- [ ] Flow built: MQTT → JSON → 3 charts (Phase 4)
- [ ] End-to-end test passed with one node (Phase 5)
- [ ] Multi-node test passed with two or more nodes (Phase 6)
- [ ] `flows.json` exported and committed to repo
- [ ] Template document committed to repo
- [ ] *(Future)* Wunderground panel added (Phase 7)
