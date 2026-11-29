# Changelog

## Unreleased (Nov 2026)

### Added or changed
- Web App firmware (`PlatformIO/WebApp`, `pcb/.../production/firmware`) refreshed: Wi-Fi setup portal ("Spark Analyzer" access point), UI embedded in the firmware (no SPIFFS upload step), BLE name advertises the device IP, debug LED blinks five times on boot, output held off during Wi-Fi setup and PD negotiation, and voltage requests are validated (5/9/12/15/20 V).
- `platformio.ini` now defines a `spark_analyzer` environment with pinned library versions (WiFiManager 2.0.17, ESPAsyncWebServer 3.6.0, NimBLE-Arduino 1.4.3).
- Added `PlatformIO/WebApp/QUICKSTART.md`; refreshed the main README with a firmware overview and safety notes; fixed broken links in `src/readme.md`.

### Removed
- `credentials.h` files containing a hard-coded Wi-Fi name and password (unused by the firmware, which uses WiFiManager).

### Known limitations
- Web App firmware has no overcurrent cutoff and no web password.
- PD output and current measurement of the refreshed firmware are still being verified on hardware.

## v1.0.0
- Initial release.
