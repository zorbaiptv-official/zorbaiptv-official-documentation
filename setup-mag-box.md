---
description: Configuring a MAG or other portal-based set-top box for Zorba IPTV using its MAC address.
---

# Setup: MAG and portal boxes

MAG boxes and their clones do not use a username and password. They identify themselves to the server with their **MAC address**, and the server sends back a portal.

## What we need from you

Find the MAC address and send it on WhatsApp:

* It is printed on a **sticker underneath the box**, and
* shown on screen under **Settings → System Settings → About** (or *Device info*).
* It looks like `00:1A:79:XX:XX:XX`.

Send the whole thing, including the colons, and tell us the box model.

## What happens next

We register that MAC on the panel and send you a **portal URL**. Then, on the box:

1. Go to **Settings → System Settings → Servers → Portals**.
2. Set **Portal 1 name** to `Zorba`.
3. Set **Portal 1 URL** to the address we sent, exactly.
4. Save, then **restart the box** — on most MAGs, press the remote's menu button and choose restart, or pull the power for ten seconds.

The portal loads on boot and the channel list appears.

## Important: the MAC is the account

Because the box's MAC *is* your identity on the server, two things follow:

* **Changing the box means telling us.** A new box has a new MAC and will not load the portal until we register it. There is no charge for this; just message us.
* **Do not share your portal URL.** Paired with a cloned MAC it is your whole subscription. See [Account safety](account-safety.md).

## Common MAG problems

| Symptom | Usual cause |
| --- | --- |
| "Portal not found" / blank screen after restart | A typo in the portal URL, or the box restarted before the setting saved |
| Portal loads but no channels | The MAC is registered on a different line, or the plan has expired |
| Everything stalls at peak hours | Network, not portal — see the [buffering checklist](buffering-checklist.md) |
| Box was working, now "your STB is blocked" | The MAC was changed, cloned, or the line was reset; message support with the MAC |

## Should you buy a MAG box?

If you already own one, it works well and the interface is pleasantly simple. If you are buying new, an Android TV box costs similar money, runs TiviMate, handles 4K better, and is not tied to a MAC address. See [Supported devices](supported-devices.md).
