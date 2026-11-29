# Zigbee coordinator (EmberZNet NCP) 9.1.1.2

**TubesZB MGM210 2022**, channel **latest**.

- Firmware version: 9.1.1.2 (replaces 9.1.1.1)
- SDK: Simplicity SDK 2026.6.1
- Serial: 115200 baud, no flow control
- Built from: [NabuCasa/silabs-firmware-builder@main (3bde94c204)](https://github.com/NabuCasa/silabs-firmware-builder/commit/3bde94c204d2829e6e31d82333f38a0a7a21d301)
- Built: 2026-11-29T21:19:53Z

EmberZNet NCP (EZSP) for ZHA / Zigbee2MQTT, 115200 baud, no hardware flow control

## Changes in NabuCasa/silabs-firmware-builder since 28cd284

- Avoid trust center address cache when sending with XNCP helper (#236) (3bde94c)
- Don't dereference a NULL header in the XNCP source route override (#269) (9442e8b)
- Reject duplicated ZigBeeAlliance09 transient keys in NCP DLK policy (#271) (067096f)
- Let components require their linker wraps (#266) (8c4d76a)
- Fix remaining linker wrap definitions (#263) (a6b3bbf)
- Stop the ZWA-2 LED-off glow from flickering (#262) (0d694cc)
- Keep ZWA-2 NVM restores from erasing the token page (#254) (bbbbf24)
- Check ZWA-2 app and GBL sizes against the bootloader's storage slot (#256) (a44cbce)
- Fix excluding archive members from LTO (#253) (6f82541)

Flash at your own risk; back up your Zigbee/Thread network first.
