---
description: Setting up Zorba IPTV on Android TV boxes, Google TV, NVIDIA Shield and Android phones.
---

# Setup: Android TV and Android

Android devices give the most control over IPTV playback, which is why they handle 4K and busy evening streams better than most alternatives.

## Android TV boxes, Google TV and NVIDIA Shield

1. Open the **Play Store** on the device and install a player — TiviMate, IPTV Smarters Pro or OTT Navigator are all there. See [Players and apps](players-and-apps.md).
2. Open the player and add a playlist using **Xtream Codes** (sometimes shown as *login with username and password*).
3. Enter the **server URL**, **username** and **password** from WhatsApp, exactly as sent.
4. Wait for the channel list and the EPG to load before judging anything.

If a player you want is not in the Play Store on that device, install it with the Downloader app, exactly as described for the [Firestick](setup-firestick.md).

## Android phones and tablets

The same apps install directly from the Play Store. Two reasons to bother even if you watch on a TV:

* **Diagnosis.** Testing a failing channel on mobile data separates a network problem from a service problem in thirty seconds.
* **Travel.** Your plan is not tied to a location, so the phone is a spare screen anywhere with a decent connection — within your plan's screen count.

## Settings worth changing

On an Android player, three settings fix most complaints:

* **Decoder**: set to **hardware** (or *hardware+*). Software decoding is the most common cause of stutter on cheap boxes.
* **Buffer size**: raise it a step if streams hiccup in the first seconds. Lower it if channel changes feel sluggish and your connection is solid.
* **Playback engine**: if one engine stutters on a particular channel, switch engines and try again before concluding the channel is broken.

## Casting from a phone

Casting a stream from a phone to a TV adds a second hop and, with it, a second chance to buffer. If a TV-side app exists for your device, use it instead.

## Keeping the box healthy

Android boxes slow down as they fill up. Uninstall what you do not use, restart the box weekly, and keep it out of a closed cabinet — heat throttling looks exactly like a bad stream. The rest of the diagnostic order is in the [buffering checklist](buffering-checklist.md).
