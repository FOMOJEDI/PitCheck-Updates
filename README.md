# PitCheck updates

Locked, signed firmware for PitCheck, a plug-in network tester. This is where a PitCheck looks when someone allows updates over the network cable (More, System info, Updates).

| Folder | Who it's for |
|---|---|
| `t-eth-lite-s3` | **PitCheck Base** |
| `t-eth-lite-s3-pro` | **PitCheck Pro**, the network board |
| `t-display-c5` | **PitCheck Pro**, the screen |

Each model only sees its own updates, and won't take another's. The hardware is LilyGO's T-ETH-Lite S3 (both models) and T-Display C5 (the Pro's screen).

Each folder holds `newest.txt`, which says what's new and carries the maker's signature, and the update it names. The updates are encrypted: only a PitCheck on version 1.15.0 or later can open one, and it checks the signature and the whole file first.

**To install by hand:** download the `.bin` file, then on PitCheck open More, Settings, Update firmware and choose it. A Pro takes two, one after the other: `PitCheck-screen-...` first, then `PitCheck-Pro-...`.

**Still on 1.14.1 or older?** Ask whoever looks after your PitCheck for the 1.15 file, and install it once by hand. After that, updates come from here.

The source code isn't here. Licences for the open-source parts inside the firmware are in [THIRD_PARTY.md](THIRD_PARTY.md).
