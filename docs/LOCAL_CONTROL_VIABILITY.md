# Aiper Scuba X1 — local control viability

Research notes, 2026-12-12. Device: Scuba X1 (`Scuba_X1`, SN `T1B52400866`,
firmware V2.0.0), Albert's unit, on-network as `192.168.5.14` (MAC
`10:00:3b:74:1f:ec`, Espressif Wi-Fi). Owner-authorised scan of own device.

## Verdict

**Not viable as a general local-control integration for the X1, for two
independent reasons.** Keep the cloud integration. The only path to the control
people actually want (underwater start/stop) is BLE, which is a large RE effort
the upstream integration does not attempt.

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

## The only real local path, and its cost

- **BLE GATT.** The app pairs the X1 over Bluetooth for setup, and underwater
  control is BLE via HydroComm. A local HA integration that drives the X1
  underwater would have to reverse-engineer that BLE service (characteristics,
  the AT-over-BLE framing, any pairing/crypto) and run an ESPHome BLE proxy or
  the HydroComm hardware poolside for range. Big effort, not started upstream,
  and still needs a relay in/near the water to get signal depth.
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
   project; it is not a quick add-on.
