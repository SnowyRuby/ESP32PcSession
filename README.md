# ESP32PcSession

> **AI disclosure:** This project was made with AI assistance (ChatGPT/Codex).

An Arduino library that runs the ESP32 side of the serial file manager. It serves SD and LittleFS folder listings and file transfers over the board's USB-to-UART COM port. The PC uses its companion Windows app; no Wi-Fi or USB mass-storage mode is involved.

## Version 1.1.0: on-device ZIP creation

The serial server advertises `makeZip: 1` in HELLO. A compatible client uses `ZIP_START`, `ZIP_STATUS`, and `ZIP_CANCEL` to create ZIP copies on SD or LittleFS. Store and DEFLATE compression are handled by ESP32StorageLibrary 1.1.0 or newer. A worker performs the ZIP operation while the serial loop continues handling status and cancellation. Source files remain intact.

During ZIP creation, unrelated serial file commands and session end/suspend requests are rejected. Sketches must also avoid direct filesystem mutations while an operation is active; `isTransferActive()` includes ZIP work. Keep polling the server so cancellation and status remain responsive. Cancellation is cooperative, and a completed ZIP is reported as completed even if a cancel request arrives after commit.

See [CHANGELOG.md](CHANGELOG.md) for release notes. Older releases remain available from [GitHub Releases](https://github.com/SnowyRuby/ESP32PcSession/releases) and the Arduino Library Manager version selector after indexing.

## Dependency

Install [**ESP32StorageLibrary 1.1.0 or newer**](https://github.com/SnowyRuby/ESP32StorageLibrary) first. ESP32PcSession uses its `copyPath()`, `renamePath()`, and `movePath()` helpers along with `StorageLibrary.beginStorage()`, `beginHostSession()`, `writeWithFallback()`, and `endHostSession()`. It also requires ArduinoJson 7 and the ESP32 Arduino core 3.x. HELLO includes the compiled `pcSessionVersion` and `storageLibraryVersion` strings; older firmware may omit them, so clients should treat missing values as unknown.

## Example

Open **File → Examples → ESP32PcSession → SerialFileManager** in Arduino IDE:

```cpp
#include <ESP32StorageLibrary.h>
#include <ESP32PcSession.h>

ESP32PcSession server;

void setup() {
  server.beginServer(5, 115200);  // SD CS pin, serial baud rate
}

void loop() {
  server.poll();
}
```

Existing `beginServer(csPin, baud)` calls remain source-compatible. To share an SPI bus already initialized by a TFT, pass its `SPIClass` pointer as the third argument, for example `server.beginServer(5, 115200, Screen.getSPIinstance())`. This forwards the bus to `StorageLibrary.beginStorage(...)`; leave it omitted or pass `nullptr` to use the default pin-based SPI initialization.

To show a friendly device name in the PC app's port list, call `server.setDeviceName("Workshop ESP32")` before `beginServer()`. If you leave it unset, the app shows the COM port name.

The app starts at a virtual **This PC** view. The server lists every mounted volume with used and total capacity, then supports browsing and file operations under `/sd` and `/littlefs`. Same-volume copy, move, and rename use StorageLibrary helpers; cross-volume copy and move transfer files between filesystems. LittleFS-only boards can still be browsed. The reserved `/StorageLibraryQueue` (LittleFS) and `/StorageLibraryBackup` (SD) folders are hidden and protected, and `.pc-tmp` is reserved for verified upload staging.

While the PC owns the transfer session, send new ESP32 records through `StorageLibrary.writeWithFallback(record)` or `server.writeRecord(record)`. The StorageLibrary host-session gate queues them in its protected LittleFS queue until the session ends; when SD is unavailable, queued records remain there for later replay. Avoid direct application writes to SD or to the protected LittleFS queue during a PC session.

Transfers use staged files, CRC checks, and resumable upload metadata so interrupted transfers can continue safely. The library also supports ZIP batch downloads and extraction, streamed download preparation, and modified-time updates. A persistent `/.pc-tmp/transfer-hold` marker coordinates active transfers with StorageLibrary's queue replay gate.

## Sensor notifications

`notifySensorDataPending()` and `notifySensorDataSaved()` send protocol notifications to the companion client. The sketch remains responsible for coordinating its storage task, queuing records safely, and reporting completion only after records are saved. Client behavior depends on its version; these notifications do not themselves cancel or pause a ZIP worker.

## Hardware and wiring

The library is for the classic ESP32 Dev Module / ESP32-WROOM. For the default SPI wiring, connect microSD SCK to GPIO18, MISO to GPIO19, MOSI to GPIO23, and CS to GPIO5. The SD card should be FAT32. Change the CS pin in `beginServer()` if your wiring differs.

This project has only been tested on the **ESP32 Dev Module**. Other boards have not been tested.

## Companion PC app

Use the Windows app in the separate **ESP32 Serial File Manager** project. [Download ESP32 Serial File Manager for Windows from boardfiles.co.uk](https://boardfiles.co.uk). Select the board's COM port, connect, and browse or transfer files. Close Arduino Serial Monitor before connecting the app.


## Licence and commercial use

This library is available under the [MIT License](LICENSE). You may use it in products you build and sell, modify it, and distribute it, provided you include the copyright and licence notice with copies or substantial portions of the library. Your own product code does not have to be open source under the MIT licence. Third-party dependencies keep their own licences and notices.
