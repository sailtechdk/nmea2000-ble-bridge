# Changelog

## Release 1.8 (20. Dec 2026)
**Enhancements**
* Added Live Polar Builder

**Fixes**
* Fixed issues with Calypso and Raymarine, Navico autopilot integration

## Release 1.7 (6. Dec 2026)
**Enhancements**
* Added support for Raymarine EV-1 (100/150/200/300) and Navico/B&G/Simrad (NAC-1/2/3, AC-12/42) autopilots
* Added support to control Autopilots via the SailorData App on y our Garmin Watch
* Added support for Calypso Ultrasonic wireless Wind Meters

## Release 1.6 (11. Nov 2026)
**Enhancements**
* added the ability to select the NMEA2000 source in case of multiple devices sending the same data type onto the NMEA 2000 bus
* added the aability to control a Raymarine ST1000+/2000+ tillerpilot from a B&G Triton2 / Vulcan / Zeus display (experimental feature). The bridge is emulating a Simrad AC12 autopilot for the B&G display and translates the commands to a Raymarine tillerpilot which is connected via a Seatalk to NMEA 2000 konverter (ST1 to StNG converter and NMEA 2000 adapter cable).

## Release 1.5 (3. Nov 2026)
**Enhancements**
* Added a log viewer

**Fixes**
* Fixed a problem with address collisions on the NMEA2000 bus

## Release 1.4 (25. Oct 2026)
**Enhancements**
* Added Victron Energy support to read energy data from Victron devices and make the data available on the NMEA2000 bus
* Added Polar chart and polar efficiency calculation.
* Added wifi hotspot, where you can monitor realtime marine telemetry and polar performance on a live polar diagram.
* Added NMEA to wifi router which transmits marine telemetry incl. AIS targets. This allows apps like Navionics, OpenCPN, etc. to - connect to the bridge via wifi and receive marine telemetry.
* Improved BLE connection time with the Garmin watch datafield

## Release 1.2 (15. Sep 2026)
**Enhancements**
* Optimized BLE stack
* red LED indicates the board is in OTA mode
* pressing button SW2 brings the board in OTA mode
* Sailordata watch datafield version 1.6 or higher required

## Release 1.1 (22. Aug 2026)
**Enhancements**
* Changed the message exchange format between the watch app and the bridge to allow more data fields to be communicated. It requires Watch app version 1.4 at least.
* Added Heading, Cross Track Error, Distance to Waypoint, Time to Waypoint to the dataset.

## Release 1.0 (15. aug 2026)
**Enhancements**
* Added live web monitor of the relevant NMEA2000 data fields as well as a simulation mode for demo purposes.

## Release 0.9 (5. Aug 2026)
**Enhancements**
* Optimized processing of rudder angle

## Release 0.7 (16. July 2026)
**Enhancements**
* Added support for rudder angle data points

## Release 0.6 (14. July 2026)
**Enhancements**
* Added the ability to connect up to 3 watches simultaneously to the BLE gateway

## Release 0.5 (3. July 2026)
* Initial public release