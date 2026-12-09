# Security policy

Thank you for helping keep Hemisphere players safe.

## Reporting a vulnerability

**Please do not open a public issue for a security problem.** Report it privately instead:
[**Report a vulnerability**](https://github.com/Kyoonit/Hemisphere-Launcher/security/advisories/new) (the Security tab
of this repository). Only the Hemisphere team can read it.

Please include:

- the launcher version (shown in Settings, under "Launcher version");
- what you did, what happened, and what an attacker could do with it;
- the steps to reproduce it, if you have them.

We read every report and answer within 7 days. Please give us the time to fix the problem and ship an update before you
talk about it publicly. There is no bug bounty.

## Supported versions

Only the latest release is supported. The launcher updates itself: within 4 hours of a release, every open launcher
downloads the new version in the background and offers to restart; the others get it the next time they are closed. A
fix therefore reaches every player without anything to do on their side.

## Scope

In scope:

- the Hemisphere Launcher for Windows, as published on this repository's
  [Releases](https://github.com/Kyoonit/Hemisphere-Launcher/releases) page;
- its update channel and the news and mod pack files it downloads (the `content` folder of this repository);
- the Hemisphere online services the launcher talks to (friends, achievements, the Shopping District).

Out of scope:

- Minecraft itself, Microsoft and Mojang accounts and services, Modrinth, and the mods themselves: please report those
  to their authors;
- the Hemisphere Minecraft server and its plugins: tell the staff on [Discord](https://discord.gg/m3FGGUF);
- denial of service, load tests and automated scanners against the Hemisphere services (please do not run them: they
  share their capacity with every player), and social engineering of players or staff.

## What is already in place

- **Signed updates.** Every update is signed with Hemisphere's release key, which never leaves the team's hands and is
  not stored on GitHub. An installed launcher installs an update only if its signature matches a key built into it, so
  a stolen GitHub account could not push a malicious update.
- **Signed content.** The news and the mod pack list the launcher downloads are signed, and checked before use.
- **Your Microsoft sign-in stays on your PC.** The launcher never sees your password: you sign in on Microsoft's own
  page, in your web browser. The tokens it keeps are encrypted with Windows (DPAPI) and only work for your Windows account on that PC.
- **A locked-down app.** The launcher cannot be turned into a script runner or a debugging target (Electron fuses), and
  it only runs code from its own integrity-checked archive.

The installer is not signed with a code-signing certificate yet: the first time, Windows SmartScreen may show
"unknown publisher". Only download the launcher from this repository's
[Releases](https://github.com/Kyoonit/Hemisphere-Launcher/releases) page.
