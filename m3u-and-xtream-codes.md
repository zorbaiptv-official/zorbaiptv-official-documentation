---
description: The difference between an M3U playlist link and an Xtream Codes login, and which one to use with Zorba IPTV.
---

# M3U and Xtream Codes

Your Zorba IPTV line can be used in two formats. Both reach the same channels. They differ in what comes with them.

## Xtream Codes login

Three separate fields — **server URL**, **username**, **password**. The player then asks the server for everything it needs.

* **Brings the TV guide** with it, automatically.
* **Brings the film and series library** (VOD) as browsable categories.
* **Keeps catch-up** working properly.
* **Organises channels into categories** the way the panel defines them.

This is the recommended option for every player that supports it.

## M3U playlist URL

One long link that already contains your username and password, usually ending in `type=m3u_plus&output=ts`.

* **Simple to paste** — useful on a device where typing is painful, or in VLC.
* **Often no VOD**, because a plain playlist is a list of live channels.
* **Guide is separate**: many players need an EPG URL supplied alongside, and some never populate it properly.
* **Treat it as a password.** Anyone who has the link has your subscription, because the credentials are inside it. See [Account safety](account-safety.md).

## Which to use

| Situation | Use |
| --- | --- |
| TiviMate, Smarters, OTT Navigator, any modern player | Xtream Codes |
| Quick test in VLC on a computer | M3U |
| A player that only accepts a playlist link | M3U |
| You want catch-up and the film library | Xtream Codes |

## Converting between them

You do not need to convert anything. Ask on WhatsApp and we send whichever format you need for the same line — they are two doors into the same account, and using one does not disable the other.

## Why a player sometimes shows fewer channels on M3U

A playlist is a snapshot taken when the link is generated. If categories were added afterwards, a stale playlist will not show them until the player refreshes it. The Xtream login asks the server every time and never has this problem — which is the practical reason to prefer it.

## Output formats

You may see `output=ts` or `output=hls` at the end of a playlist link. If a channel stutters on one and plays cleanly on the other, that is worth telling support: it narrows the problem down immediately. Most players handle both without being told.
