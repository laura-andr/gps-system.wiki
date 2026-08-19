## Product Overview

This product is a GPS/LTE capable device, low cost, for school buses in Colombia. BOTECH Colombia is a small start up with an established system for tracking and displaying gps data to parents and administrators. However, they depend on a local hardware provider that is unreliable, so they wanted to have their own technology. This project will be used in the 300 buses owned by the company that owns BOTECH. resilient in low connectivity environments. Ensures adaptability through OTA. 

### Current features 

GPS tracking, Send to socket, reconnecting after cell connection loss, send old location, active/idle modes with battery, ota, sending error logs, optimized CAD design of 3D printed physical enclosure

### Future goals

long-term testing in Colombia using an active bus, implement optimized nmea sentence, implement NFC scanners for student ID tracking, implement panic button for onboard incidents, add display for status updates and feedback for NFC scanners

## Technical Description 

### ESP-32 - Microcontroller
* Low cost, high memory, versatile option
* Allows deep sleep, persistent memory

### SIMCOM 7670G Based Breakout Board - GPS and LTE module
* Low cost with lower upload/download speeds than other modules but still supports full functionality of system
* Well established brand with wholesale and shipping to Colombia
* Handles communication with webSocket and get GPS location fix
* Wrote my own AT Command parsing functions to successfully communicate

### UPS Hat D
* Batteries needed to last 3 days unattended
* Well established brand with wholesale and shipping to Colombia
* Allows for overnight OTA and error log sending, anti-theft for bus
* i2c communication, used Wire library and masking byte scheme provided by Waveshare. 
* Found 3v3 through hole to power ESP, because the 5V out actually supplied inadequate voltage.

## instructions for assembly