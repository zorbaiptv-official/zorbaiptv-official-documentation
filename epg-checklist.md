---
description: Fixing an empty or wrong TV guide on Zorba IPTV, in the order that actually solves it.
---

# EPG checklist

The EPG is the on-screen TV guide — what is on now, what is next, and what makes 7-day catch-up navigable. When it is blank or shifted, work down this list.

## 1. Give it time

On a first login the guide downloads in the background and can take **several minutes** over a slow connection. A guide that is empty ninety seconds after setup is not broken yet. Make tea.

## 2. Check you logged in with Xtream Codes

A plain M3U playlist often arrives with no guide attached. If you pasted a long playlist link, that is almost certainly the cause — switch to the three-field login. See [M3U and Xtream Codes](m3u-and-xtream-codes.md).

## 3. Force a refresh

Every player has one, under a slightly different name:

* **TiviMate**: Settings → EPG → *Update EPG now*
* **IPTV Smarters Pro**: Settings → EPG → *Auto update EPG* / refresh
* **OTT Navigator**: Settings → EPG → reload

If the refresh fails, note the error. "Download failed" is a network problem; "parse error" is a source problem and support needs to know.

## 4. Fix the time, not the guide

A guide that is correct but offset by a whole number of hours is a clock problem, not an EPG problem:

* Set the **device timezone** correctly, and enable automatic time.
* Check the player's own **EPG time shift** setting and set it to **0** unless you deliberately changed it.
* Daylight-saving changes are the classic trigger for a guide that was fine last week.

## 5. Accept that some channels have no data

Out of 26,000+ channels, a minority — small regional feeds, some 24/7 film channels, certain PPV entries — carry no programme data at all. That is the source, not your setup. The channels that matter for catch-up are the 500+ with the 7-day archive, and those carry proper data.

## 6. Clear and rebuild

As a last step in the player: clear the EPG cache (or remove and re-add the playlist), then let it download once, undisturbed, on a good connection.

## 7. Ask

If the guide is still empty across several categories after all of the above, message support with:

* the player and device you are using,
* whether you logged in with Xtream Codes or M3U,
* one or two channel names that show no data.

That is enough for us to tell whether it is your line or the source.

## Related

A guide problem is not a picture problem. If channels also stall or break up, start with the [buffering checklist](buffering-checklist.md) instead — fix the stream first, then the guide.
