# PitCheck updates

Locked, signed firmware for PitCheck, a plug-in network tester. This is where a PitCheck looks when someone allows updates over the network cable (More, System info, Updates).

| Folder | Hardware |
|---|---|
| `t-eth-lite-s3` | LilyGO T-ETH-Lite S3 (ESP32-S3, 16 MB flash, 8 MB PSRAM): every PitCheck |
| `t-display-c5` | LilyGO T-Display C5 (ESP32-C5, 16 MB flash, 8 MB PSRAM): the screen in a PitCheck Pro |

Each folder holds `newest.txt`, which says what's new and carries the maker's signature, and the update it names. The updates are encrypted: only a PitCheck on version 1.15.0 or later can open one, and it checks the signature and the whole file first.

**To install by hand:** download the `.bin` file, then on PitCheck open More, Settings, Update firmware and choose it. A Pro takes both files, one after the other: the screen's first.

**Still on 1.14.1 or older?** Ask whoever looks after your PitCheck for the 1.15 file, and install it once by hand. After that, updates come from here.

The source code isn't here. Licences for the open-source parts inside the firmware are in [THIRD_PARTY.md](THIRD_PARTY.md).
