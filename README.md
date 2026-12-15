# Everdrive GB X7 Cover Art

## Quick install

**Requires:** EverDrive GB X7 · OS 1.06 / FPGA 07 · Your own artwork (use [Mini Scraper ↗](https://github.com/tzubertowski/mini-scraper-cfw), [LaunchBox ↗](https://www.launchbox-app.com/) or a similar tool)

1. **Back up your SD card.** `GBCSYS/GBCOS.BIN` must be [original OS 1.06](https://krikzz.com/pub/support/everdrive-gb/x-series/OS/GBC-OS-v1.06.zip)
2. **[Open web app ↗](https://lemoncoda.github.io/everdrive-gb-x7-cover-art/)** in desktop **Chrome or Edge**.  
   (or [Download ZIP](https://github.com/LemonCoda/everdrive-gb-x7-cover-art/releases/download/v0.12.4/Everdrive-GB-X7-Cover-Art-v0.12.4.zip) → extract → open **START.html**)
3. **Choose SD card** → select the root of the SD card itself (the root folder contains `GBCSYS` etc.) → allow read/write access → **Install menu**.
4. Put your artwork in separate **GB** and **GBC** folders on the card. Select them in the app → **Build covers** → wait for **“You're all set!”** → safely eject.

**Artwork:** You'll need to supply your own artwork. Use tools like [Mini Scraper ↗](https://github.com/tzubertowski/mini-scraper-cfw), [LaunchBox ↗](https://www.launchbox-app.com/) or similar to scrape your own.  
Put them in separate folders for GB and GBC. Example: `/GB/Imgs/GBgame(USA).png` and `/GBC/Imgs/GBCgame(USA).png`  
Your existing ROM folder layout can stay as it is. Example: `/GB/GBgame(USA).gb` and `/GBC/GBCgame(USA).gbc`  
The .png file names must match the respective rom names.

To undo the installation, restore your backed-up `GBCSYS/GBCOS.BIN`.

## In action

<table>
<tr>
<td align="center"><a href="pictures/menu.jpeg"><img src="pictures/menu.jpeg" width="180" alt="Twelve-row game menu with a cover thumbnail on a Chromatic"></a><br><sub>12-row menu</sub></td>
<td align="center"><a href="pictures/full-preview.jpeg"><img src="pictures/full-preview.jpeg" width="180" alt="Full-screen cover preview on a Chromatic"></a><br><sub>Full-screen preview</sub></td>
<td align="center"><a href="pictures/everdrive-x7.jpeg"><img src="pictures/everdrive-x7.jpeg" width="180" alt="EverDrive GB X7 inserted in a Chromatic"></a><br><sub>EverDrive GB X7</sub></td>
</tr>
</table>

**Controls:** ↑/↓ move across pages · ←/→ jump a page · **START** opens a cover · **B/START** closes it.

## Key Features

- Display mini cover art directly inside your file browser.
- View full screen cover art in higher resolution using the START button.
- Move across pages using ↑/↓ for continuous scrolling.
- The stock firmware with added cover art. Simple, efficient and performant.
- Super easy and low weight installer. Only using a single .html file for installation. Working fully offline too.

## Further Notice

- The artwork can look slightly washed out due to the nature of certain LCD screens such as on the chromatic. This is completely normal and simply the way these devices portray colors.

No games, source artwork or original firmware are bundled. Independent community project; not affiliated with Krikzz or ModRetro.
