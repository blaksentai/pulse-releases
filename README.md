# pulse-releases
Builds of Pokemon TCG Pulse for 3DS (CIA + latest.txt for the in-game updater). Personal, non-commercial; builds only.

## For the 3DS

**Install the newest Pulse:** in FBI, Remote Install → Scan QR Code:

![Pulse install QR](qr.png)

(The code points at `pulse.cia`, always the newest build. Or Remote Install → Enter URL:
`https://raw.githubusercontent.com/blaksentai/pulse-releases/main/pulse.cia`)

After that, Pulse's **Update** button (deck select) reads `latest.txt` here and installs new
versions itself. Each version is also kept by name (`pulse_v0.4.1.cia` ...).

**If an update fails on v0.4.2 or older** ("writing to the SD card failed"): those builds
all carried title version 0, so the 3DS refused to install one over another. Install
v0.4.3 once with the QR code above (FBI replaces the old copy; your settings and music
stay on the SD card). From v0.4.3 on, each build has a higher title version and the
Update button works.

## Music (for Pulse's boombox)

`music/` holds the tracks the boombox's **Get music** button copies to the SD card
(`sdmc:/3ds/pulse/music/`). All CC0, from OpenGameArt:
"Lofi Hip Hop Loop", "Chill Lofi", "Lofi Again", "Funky Hip Hop Lofi Jam" by omfgdude;
"since 2 am" by TAD (converted to 22 kHz mono WAV).
