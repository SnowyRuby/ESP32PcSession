# ESP32PcSession 1.1.0

## Added
- On-device ZIP creation on SD and LittleFS through ZIP_START, ZIP_STATUS and ZIP_CANCEL.
- HELLO capability reporting for on-device ZIP support, with progress and terminal status responses.
- Background ZIP processing so the serial loop can continue handling status and cancellation requests.

## Changed
- Requires ESP32StorageLibrary 1.1.0 or newer for the new ZIP API.
- While ZIP creation is active, unrelated serial file commands and session end/suspend requests are rejected to keep the operation isolated.

## Compatibility
- Use a companion app that supports these ZIP commands. Older clients can continue using their existing commands.
- No changes to the Windows application's release version are part of this library release.
