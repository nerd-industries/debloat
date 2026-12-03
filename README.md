# debloat

Removes the PC maker's preinstalled software (HP, Dell, Lenovo, Samsung, Acer,
Asus) and the Windows extras customers don't use, and stops Windows from quietly
installing "suggested" apps again.

Served via Cloudflare Pages at **https://debloat.nerdyneighbor.net** so the latest
committed version always runs.

## Run it (elevated Windows PowerShell)

```powershell
irm debloat.nerdyneighbor.net | iex
```

It shows the PC maker and model, says what it will do, and asks you to type
`YES` before changing anything.

Non-interactive (RMM / SuperOps):

```powershell
$env:NN_DEBLOAT = 'yes'; irm debloat.nerdyneighbor.net | iex
```

## What it does

1. Makes a restore point: **Before Nerdy Neighbor debloat**.
2. Removes these Windows/Store apps for every user, and stops new accounts getting them:
   Xbox app and Game Bar overlays, Weather, News, Bing Search, Clipchamp, Copilot,
   Microsoft 365 Copilot (the Office hub app; Office itself stays), Teams (personal
   and new), Skype, People, Solitaire, Tips, Feedback Hub, Maps, Cortana, 3D Viewer,
   Print 3D, Mixed Reality, Sway, Office Lens, old OneNote, Mobile Plans, Dev Home,
   Power Automate, Journal, Sysinternals, Movies & TV, Family Safety, Remote Desktop
   (Store app), plus promos: Spotify, Disney+, Dropbox, TikTok, Candy Crush, LinkedIn,
   Facebook, Miro, Intel Unison, Lenovo Glance/Smart Appearance.
3. Turns off, for every user and for new accounts: suggested-app installs,
   Widgets, Recall, Copilot (Windows taskbar and Edge sidebar), Game Bar capture
   pop-ups, the "Learn about this picture" desktop icon, Edge's Surf game, and a
   few telemetry scheduled tasks.
4. Detects the PC maker and removes its software: e.g. HP Wolf Security, myHP,
   HP Support Assistant, HP Audio Control, Dell Optimizer, Dell SupportAssist,
   Lenovo Vantage, Lenovo Now and more.
5. Logs everything to `C:\ProgramData\NerdyNeighbor\debloat.log`. Restart afterwards.

## Kept on purpose

HP Smart, Photos, Media Player, Clock, Mail and Calendar, Calculator, Paint,
Notepad, Snipping Tool, Sticky Notes, Camera, Microsoft Store, Edge, Windows
Security, Quick Assist, Phone Link, Outlook, Get Help, the Xbox sign-in parts that
Minecraft and Game Pass games need, Intel graphics and Dolby audio control
panels, Spotlight lock-screen pictures, and the Start menu layout.

McAfee and Norton are not handled here: use `avremove.nerdyneighbor.net`.

## Caveats

- Removing the maker's apps also removes their extras, e.g. Lenovo Vantage's
  battery charge limit and HP Audio Control's settings. Drivers stay.
- Edge shows "managed by your organization" because Copilot/Surf are turned
  off by policy.
- Removed Store apps can be reinstalled from the Microsoft Store; Teams from
  teams.microsoft.com.
- Undo everything with the restore point.

## Credits and license

The HP/Dell/Lenovo/Samsung/Acer/Asus removal code is taken verbatim from
[Andrew Taylor's RemoveBloat.ps1](https://github.com/andrew-s-taylor/public/tree/main/De-Bloat)
(commit `ce39945`), GPL-3.0. The only change is that HP Connection Optimizer's
answer file is embedded instead of downloaded at run time. This repository is
therefore licensed under the GNU GPL v3.0 (see `LICENSE`).
