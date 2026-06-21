## What is this product? / What is this product for? / What problem does this product solve

### gps lte capable device, low cost, for school buses in colombia. Botech colombia is a small start up with an established system for tracking and displaying gps data to parents and administrators. However, they depend on a local hardware provider that is unreliable, so they wanted to have their own technology. This project will be used in the 300 buses owned by the company that owns Botech. resilient in low connectivity environments. adaptability through OTA. 

## What features did we implement in this iteration 

### GPS tracking, Send to socket, reconnecting after cell connection loss, send old location, active/idle modes with battery, ota, sending error logs, optimized CAD design of 3D printed physical enclosure

## What are our future goals for this product?

### implement optimized nmea sentence, implement NFC scanners for student ID tracking, implement panic button for onboard incidents, add display for status updates and feedback for NFC scanners

## Technical description 

## ESP-32 - microcontroller
### Why this product? -- low cost, high memory, versatile option
### What does this hardware do for my project -- deep sleep, persistent memory

## SIMCOM 7670G Based Breakout Board - gps and lte module
### Why this product? -- low cost, lower upload/download speeds but still supports full functionality of my project, well established brand with wholesale and shipping to colombia
### What does this hardware do for my project
### How did I implement -- communication, talk about at command parsing

## UPS Hat D
### Why this product? -- Batteries needed to last 3 days unattended, this was also the lowest cost that could last that long
### What does this hardware do for my product
### How did I implement -- i2c communication, used Wire library and masking byte scheme provided by Waveshare. Found 3v3 through hole to power ESP because the 5V out was actually 4.3 V which was too low for 5V in pin.

##instructions for assembly