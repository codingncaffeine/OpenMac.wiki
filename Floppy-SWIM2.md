# Floppy SWIM2

The Quadra's floppy controller is a SWIM2 driving an internal SuperDrive.
OpenMac models the controller's probe-and-command surface, and — as on the
Classic — serves the driver's data transfers at driver level rather than
emulating MFM bit cells. See [[Disk IWM and Sony]] for the reasoning behind that
choice; this page covers what is different here.

Registers are at `$50F1E000` in the [[Quadra 650]] I/O window.

## Serving `.Sony` Prime

The ROM's own `.Sony` driver is left in place and running. Its DRVR header is at
`$4086C3E0`, and Prime is header + `$26` — so the machine hooks `$4086C406`.
**The driver also executes through its 24-bit alias**, so `$0086C406` is hooked
as well; a hook on only one face works until the day the guest calls through the
other one.

The hook serves the request by offset out of the mounted image, honours all four
positioning modes, updates `ioActCount` and `dCtlPosition`, and returns through
`jIODone`. Serving only the two modes the File Manager usually sends is a subtle
way to read the wrong part of a disk: "from the mark" is not "at the mark".

⚠ Buffer pointers arrive with **Memory Manager flag bits in the high byte**
whenever the caller's heap manages 24-bit master pointers — Apple's own
installer's does. Serving such a pointer raw bus-faults on the flag, the read
completes with an I/O error, and the installer cancels the whole installation.
Strip the flags, but only when the address is not already inside fitted RAM:
above 16 MB the high byte carries real address bits.

## Probe behavior

Several bring-up failures here were the controller answering probes it should
have ignored:

- **The second drive position does not exist.** Answering its sense lines
  conjures a phantom drive 2, and the install disk mounts twice.
- **Command strobes must honour the phases output-enable nibble and the drive
  select.** Without that, the ROM's power-on phase walk and the driver's
  init-time eject of the absent second drive both land on the real mechanism —
  and throw the boot floppy out of the drive.
- **Status $6 (`SWITCHED`) is active high**, and writing register 001
  acknowledges it. This is the self-eject path; get the polarity wrong and the
  drive reports a disk change forever.

## Media, containers and write-back

The drive accepts 400K, 800K and 1.44 MB images. DiskCopy 4.2 and MacBinary
wrappers are peeled on the way in — and this is the part that needs care:

> Writing raw sectors back over a wrapped file destroys it. The header is not
> part of the volume.

So the peeled pieces (the MacBinary header and resource fork, the DiskCopy
header and tag block) are kept, and the file is **reassembled** on the way out.
An untouched disk comes back byte-identical; a written one keeps its size and
differs only in the sectors that changed plus a refreshed checksum, and mounts
again when re-inserted.

Write-back happens when the drive goes empty — whoever emptied it — and when the
machine shuts down, and never for a write-protected disk.

## Ejecting

The front end's Eject is not the Finder's. It **stages** a request (it runs on
the host UI thread; guest code belongs to the emulation thread) and completes it
at a frame boundary, in an order that turns out to be the whole problem:

1. `_FlushVol`
2. `_Eject` — the call Special ▸ Eject Disk issues
3. remove the medium
4. clear `dsDiskInPlace`, three bytes before the drive queue element

Unmounting while the disk is still seated lets the driver's next poll
re-announce it and the volume comes straight back. Removing the medium without
telling the guest leaves a mounted volume with nothing behind it, offline
forever. And a disk offered while one is already seated is **not** swapped in
place — the outgoing one ejects properly, the drive sits empty for a beat, and
only then does the new one seat. Seating in the same frame means neither the
driver nor the host ever observes an empty drive, so nothing mounts and nothing
is written back.

## Related

[[Quadra 650]] · [[Disk IWM and Sony]] · [[Boot Process]]
