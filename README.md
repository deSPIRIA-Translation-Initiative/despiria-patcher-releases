# deSPIRIA English Patcher

Download host for the deSPIRIA English fan translation patcher.

**The full-game English translation (v1.0) is available now** under
[Releases](../../releases), in three forms: a Windows setup program, xdelta
patches, and DCP patches for Universal Dreamcast Patcher.

## What it is

deSPIRIA (Atlus, Sega Dreamcast, 2000) was released only in Japan. This is the
English fan translation: you supply your own dump of the original disc, and the
patch produces a patched, playable image.

No game data is distributed here. The patches are useless without a disc you
already own.

## How to use it

Every form produces the same English game, in the same two flavors: ***Original***
(original enemy health, encounters and rewards) and ***Swift*** (shorter regular
fights, fewer random encounters, faster MIND visuals, rewards rebalanced). Choose
from one of the following installation methods:

- **Windows setup program** (`deSPIRIA-English-Translation-Setup.zip`): extract
  it and run the patcher, point it at your own GDI or CHD dump, and follow the
  wizard. This is the only form that also offers the optional VMU party status
  display and the Save Editor. ***Not available for macOS or Linux.***
- **xdelta patches** (`deSPIRIA-English-v1.0-xdelta.zip`): patch `track03.bin`
  of your own GDI dump with xdelta3 (or a GUI such as Delta Patcher) ***on any OS***.
  The zip's README has the source checksum to check first and the patched
  checksums to check after.
- **DCP patches** (`deSPIRIA-English-v1.0-dcp.zip`): use these with Derek
  Pascarella's
  [Universal Dreamcast Patcher](https://github.com/DerekPascarella/UniversalDreamcastPatcher),
  which runs on ***Windows, Linux, and macOS***. It accepts GDI, Redump CUE/BIN, or
  CHD dumps of the original disc, applies the patch, and writes the patched
  game back out in any of those formats. The zip's README has the steps and the
  checksums to check your result.

## Repository contents

This repository holds release binaries and nothing else. Source, tooling, and
translation work live elsewhere and are not public.

That is not permanent. The full contents will be made public once the
translation is complete, or if the team were to disband before then (very
unlikely).
