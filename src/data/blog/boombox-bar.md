---
title: "BoomboxBar: I replaced the JBL app with a menu bar icon"
description: "My JBL Boombox 3 speaks a private Bluetooth LE protocol. I mapped the parts I needed and built a native macOS menu bar controller. Open source, no cloud, no account."
pubDate: 2026-12-01
tags: ["macos", "bluetooth", "reverse-engineering", "swift", "open-source"]
author: "Crash0v3rr1d3"
draft: false
---

I own a JBL Boombox 3. The speaker is great. The app that controls it is not. Opening my phone, waiting for the app to find the speaker and digging through menus just to turn the bass down at night is too much friction for a slider.

What I wanted was battery level, EQ and connect/disconnect one click away in the macOS menu bar. So I built it.

**[github.com/Crash0verr1d3/boombox-bar](https://github.com/Crash0verr1d3/boombox-bar)**

## What the speaker exposes

A Bluetooth scan of the Boombox shows the usual audio profiles (A2DP for sound, AVRCP for play/pause) plus a GATT service with a suspicious UUID:

```
65786365-6C70-6F69-6E74-2E636F6D0000
```

Decode those bytes as ASCII and you get `excelpoint.com`, the firmware vendor behind JBL's Bluetooth chips. The service has one characteristic for notifications and one for writes. That's the control channel the JBL app uses.

## Read before you write

Sending random bytes to a speaker you like is a good way to find its factory-reset command. So I started with read-only requests only, using the groundwork from [JBLControl](https://github.com/ffrafat/JBLControl), an open-source project that has mapped several JBL models.

The protocol is refreshingly simple. Every frame is `AA <cmd> <len> <payload>`:

| Send | Get back |
|---|---|
| `AA 11 00` | Name, model ID, battery, MAC address |
| `AA 41 00` | Firmware version |
| `AA 6C 01 00` | Current EQ |

Battery comes back as one byte. The top bit means "charging" and the low seven bits are the percentage. `A8` = charging, 40%.

The only write I needed was the EQ, and I confirmed it on the hardware before building anything on top of it. `AA 6E 08 C1 03 01 <bass> 02 <mid> 03 <treble>` sets the custom curve. Each band is a signed byte from −6 to +6. The same command with ID `01` instead of `C1` switches back to JBL Signature, and the custom values survive.

One quirk: subscribing to notifications returns ATT error 10 ("attribute not found"), and then notifications arrive anyway. Ignore the error and move on.

## What BoomboxBar does

- Battery percentage in the menu bar, with ⚡ while charging
- Connect or disconnect the audio link; on connect the speaker becomes the Mac's sound output
- Bass / mid / treble sliders, plus one-click EQ profiles (Flat, Bass Boost, Voice, Late Night…)
- Global hotkeys: `⌃⌥B` cycles profiles, `⌃⌥C` connects
- Notifications at 20% battery and when fully charged
- When the speaker disconnects, audio goes back to whatever you used before instead of wherever macOS feels like
- A Liquid Glass UI, because it's macOS 26 and I could

It's one Swift file built with `swiftc`, with no Xcode project and no dependencies.

## Things I learned

**JBL reports battery in 10% steps.** I spent twenty minutes convinced my charger was broken because the speaker sat at 40%. It wasn't. The percentage just moves in jumps.

**The speaker allows one control connection.** While BoomboxBar holds the link, the JBL phone app can't connect. For me that's a feature.

**Some settings are still unmapped.** Auto-off, the button beep sounds and PartyBoost need a capture of what the official app sends. That's the next step.

## Try it

You need macOS 26 on Apple Silicon and the speaker paired with your Mac.

```sh
git clone https://github.com/Crash0verr1d3/boombox-bar.git
cd boombox-bar
./build.sh --install
```

It's tested on the Boombox 3. Other JBL speakers with the same 3-band EQ (Charge 5, Flip 6, Pulse 5, Xtreme 3, Boombox 2) will probably work. If you own one, open an issue and tell me how it goes.
