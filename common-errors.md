---
description: What each Zorba IPTV error message actually means, and the fix for it.
---

# Common errors

Player error messages are vague by design. Here is what the common ones mean in practice.

## "Failed to authorize" / "Authentication failed" / "Invalid credentials"

The server rejected the login. In order of likelihood:

1. **A typo** — case, a stray space, a missing port, `0` instead of `O`. Retype slowly. See [Activation and login](activation-and-login.md).
2. **All screens in use** — another device is still streaming. See [Connections and screens](connections-and-screens.md).
3. **The plan has ended.** Check your dates; see [Renewal and upgrades](renewal-and-upgrades.md).
4. **The wrong login format** — an M3U link pasted into an Xtream Codes form, or the reverse.

## "Connection timed out" / "Could not connect to server"

Your device never reached the server.

* Test the internet on that device by opening any website.
* Try the same login on a phone over mobile data. If that works, the problem is your network.
* If every device fails, message support — it may be a server-side issue we can move you off.

## "Your STB is blocked. Call the provider"

A MAG-style box whose MAC is not recognised, or whose line was reset. Send us the box's MAC address and we will re-register it. See [MAG box](setup-mag-box.md).

## One channel shows a black screen, others are fine

That feed. Report the exact channel name. Trying it again in ten minutes is often all it takes — feeds move.

## Everything plays but the guide is empty

Not a stream problem. Go to the [EPG checklist](epg-checklist.md).

## Picture breaks into blocks, or the sound drifts

Usually decoding, not delivery. Set the decoder to **hardware**, raise the buffer one step, and switch playback engine if the player offers one. Then the [buffering checklist](buffering-checklist.md).

## Catch-up shows nothing for a programme

Catch-up covers the **7-day archive on 500+ channels**, not all 26,000. If the channel is outside that set, there is nothing to replay. If it is inside it and still empty, tell us the channel and the programme time.

## VOD library missing entirely

Almost always an M3U login. Switch to Xtream Codes — see [M3U and Xtream Codes](m3u-and-xtream-codes.md).

## It worked yesterday and not today

Check, in this order: the end date of your plan; whether someone else in the house is streaming; whether the router was restarted or replaced; whether the player updated itself overnight. One of those four explains it most of the time.

## What to send support

Whatever the error, these five lines get it solved fastest:

* the **exact** text of the message,
* the channel name, if it is channel-specific,
* the device and player,
* whether a phone on mobile data has the same problem,
* the time it happened.

WhatsApp **+33 7 56 75 67 97**, 24/7, usually answered in under 15 minutes.
