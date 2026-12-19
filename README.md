# 📡 RFSentry Field Kit

**The room is empty. The air is busy.**

A Wi-Fi network called `SETUP` just appeared on the third floor. Did someone leave a new controller in setup mode? Or are you picking up the shop next door?

Meet **RFSentry**, a radio field notebook for Android and desktop. Open a capture, pick a transmission, and see what it tells you. Check the source against your equipment list, mark where you heard it, and save your findings for the next shift.

**[Download the offline demo](https://github.com/MrHaVoC805/RFSentry-FieldKit/raw/refs/heads/main/RFSentry-Demo.html)** · [Android app](https://github.com/MrHaVoC805/RFSentry-FieldKit/raw/refs/heads/main/RFSentry.apk) · [Checksums](SHA256SUMS)

## Android · December 2026 refresh

**[Get both APKs and release checksums](https://github.com/MrHaVoC805/RFSentry-FieldKit/releases)**

**RFSentry 2.1.0-fold8** brings alerts into their own tab. Customize MITRE rules, tune thresholds with AI, and try a scenario in Team Adversary Lab. AI options now include Grok and custom endpoints. Review your provider’s data policy before sending operational information.

**Dissector 0.1.0** updates how Wireshark EK output maps Wi-Fi deauthentication reasons and EAPOL frames into RFSentry.

Download the main APK on Android and open it from Downloads. Install the companion separately if needed. Both builds reuse their previous Android version codes. Check the SHA-256 hashes to distinguish them. The source ZIPs and browser demo are earlier snapshots.

## First mission · Find the chatterbox

Download the demo and open it in your browser. The signals are simulated. Leave the antenna, API key and internet connection at home.

For a packet you can pull apart, extract the [main source kit](https://github.com/MrHaVoC805/RFSentry-FieldKit/raw/refs/heads/main/RFSentry-App-GitHub.zip) and follow **START-HERE.md**. Open `examples/lab.pcapng` under **Radio → Captures**, select the Wi-Fi beacon and hit **Investigate**. Now add `02:00:00:00:00:07` to the space’s approved list and investigate again. Same packet. One more clue.

## Field FAQ

### Did anyone connect to that network?

The beacon tells you the access point advertised it. Whether anyone joined is a separate question. RFSentry lets you keep the packet evidence and your follow-up notes together.

### Can I point my phone at the ceiling and find the transmitter?

You can log readings as you walk and compare them on a floor grid. Each pin marks where you took a reading. Walls, reflections and neighboring floors can fool even a very convincing signal.

### Can I bring my own radio?

Yes. On desktop, SDRangel handles the receiver and tuning. RFSentry takes the sample stream. Start with the RTL-SDR V4 setup in the main kit’s README, or bring a saved capture and skip the hardware.

### Does my capture go to AI?

The desktop workflow works locally. If you explicitly request a hosted explanation, it sends selected metadata, including signal type and observation count. You can review the fields first. The raw capture stays local.

### What’s the second APK?

The [Dissector companion](https://github.com/MrHaVoC805/RFSentry-FieldKit/raw/refs/heads/main/RFSentry-Dissector.apk) is an experimental Android bridge to Wireshark tools. **This APK omits the native TShark and dumpcap binaries.** See the [companion source kit](https://github.com/MrHaVoC805/RFSentry-FieldKit/raw/refs/heads/main/RFSentry-Dissector-Companion-GitHub.zip) for native build and integration steps. Live monitor mode on the phone’s own Wi-Fi radio requires root and compatible hardware.

Use only where you have permission. Keep real captures, floor plans and device lists out of public issues.
