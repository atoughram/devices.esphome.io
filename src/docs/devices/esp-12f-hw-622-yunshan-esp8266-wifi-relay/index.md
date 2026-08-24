---
title: "ESP-12F HW-622 Yunshan ESP8266 WiFi Relay"
date-published: 2026-08-23
type: relay
standard: global
board: esp12e
---

The Yunshan ESP-12F (HW-622) is an ESP8266 development board featuring an onboard 7–30 V DC power supply, a 250 V / 10 A relay output, and a single opt-isolated input channel. These boards are readily available on AliExpress.

![HW-622 Pinout & Overview](hw-622.jpg)

## Pinout & Hardware Reference

* **Relay Output:** `GPIO4` (Active High)
* **Optoisolated Input:** `GPIO5`
* **Onboard LED:** `GPIO2` (Active Low)

## Basic Configuration

```yaml
esphome:
  name: yunshan-relay

esp8266:
  board: esp12e

wifi:
  ssid: "Your_SSID"
  password: "Your_Password"

logger:

api:

ota:

binary_sensor:
  - platform: gpio
    pin:
      number: GPIO5
      inverted: true
    name: "Optocoupler Input"

switch:
  - platform: gpio
    pin: GPIO4
    name: "Relay"
    id: relay1

status_led:
  pin:
    number: GPIO2
    inverted: true
