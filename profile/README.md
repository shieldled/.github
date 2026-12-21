<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.svg">
    <img src="assets/logo-light.svg" alt="ShieldLED" width="420">
  </picture>
</p>

<p align="center">
  <b>Networked controllers for large WS281x / SK6812 LED installations.</b><br>
  Encrypted and discoverable over mDNS.
</p>

<p align="center">
  <a href="https://shieldled.com"><img src="https://img.shields.io/badge/website-shieldled.com-0A9EE8?style=flat-square" alt="Website"></a>
  <a href="https://oss.shieldled.com"><img src="https://img.shields.io/badge/docs-oss.shieldled.com-0A9EE8?style=flat-square" alt="Documentation"></a>
  <a href="https://github.com/shieldled/shieldnet-protocol"><img src="https://img.shields.io/badge/protocol-ShieldNet%20v1-0859F0?style=flat-square" alt="ShieldNet v1"></a>
</p>

---

### How it works

Controllers find ShieldLED devices on the network by **mDNS** and drive them over
**ShieldNet**, an encrypted UDP protocol for pixel frames and commands.

### Open source

Guides, tutorials and references for everything below are at
[oss.shieldled.com](https://oss.shieldled.com).

| | Repository | |
|---|---|---|
| **Spec** | [shieldnet-protocol](https://github.com/shieldled/shieldnet-protocol) | The ShieldNet v1 specification, test vectors, and the measurements behind it |
| **C** | [libshieldnet](https://github.com/shieldled/libshieldnet) | Portable C11 implementation of ShieldNet v1, device and client roles |
| **C** | [libshieldnet-client](https://github.com/shieldled/libshieldnet-client) | C11 client: discover devices over mDNS and stream pixel frames, on Linux and Windows |
| **Go** | [goshieldnet](https://github.com/shieldled/goshieldnet) | Go implementation of ShieldNet v1: client, discovery, application payloads and transport |
| **Python** | [pyshieldnet](https://github.com/shieldled/pyshieldnet) | Python client: discover, control and stream pixels to devices, plus a device emulator for tests (`pip install pyshieldnet`) |
| **Example** | [shieldnet-example](https://github.com/shieldled/shieldnet-example) | A virtual LED panel in the browser and a Go sender that streams video to it over ShieldNet |
| **Examples** | [oss-examples](https://github.com/shieldled/oss-examples) | Tested example code for the guides on [oss.shieldled.com](https://oss.shieldled.com): ShieldNet controllers in Python, C and Go, a device, and testing without hardware |
| **Hardware** | [reference-board](https://github.com/shieldled/reference-board) | ESP32-S3 reference board: a four-channel WS281x / SK6812 LED controller in KiCad, orderable fully assembled (CERN-OHL-P-2.0) |
| **Firmware** | [reference-board-firmware](https://github.com/shieldled/reference-board-firmware) | ESP-IDF firmware that makes the reference board a ShieldNet device: setup from a phone, a control page, an HTTP API, and recording and playback from the SD card. Latest: [1.1.0](https://github.com/shieldled/reference-board-firmware/releases/tag/v1.1.0) |
| **Tool** | [sled-stream](https://github.com/shieldled/sled-stream) | Stream video, cameras or the screen to a ShieldLED device, with LED mapping for matrices, strips and rings (Python, on pyshieldnet) |

---

<p align="center">
  <sub>ShieldLED is made by <a href="https://shieldled.com">BlackShield</a>.</sub>
</p>
