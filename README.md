# RFSentry

**A pocket RF field kit for Android.** Scan the air, catch rogue access points, survey a building in 3D and hunt down unknown transmitters, all from a green-phosphor CRT console.

[User guide (PDF)](RFSentry-User-Guide.pdf) · [Main source](RFSentry-App-GitHub.zip) · [DSD source](RFSentry-DSD-Companion-GitHub.zip) · [Dissector source](RFSentry-Dissector-Companion-GitHub.zip) · [Checksums](SHA256SUMS)

## Highlights

- **Live monitoring.** Wi-Fi (2.4, 5 and 6 GHz), BLE and 5G/LTE with the phone’s own radios, plus trace and waterfall views
- **SDR support.** RTL-SDR V4/V3 and HackRF over USB-C OTG, any rtl_tcp source, WiPry 2500 sweep import, and remote SDRangel for a PlutoSDR
- **Threat alerts.** Evil-twin, rogue AP, wrong-channel and new-device detection against your own baseline, mapped to MITRE ATT&CK
- **Wardriving.** Live GPS trail, per-session logs, and CSV, GeoJSON and JSON export
- **3D site surveys.** Four built-in buildings or your own .glb, .gltf or .svg, guided room-by-room walks, and confidence-scored transmitter estimates
- **Signal hunt.** Bayesian location estimate for one signal of interest
- **Team mode.** Shared surveys over local Wi-Fi, your own relay, Firebase or Supabase
- **AI explanations, if you want them.** Gemini, Claude, OpenAI, Grok, any OpenAI-compatible API, or a local Raspberry Pi 5 or Jetson. Keys are encrypted on the device
- **Built for foldables and ordinary phones alike**

## The three apps

| App | Version | What it does |
| --- | --- | --- |
| **RFSentry** | 2.1.0 | The main app. Works on its own |
| **RFSentry DSD** | 1.0.0 | Decodes P25 Phase 1, DMR, NXDN48/96, D-STAR, ProVoice and X2-TDMA voice. Needs an SDR |
| **RFSentry Dissector** | 0.1.0 | Wireshark dissection on the phone, plus monitor-mode capture on supported rooted phones |

## Install

**Download APKs** · [RFSentry](https://github.com/MrHaVoC805/RFSentry-FieldKit/raw/refs/heads/main/RFSentry.apk) · [DSD](https://github.com/MrHaVoC805/RFSentry-FieldKit/raw/refs/heads/main/RFSentry-DSD.apk) · [Dissector](https://github.com/MrHaVoC805/RFSentry-FieldKit/raw/refs/heads/main/RFSentry-Dissector.apk)

The Dissector APK does not bundle native TShark or dumpcap. See the [Dissector source](RFSentry-Dissector-Companion-GitHub.zip) for native setup.

1. Download the APKs from this repository. The two companions are optional.
2. Install them on Android 8.0 or later. Use all three from the same release, because the companions only accept a main app signed with the same key.
3. Open each companion once, then open RFSentry and allow Location and Nearby devices.
4. No hardware handy? Go to **Settings → Operating Source → Demo Simulation**.

## What works on which phone

| Feature | Stock phone | Phone + SDR | Rooted + monitor mode |
| --- | --- | --- | --- |
| Wi-Fi, BLE and cellular scanning | Yes | Yes | Yes |
| Evil-twin and rogue AP alerts | Yes | Yes | Yes |
| Wardriving and site surveys | Yes | Yes | Yes |
| Sub-GHz, LMR and airband spectrum | No | Yes | With an SDR |
| Digital voice | No | With DSD | With an SDR and DSD |
| Raw 802.11 capture, deauth and handshake alerts | No | No | With Dissector |

## Good to know

- Wi-Fi, BLE and cellular spectrum is drawn from Android scan results, not raw RF samples.
- Captures on a stock phone contain scan telemetry in a .pcap container, not 802.11 frames.
- SDR bands outside voice log carriers by frequency and strength. They don’t decode sensor data.
- Location results are signal-strength estimates. Confirm them on foot.
- Wardriving needs the app open and the screen on.

## Transmitting

RFSentry has no deauth, jamming or injection features. One optional feature transmits: the **reference broadcast** on the Team tab, which helps calibrate team surveys. It can use a BLE beacon, a local Wi-Fi hotspot, or a HackRF tone at 433.92, 915 or 2,450 MHz. It stays off until you start it, and the HackRF options require you to confirm you’re authorized to transmit.

## Responsible use

Monitor only networks and radio systems you own or have permission to assess. Privacy keys are for systems you administer. Laws on receiving, decoding and transmitting vary by country and state, and you’re responsible for following yours.

## Credits

RFSentry builds on [szechyjs/dsd](https://github.com/szechyjs/dsd), [szechyjs/mbelib](https://github.com/szechyjs/mbelib), Wireshark, MapLibre and Three.js.
