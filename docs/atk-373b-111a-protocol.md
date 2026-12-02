# Verified Windows protocol for ATK 373B:111A

The evidence is also published in [upstream issue #1040](https://github.com/ferloom/Wireless-Device-Battery-Monitor/issues/1040).

Support can be added safely for receiver `373B:111A` using the documented CompX link-state and battery queries on its Windows `MI_01 / FF02:0002` collection. I verified this on an ATK U2 Ultra with the “Wireless mouse 8k dongle.” This follows up on [#853](https://github.com/ferloom/Wireless-Device-Battery-Monitor/issues/853) and [#470](https://github.com/ferloom/Wireless-Device-Battery-Monitor/issues/470) with the hardware evidence requested there.

## Windows HID transport

| Collection | Input / Output / Feature bytes | Report `08` |
| --- | --- | --- |
| `MI_01 / FF02:0002` | `17 / 17 / 0` | Windows HidP confirmed both Input and Output |
| `MI_01 / FF04:0002` | `0 / 0 / 8` | Windows HidP rejected Feature report `08` |

The working transaction uses Windows Output followed by Input on `FF02:0002`. The [ATK HUB 3.2.29 device table and controller](https://bpcdn.atkgear.com/hub-v3/production/3.2.29/static/filter-BRWy5Cag.js) list `373B:111A` under CompX with an `FF04:0002` discovery filter. The controller's battery method sends report `08` with a 16-byte payload via the [base WebHID transport](https://bpcdn.atkgear.com/hub-v3/production/3.2.29/static/base-hid-device-BZL9Z9sP.js), using `sendReport` and matching an input event. The locally inspected ATK HUB 3.2.30 code uses the same route. [Chromium's Windows HID enumeration](https://github.com/chromium/chromium/blob/main/services/device/hid/hid_service_win.cc), [sibling collection handling](https://github.com/chromium/chromium/blob/main/services/device/hid/hid_service.cc), and [report routing](https://github.com/chromium/chromium/blob/main/services/device/hid/hid_connection_win.cc) explain how a WebHID discovery filter can match one sibling while the report travels through another. This is an explanation from the source and the measured descriptor. The direct Win32 Output/Input transaction on `FF02:0002` was verified on hardware.

## Measured reports

Each report is 17 bytes including ID `08`. The sum of all bytes modulo 256 is `55` (hex). These are the request and two complete battery replies captured on Windows:

```text
04 request       08 04 00 00 00 00 00 00 00 00 00 00 00 00 00 00 49
30% on battery   08 04 00 00 00 02 1E 00 0E 78 00 00 00 00 00 00 A3
50% charging     08 04 00 00 00 02 32 01 0F 0E 00 00 00 00 00 00 F7
03 request       08 03 00 00 00 00 00 00 00 00 00 00 00 00 00 00 4A
```

In `04` replies, zero-based byte 6 is the percentage and byte 7 is the charging flag (`00` or `01`). The checksummed `03` replies reported byte 6 as `00` with the mouse idle and `01` after motion. The rest of the link-state reply is omitted because it can contain a radio identifier. A standalone `04` also returned a valid battery reply while the mouse was online.

The frames match BatteryHub's existing CompX report-8 protocol. [atkctl's protocol description](https://github.com/cobanov/atkctl/blob/1755d85106630cacc2f6c77a843b5819c4e07c37/docs/PROTOCOL.md) documents these commands and checksum. Its macOS Feature transport is useful protocol context. [BrimDeck's device protocol source](https://github.com/MoFeng2223/BrimDeck/blob/d3215210e2f337c93784e862bea9830754030819/src/BrimDeck.Core/DeviceProtocols.cs) lists the receiver and documents the separate 17-byte `FF02:0002` Windows CompX framing. The measured Windows collection and replies establish the transport used here.

The proposed driver admits only this VID/PID on the measured collection with both report directions present. It sends only the two read queries above and rejects malformed or echoed replies. No device settings were changed during testing.

Hardware coverage was one ATK U2 Ultra on Windows 11 x64. I verified wireless battery and charging, natural mouse idle and motion wake, and returning to wireless after a USB data connection. The 30% discharging and 50% charging samples matched ATK HUB 3.2.30 at those sampling points. Other mouse models using this receiver PID and whole-PC sleep/resume were outside the hardware test scope.
