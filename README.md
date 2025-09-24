ESP32 — Arduino IoT Cloud + IR + Manual Switch control (4 Relays)

What this repo contains

Arduino sketch for ESP32 that controls 4 relays by: Arduino IoT Cloud, IR remote, manual switches, PIR and DHT11 sensor. Improved NTP handling and time persistence.

Helpful supporting files and examples to safely publish the project without leaking personal secrets.

Quick summary

This sketch provides:

4 relay outputs (RelayPin1..4)

4 manual switches (SwitchPin1..4)

DHT11 temperature & humidity sensor

IR remote support (IRremote v4.x)

PIR-based auto-on logic (always triggers Relay 4; other relays depend on time)

Arduino IoT Cloud integration (cloud properties for lights and temperature)

NTP handling with retries and persistence using Preferences

Important: This repository must not contain your Wi‑Fi SSID/PASSWORD, device login name, device key or any other private credentials. See the Configuration & Secrets section below.

Hardware

ESP32 development board (any common module)

4-channel relay board (logic-level compatible with 3.3V)

DHT11 sensor

IR receiver (connect to IR_RECV_PIN)

PIR motion sensor (connect to PIR_PIN)

4 momentary switches (or toggles) for manual control

Wires, power supply, breadboard / PCB

Pin mapping (as used in sketch)

DHT11 -> GPIO 4

IR receiver -> GPIO 35

PIR -> GPIO 34

Relay1 -> GPIO 23

Relay2 -> GPIO 19

Relay3 -> GPIO 18

Relay4 -> GPIO 5

Switch1 -> GPIO 13 (INPUT_PULLUP)

Switch2 -> GPIO 12 (INPUT_PULLUP)

Switch3 -> GPIO 14 (INPUT_PULLUP)

Switch4 -> GPIO 27 (INPUT_PULLUP)

WiFi LED -> GPIO 2 (optional indicator LED)

Adjust pins if your board layout differs.

Software / Libraries

Arduino IDE or PlatformIO

Libraries (install via Library Manager or PlatformIO):

ArduinoIoTCloud

Arduino_ConnectionHandler

DHT (by Adafruit or equivalent)

IRremote (v4.x — uses IrReceiver API)

Preferences (built into ESP32 core)

Build with ESP32 board support installed.
