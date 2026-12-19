Smart Forest Guardian
Real-time detection of illegal tree cutting using edge sensor fusion, GPS, and LoRa — built for SDG 15: Life on Land.
A low-cost, solar-powered, tree-mounted IoT prototype by Team CORETECH designed to help the Tamil Nadu Forest Department detect illegal logging in remote forest areas without requiring mobile network coverage.
Project at a Glance
Domain: Forestry / IoT / Environmental Monitoring
Target Community / Location: Forest areas, Tamil Nadu (Forest Department)
Stage: Prototype
Academic Year: 2026–27
Estimated Cost: ~₹2,000 per node
Team CORETECH
Name Department.  Year    Role
Prakashini V       I ECE Team Leader
Sathya M           I BME Team Member
Dhanamuthupriyan S I ECE Team Member
Muthuraja B        I MECH Team Member
SDG Alignment
Primary Goal: SDG 15 – Life on Land
Targets: 15.1 (forest conservation), 15.2 (stop deforestation), 15.7 (end poaching/trafficking)
Indicators: Illegal-felling alerts raised, response time, forest area protected
Linked SDGs: SDG 13 (Climate Action), SDG 16 (Strong Institutions)
Problem Statement & Gap
Illegal tree cutting often happens in remote, dense forests—frequently at night—and is usually discovered only after the timber is already gone.
Global forest loss averages ~10 million ha/year (FAO FRA 2020).
India's forest cover is ≈ 21.7% of total land area (ISFR 2021).
A single forest guard must patrol large, difficult terrain.
Existing Solution Strengths Limitations
Manual foot patrols Human judgement on site Periodic, small area, risky, predictable
Satellite imagery Wide area coverage Delay of days or weeks; shows damage late
CCTV / drones Visual evidence Needs power + internet; short battery life
Gap Identified: There is no low-cost, solar-powered system that delivers real-time alerts with exact GPS coordinates in forests without mobile network access.
Proposed Solution & Objectives
A tree-mounted ESP32 IoT node that listens for chainsaw/cutting noise, senses mechanical vibration, and transmits GPS-tagged alerts over long-range LoRa (433 MHz) to a gateway.
Objective 1: Detect sustained chainsaw cutting within ~3 seconds.
Objective 2: Transmit alert packets with exact GPS coordinates to a gateway over LoRa.
Objective 3: Operate off-grid on a 6V 2W solar panel + 18650 battery with no mobile network required.
System Flow
[Solar 6V 2W] -> [TP4056 + 18650 Battery] -> [5V Boost -> ESP32 VIN]

[MAX9814 Mic (GPIO 34)]   \
[SW-420 Vib  (GPIO 25)]    --> [ESP32 Sensor Fusion] --> [LoRa SX1278 (433 MHz)] --> [Gateway ESP32+LoRa] --> [Alert App (Map + GPS)]
[NEO-6M GPS  (UART2)]     /
Hardware & Bill of Materials
Microcontroller: ESP32 dev board
Transceiver: LoRa SX1278 (433 MHz)
Sensors & GPS: MAX9814 microphone module, SW-420 digital vibration sensor, NEO-6M GPS module
Power: 6V 2W solar panel, TP4056 charger module, 18650 Li-ion battery, 5V boost converter
ESP32 Pin Mapping
Parameter Default Value Unit Purpose
SOUND_THRESHOLD 1200 ADC counts Minimum peak-to-peak amplitude for high sound activity
SAMPLE_WINDOW_MS 50 ms Audio sampling window while polling GPS & vibration
VIB_HOLD_MS 300 ms Keeps vibration state HIGH briefly to bridge saw/axe pulses
ALERT_DURATION_MS 3000 ms Continuous dual-sensor duration required before alerting
ALERT_COOLDOWN_MS 10000 ms Minimum interval between consecutive LoRa alerts
NODE_ID "NODE_01" String Unique transmitter ID included in alert packets
LoRa Alert Payload Format
# With GPS fix (6 decimal places)
ALERT,NODE_01,11.016844,76.955832,S:1540

# Without GPS fix
ALERT,NODE_01,NO_FIX,NO_FIX,S:1540
Setup & Upload (Arduino IDE)
1. Install the ESP32 board package in Arduino IDE.
2. Install required libraries via Library Manager (Sketch → Include Library → Manage Libraries...):
SPI (built-in)
LoRa
TinyGPSPlus
3. Wire all modules according to the ESP32 Pin Mapping table above.
4. Open the firmware .ino sketch, select your ESP32 board and COM port, and upload.
5. Open the Serial Monitor at 115200 baud. On successful boot, you will see:
6. Testing & Verification PlanTest / Parameter Expected Result Status / Remarks
Chainsaw sound + vibration Alert after ~3 s sustained activity Record at demo; calibrate mic/vibration thresholds
False-alarm rejection No alert for wind, rain, or passing vehicle Simulation: only chainsaw triggers
GPS fix + LoRa delivery Lat/long received at gateway
Expected Impact
Social: Rangers receive early, evidence-backed alerts and stay safer; local communities retain forest water, soil, and livelihoods.
Environmental: Fewer trees lost, keeping CO₂ stored and habitats intact using low-energy solar-powered LoRa hardware.
Economic: Low-cost nodes (~₹2,000) replace expensive cameras and radar, scaling across large forest areas with just a few gateways.
Troubleshooting
ERROR: LoRa SX1278 init failed! Check wiring/power. — Verify SPI wiring (GPIO 18, 19, 23, 5), RST (GPIO 14), DIO0 (GPIO 27), and power stability to the SX1278.
GPS: NO_FIX — Confirm NEO-6M TX → GPIO 16 and RX → GPIO 17 at 9600 baud, and test outdoors with a clear sky view.
