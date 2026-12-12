# ESP32-C3 USB driver for Windows XP (CDC serial / COM port)

Custom `.inf` driver file that makes **Windows XP** (32 and 64 bit) recognize an **Espressif ESP32-C3** connected over its built-in USB (USB Serial/JTAG, CDC) as a standard **COM port**.

Pilote `.inf` personnalisé qui permet à **Windows XP** de reconnaître un **ESP32-C3** branché sur son USB natif et de le présenter comme un **port COM** standard (Arduino IDE, esptool, PuTTY, etc.).

Keywords: ESP32-C3, Windows XP, USB CDC, USB serial driver, COM port, inf, usbser.sys, Espressif, VID 303A, PID 1001, "driver not found", "pilote introuvable".

## Files

| File | Role |
|------|------|
| `esp32C3.inf` | The driver (an INF file only, no binary) |

## Device

| Field | Value |
|-------|-------|
| Vendor ID | `303A` (Espressif Systems) |
| Product ID | `1001` (ESP32-C3 USB Serial/JTAG) |
| Interface | `MI_00` (CDC serial port) |
| Hardware ID | `USB\VID_303A&PID_1001&MI_00` |

## Installation (Windows XP)

Simplest way: right-click `esp32C3.inf` > **Install**, then plug the ESP32-C3 into a USB port. The port appears in Device Manager under *Ports (COM & LPT)*.

If XP warns that the software "has not passed Windows Logo testing", click **Continue Anyway** (the INF is not signed).

Alternative: plug the board first, then in the "Found New Hardware" wizard (or Device Manager > unknown device > Update Driver) browse to the folder containing `esp32C3.inf`.

## How it works

No driver code of its own: everything comes from Windows and is **repurposed from its original function**.

- `usbser.sys`: Windows USB serial driver, designed for CDC/ACM modems, here used as a plain COM port driver.
- `mdmcpq.inf`: Windows modem INF, included only for its `FakeModemCopyFileSection`.
- `MsPorts.dll`: property page of the *Ports* device class.
- Device class *Ports*: `{4D36E978-E325-11CE-BFC1-08002BE10318}`.

The ESP32-C3 is matched by its hardware ID and bound to `usbser.sys` through a few registry entries (`DevLoader`, `NTMPDriver`, `EnumPropPages32`).

## Notes

- Not signed: on XP this only gives the logo-test warning. Later Windows versions have their own native driver for this chip, and modifying the file would break any signature.
- Comments in the INF are plain ASCII on purpose (INF files are read as ANSI).

## Credits

Written by Claude (Anthropic) at the request of MiGa ([MiGaNuTs](https://github.com/MiGaNuTs)), 3GC Automation.
