[![Buy on Tindie](https://static.tindie.com/badges/tindie-mediums.png)](https://www.tindie.com/products/guimpt/iot-hdmi-switch-21/)
# IoT HDMI Switch: WiFi-controlled, Home Assistant Native

A 2-input, 1-output HDMI 2.0 switch (4K @ 60Hz) you control over WiFi.
Runs ESPHome natively. Shows up in Home Assistant as a select entity with no custom code required. Fully local, no cloud, no subscription.

Built on an ESP32-C3 + Texas Instruments TS3DV642 FET switch.
Pre-assembled units available on [Tindie](https://www.tindie.com/products/guimpt/iot-hdmi-switch-21/).

**[Setup guide and owner's manual](Firmware/ESPHome/README.md)**: first-run WiFi, adopting
it in Home Assistant, the entity reference and CEC control.

![Electronics render](https://github.com/guimpt/iot_hdmi_mux/blob/main/doc/render3.jpg)

## New in v2.0: HDMI-CEC

The v2.0 board is a new hardware revision that connects the HDMI CEC and DDC lines, so the
switch can now talk to the TV and the sources:

 - Turn the TV on, and put the TV and the sources in standby, from Home Assistant
 - Send remote keys (arrows, OK, back, home, volume, play/pause) to the active source
 - Reads the display's EDID to get its CEC address, no configuration needed

CEC needs the v2.0 board: earlier boards don't have the CEC and DDC lines connected.
All units sold on Tindie are now v2.0.

## Supported HDMI Features
The project uses the TS3DV642 IC, which is rated for and has been tested to support:
 - HDMI 2.0 compatibility
 - 4K at 60 Hz

This project is sponsored by www.pcbway.com

<img src="https://github.com/guimpt/iot_hdmi_mux/blob/main/doc/pcbway.png" alt="PCBWay logo" style="width:25%; height:auto;">
