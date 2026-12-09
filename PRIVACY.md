# Privacy

*Last updated: 9 December 2026*

This page explains what the Hemisphere Launcher does with information about you: what stays on your PC, what goes to
Hemisphere's online services, which other services it talks to, and how long things are kept. In short: **no ads, no
analytics, no tracking, nothing sold**, and most of what the launcher knows about you never leaves your PC.

**Who is responsible:** Hemisphere SMP, the team that runs the Hemisphere Minecraft server and this launcher. For any
question or request about your data, contact the staff on [Discord](https://discord.gg/m3FGGUF).

## What stays on your PC

- **Your Microsoft sign-in.** You sign in on Microsoft's own page, in your web browser: the launcher never sees your
  password. The tokens it keeps to stay signed in are encrypted with Windows and never sent to Hemisphere.
- **Your settings, accounts and launcher history**, in one file (`launcher.dat`), encrypted with Windows whenever
  Windows allows it.
- **Your playtime as this PC saw it, your monthly recaps and your Wrapped**: worked out on your PC, never uploaded.
- **Your screenshots**, unless you propose one as a Home background (see below).
- **The launcher's log file**, with sign-in tokens masked.
- **A problem report**, if you make one: it is saved in your Downloads folder, with your Windows name and folders,
  sign-in tokens, e-mail and IP addresses, other accounts and (by default) chat lines removed. It is not uploaded
  anywhere: you choose whether to send it to the staff. The launcher remembers the Discord name you typed, to fill it
  in next time.

## What goes to Hemisphere's online services

Hemisphere's online services run on Cloudflare. When you use the features below, the launcher sends:

- **Who you are, proved without your password.** To use the friends, achievements and Shopping District features,
  the launcher proves which Minecraft account you play with, using a certificate signed by Mojang. Hemisphere receives
  your Minecraft name and UUID (your public account id), never your Microsoft or Minecraft tokens.
- **Your friends**: requests and invitations you send or accept, your friend list, whether you are hidden or have
  turned friends off, and the country flag you choose to show (optional). While the launcher is open, your friends can
  see that you are online, and when you are playing.
- **Your achievements**: the ones the launcher unlocks on your PC, and whether you share them.
- **The Shopping District**: the shops you own or manage, their offers and prices, the stock confirmations, and the
  shops you follow.
- **Screenshots you propose** as Home backgrounds, with their caption, if you propose any.
- **Launcher statistics**: once a day, a random id made for this installation and the launcher version. Nothing about
  you or your PC.

**Your time on the server** is counted by Hemisphere's services from the Minecraft server's public player list, every
minute, whether or not you use the launcher. It makes your playtime, your recaps from the server and the server
statistics.

Hemisphere's services keep a short technical record of each request (which feature, the launcher version, how long it
took), **without your IP address**. Your IP address is only used, in memory, to limit how often a page may be called
before you are signed in. Cloudflare, as the host, may keep its own technical logs under
[its privacy policy](https://www.cloudflare.com/privacypolicy/).

## How long it is kept

- Friend requests and invitations: until they expire. Online status: one hour.
- Shopping District: stock confirmations 90 days, the change history one year, followed shops up to 90 days.
- Proposed screenshots: the picture is removed after 60 days if nobody decided; decided proposals are deleted after
  one year.
- Launcher statistics: deleted 183 days after the installation was last seen.
- Shopping District visit statistics, if the staff turn them on: pseudonymous, raw data 7 days, visits 31 days.
- Your account, playtime, achievements and history on the server: kept while Hemisphere runs, so they stay with you
  from one PC to another and from one year to the next, and deleted when you ask (see below).

## Other services the launcher talks to

These services see your IP address, like any website you visit, and follow their own privacy policies:

- **Microsoft, Xbox and Mojang**: sign-in, Minecraft and Java downloads, your skin and cape.
- **Fabric** and **Modrinth**: the mod loader, and the mods, resource packs and shaders you browse or install.
- **GitHub**: launcher updates, news and the mod pack list.
- **mcsrvstat.us**: whether the Hemisphere server is online.
- **Hemisphere's live map** and **the rules page** of
  [hemispheresurvival.club](https://hemispheresurvival.club/), when you open them.
- **Discord**: while you play, your Discord status shows "Playing on Hemisphere SMP", through the Discord app on your
  PC. You can turn it off in Settings.

## Your rights

You can ask to see the data Hemisphere keeps about you, to correct it, to receive a copy of it, or to have it deleted,
and you can object to its use. Ask the staff on [Discord](https://discord.gg/m3FGGUF); we answer within 30 days. Some
things you can do yourself at any time: stop sharing your achievements, turn friends off, withdraw a proposed
screenshot, sign out (which removes your account from the PC). If you are a parent, you can ask the same for your
child.

If you think we do not respect your data, you can also complain to your data protection authority (in France, the
[CNIL](https://www.cnil.fr/)).

## Changes

When the launcher starts handling your data differently, this page changes first, with its date at the top.
