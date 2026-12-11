# Dual boot: PROTO X + Bruce

Run both firmwares on one ESP32-S3. PROTO X lives in app slot 0 and
boots by default. Bruce lives in slot 1. You switch with a menu item on
each side; the choice is saved in the `otadata` partition and survives
power cycles.

You cannot merge two finished `.bin` files. Both firmwares have to be
rebuilt from source against the shared partition table in
`dualboot_16MB.csv`, because Bruce also ships a SPIFFS of assets that has
to sit at a fixed offset. PROTO X stores everything on the SD card, so it
does not touch that SPIFFS.

## Flash map (16MB)

| Partition | Offset     | Size   | Holds                          |
|-----------|------------|--------|--------------------------------|
| nvs       | 0x9000     | 20KB   | settings (shared)              |
| otadata   | 0xe000     | 8KB    | which slot boots               |
| app0      | 0x10000    | 4MB    | PROTO X                        |
| app1      | 0x410000   | 4.9MB  | Bruce                          |
| spiffs    | 0x8C0000   | 7.2MB  | Bruce assets                   |
| coredump  | 0xFF0000   | 64KB   | crash dumps                    |

## Build settings that MUST match on both

Flash the bootloader once (PROTO X's upload does it). Its flash/PSRAM
config has to suit both builds, so set both to the S3-N16R8 profile:

- Flash size: 16MB
- Flash mode: QIO, 80MHz
- PSRAM: OPI (8MB)
- Partition scheme: this CSV

Mismatched flash/PSRAM flags are the usual cause of a boot loop after the
switch.

## Building

**PROTO X (Arduino IDE / arduino-cli):** drop `dualboot_16MB.csv` into the
sketch folder renamed to `partitions.csv`. The arduino-esp32 core picks up
a `partitions.csv` in the sketch dir automatically. Build and upload
normally. This writes the bootloader, the partition table, and PROTO X
into app0.

**Bruce (PlatformIO):** point its env at the same table and build:

    board_build.partitions = dualboot_16MB.csv

Then grab the built `firmware.bin` and `spiffs.bin` (or `littlefs.bin`,
whichever Bruce produces) from `.pio/build/<env>/`.

## Flashing Bruce into slot 1

After PROTO X is flashed, add Bruce without touching the bootloader or
partition table:

    esptool.py --chip esp32s3 -p <PORT> write_flash \
      0x410000 bruce_firmware.bin \
      0x8C0000 bruce_spiffs.bin

Do not run a full Bruce upload here, it would overwrite app0.

## Switching

- In PROTO X: Settings -> Boot Bruce.
- In Bruce: the matching "Boot PROTO X" entry (see the patch).

If "Boot Bruce" says BRUCE NOT FOUND, slot 1 is empty or the image is bad,
reflash the two Bruce bins above.

## Maintenance note

Every time you reflash PROTO X from Arduino, it rewrites the bootloader
and partition table but leaves slot 1 alone, so Bruce stays put. If you
ever erase the whole chip, you reflash both.
