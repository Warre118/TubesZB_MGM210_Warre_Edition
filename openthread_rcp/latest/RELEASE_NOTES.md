# Thread / Matter radio (OpenThread RCP) 3.1.1.1

**TubesZB MGM210 2022**, channel **latest**.

- Firmware version: 3.1.1.1 (replaces 3.1.1.0)
- SDK: Simplicity SDK 2026.6.1
- Serial: 115200 baud, no flow control
- Built from: [NabuCasa/silabs-firmware-builder@main (e17a5498ab)](https://github.com/NabuCasa/silabs-firmware-builder/commit/e17a5498abeb43b4e12d34c219f62d2c67304814)
- Built: 2026-12-02T21:23:46Z

OpenThread RCP (Thread / Matter border router radio), 115200 baud, no flow control

## Changes in NabuCasa/silabs-firmware-builder since 28cd284

- Update changelog entries and bump versions for beta (#275) (e17a549)
- Read the QMA6100P with non-blocking `sl_i2c` transfers (#260) (a1baa85)
- Move complex processing out of the LED effects tilt monitor ISR (#259) (e5e0bc4)
- Bump `OPENTHREAD_CONFIG_MLE_MAX_CHILDREN` (#273) (6029b7c)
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
