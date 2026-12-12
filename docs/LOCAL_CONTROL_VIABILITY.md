# Aiper Scuba X1 — local control viability

Research notes, 2026-12-12. Device: Scuba X1 (`Scuba_X1`, SN `T1B52400866`,
firmware V2.0.0), Albert's unit, on-network as `192.168.5.14` (MAC
`10:00:3b:74:1f:ec`, Espressif Wi-Fi). Owner-authorised scan of own device.

## Verdict

**Not viable as a general local-control integration for the X1, for two
independent reasons.** Keep the cloud integration. The only path to the control
people actually want (underwater start/stop) is BLE. The X1 does advertise
connectable BLE while docked (HA sees it today), but at a marginal −87 dBm and
with an undocumented GATT — so it is a reverse-engineering project, not an
add-on, and still needs a poolside relay to reach the robot in the water.

## Why the cloud integration works the way it does

`api_commands.py` + `api_mqtt.py`: every command is an **AT string**
(`AT+AUTO=`, `AT+MODE=`, `AT+WORKMODE=`, `AT+CPATH=`) wrapped as
`{"sn", "timeZone", "cmd"}` JSON, published to an **AWS IoT MQTT** "downChan"
topic, acked on "upChan". Some settings also go via the Aiper REST API
(AES-CBC body, RSA-wrapped key). Both are cloud. There is no LAN transport in
the codebase.

## What the robot exposes locally (docked, out of water)

Full TCP/UDP sweep of `192.168.5.14`:

| Port | Service | What it is |
|------|---------|-----------|
| 23/tcp | telnet | Prompts `login_user:` — auth-gated debug/serial console. Not probed further. |
| 80/tcp | `O.O Web Server` | Firmware OTA upload page only (`系统升级` = "system upgrade"): POSTs `MCU.bin` / `Sensor.bin` to `/ota`, plus a Wi-Fi OTA. **No control or status API.** |
| 22222/tcp | unknown | Open, no banner on a bare connect. Not probed further. |

No mDNS (5353), no SSDP (1900), no other UDP responders. So on Wi-Fi the robot
offers firmware flashing + a locked console, nothing that reads state or drives
a clean.

## The blocker that kills it regardless

The X1 cleans **underwater**, and Wi-Fi does not pass through water — it drops
off the network the moment it submerges. Confirmed from HA's router tracker:
the Wi-Fi client went `not_home` at 09:05 when it entered the pool and only came
back at 19:30 on the charger. So even a perfect local API would only reach the
robot while it is docked and dry — exactly when you don't need to command it.
Underwater control is why Aiper sells the **HydroComm Pro** base station (a
BLE-to-surface relay); the robot itself talks **BLE** to that base, not Wi-Fi.

## BLE — confirmed present, but not a shortcut

The X1 **actively advertises connectable BLE while docked**, and HA already
receives it today. From the Bluetooth integration's advertisement history:

| Field | Value |
|-------|-------|
| Name | `Aiper-Scuba X1-T1B52400866` |
| BLE address | `10:00:3B:74:1F:EE` (the Wi-Fi MAC `…1F:EC` + 2, as ESP32 assigns) |
| `connectable` | `true` |
| Heard by | the living-room Apollo MSR-2 ESPHome BT proxy (`74:4D:BD:F8:FF:72`) |
| RSSI | **−87 dBm** |
| Service UUIDs / manufacturer data | **none in the advertisement** |

Read that carefully — it is presence, not a control path:

- **Signal is marginal.** −87 dBm is near the floor; a reliable GATT connection
  wants roughly > −75 dBm. Only the living-room proxy hears it at all; the other
  four (bathroom, bedroom, kitchen, fridge) hear nothing. The dock is outside in
  `alfresco`, every proxy is indoors. A BT proxy **in range of the pool dock** is
  a prerequisite before anything can hold a connection.
- **The advertisement is bare.** No service UUIDs, no manufacturer data — the
  GATT services (and therefore the control/AT-over-BLE characteristics) only
  appear after connecting. Nothing is documented; it all has to be dumped and
  reverse-engineered. No HA integration, the cloud `aiper` one included, speaks
  this GATT.
- **Still docked-only without hardware help.** BLE advertises only while docked
  and dry, same as Wi-Fi. Underwater control needs a relay in/near the water —
  that is exactly what Aiper's **HydroComm Pro** base station is (a BLE-to-surface
  relay). A poolside ESPHome BT proxy gets you docked-range BLE, not underwater.

So BLE is the **only** route to underwater control, but it is a project, not an
add-on: (a) put a BT proxy within ~−75 dBm of the dock, (b) RE the GATT service,
(c) for underwater, add a relay in/near the water.

### How Aiper does underwater: acoustic, not RF

Confirmed from Aiper's own X1 HydroComm setup/troubleshooting page: the
**HydroComm** buoy carries an **acoustic (sonar-style) transducer** that talks to
the submerged robot by **sound through the water** — the one medium 2.4 GHz
cannot cross. The buoy then bridges to the app over normal 2.4 GHz Wi-Fi / BLE in
air. Full chain:

> robot ⟷ **acoustic** ⟷ surface buoy ⟷ **Wi-Fi / BLE** ⟷ app

This is why the buoy only floats on the surface with no cable down to the robot:
the water leg is acoustic, not wired and not RF. The acoustic link is inherently
**low-bandwidth** — it carries live status, alerts and stop/direction commands
only, never video or a live map. Aiper publishes no frequency, range or data
rate for it.

Implication: there is **no hobbyist shortcut to underwater control**. Reverse-
engineering a proprietary acoustic protocol and building a matching transducer is
a far harder project than BLE GATT RE, so **HydroComm is the only practical
underwater link**. This does not change the docked-BLE finding above — that route
is unaffected; it is simply still docked-only.

### Also present, lower value

- **Telnet (23) / port 22222.** Possible local AT console, but auth-gated
  (`login_user:`) and unverified — and still Wi-Fi, so docked-only. Low value:
  docked-only control is no better than the cloud integration already gives.

## Recommendation

1. Keep the cloud integration (kmich/ha-aiper) — it is the supported path and
   works for status + docked settings.
2. Don't build a Wi-Fi local integration: the robot has no local control API and
   is offline whenever it is in the pool.
3. If underwater local control is genuinely wanted later, the only route is BLE
   RE + a poolside relay (ESPHome BT proxy or HydroComm). Scope it as its own
   project; it is not a quick add-on. Concrete first experiment: put an ESPHome
   BT proxy near the pool dock to pull the X1's RSSI above ~−75 dBm (it is −87
   from indoors today), then dump its GATT services while docked to see what the
   control characteristics look like. That is the cheapest way to learn whether
   the RE is tractable before committing to it.
