<div align="center">

<img src="public/logo.png" width="128" alt="OpenDisplay app icon" />

# OpenDisplay 120 Hz

**A small fork of [OpenDisplay](https://github.com/peetzweg/opendisplay) that adds a 120 Hz sender and cursor fixes on macOS.**

</div>

---

This repository is [OpenDisplay](https://github.com/peetzweg/opendisplay) at upstream commit
[`544e857`](https://github.com/peetzweg/opendisplay/commit/544e857dca24a3f85387a16e512492f8c8c899db),
plus the changes listed below. Everything else is upstream, unchanged. The iPad
keeps running the official OpenDisplay receiver; this fork only changes the Mac
sender.

OpenDisplay turns an iPhone or iPad into a second display for a Mac over USB or
Wi-Fi. See the [upstream README](https://github.com/peetzweg/opendisplay#readme)
for the full documentation, features, FAQ, and the other platforms.

## Changes over upstream

- **120 Hz by default.** The Mac sender requests and configures a 120 Hz virtual
  display and a 120 fps stream. It keeps the selected rate even when the receiver
  advertises a 60 fps maximum, and scales the bitrate with the frame rate.
- **Encoder pipeline.** Three in-flight frames by default (`maxPendingEncodes = 3`)
  and standard real-time VideoToolbox rate control. On an M1 this avoids the
  encoder admission bottleneck and dropped frames. Both `maxPendingEncodes` and
  `lowlatency` remain overridable through the app's preference domain.
- **Cursor fixes.** The local cursor overlay hides the captured system cursor on
  the virtual display, respects the macOS pointer-size setting, and still works
  when several features hide the same cursor.
- **Transport switch.** A reconnecting session survives a temporary Bonjour
  withdrawal during a transport switch.

Details and measured results are in [120HZ.md](120HZ.md).

## Tested on

MacBook Air M1, macOS 14.8.10, USB-C to an iPad Pro 11 M1 (2388×1668, 120 Hz,
iPadOS 16.6) running the official OpenDisplay receiver.

In a two-minute sustained animation and pointer test the stream held 116–120 fps
with a median of 119 fps. Encode p50 was 15–16 ms, end-to-end p50 18–19 ms and
p95 19–20 ms. Encoder drops, network drops, stalls and lost cursor updates were
all zero. These numbers apply only to that hardware and software combination.

## Build from source (macOS)

There are no prebuilt releases in this fork — build it yourself.

```sh
brew install xcodegen
git clone https://github.com/Prom1seCN/opendisplay-120hz.git
cd opendisplay-120hz
echo "DEVELOPMENT_TEAM=YOURTEAMID" > .env   # your Apple team ID, for signing
./generate.sh
xcodebuild -project OpenSidecar.xcodeproj -scheme OpenSidecarMac \
  -configuration Debug -derivedDataPath build build
```

Or open `OpenSidecar.xcodeproj` in Xcode and run the `OpenSidecarMac` scheme.

1. Install and open the **official OpenDisplay** receiver on the iPad (it listens
   on port 9000).
2. Plug the iPad in over USB-C and open the Mac app — it talks to `usbmuxd`
   directly and connects.
3. Grant **Screen Recording** and **Accessibility** on the Mac when macOS asks.
4. Drag a window onto the new display.

The build is unsigned. To run it on another Mac, sign it with your own team or
allow it in Gatekeeper.

## Upstream

- Repository: https://github.com/peetzweg/opendisplay
- Releases and full docs: see the upstream README

## License

[GPL-3.0](LICENSE) — Copyright (c) 2026 Philip Poloczek, and the modifications
above. If you redistribute a modified version it must remain open source under
the same license, with the original attribution intact.
