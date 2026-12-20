# Development

## Repository layout

| Path | What |
|---|---|
| `mdadm/super-amd.c` | the metadata handler |
| `mdadm/mdadm-amd.patch` | the whole change to upstream mdadm (`super-amd.c` and small changes of common code), against mdadm `58489627` ([md-raid-utilities/mdadm](https://github.com/md-raid-utilities/mdadm)) |
| `mdadm/series/` | the same change as a series of patches, as it would go upstream ([below](#the-patch-series)) |
| `mdadm/upstream/` | fixes of upstream mdadm on their own, one per patch, against `58489627` |
| `packaging/arch/` | Arch Linux: one PKGBUILD for `mdadm-amd` (replaces `mdadm`; udev rule, mkinitcpio hooks) and the optional `md-bitmap-ext-dkms` |
| `packaging/dracut/` | dracut module `90amdraid` |
| `packaging/dkms/` | DKMS sources of `md_mod` with the md bitmap fix, for Linux 6.18.57–6.18.68 and 7.3.0–7.3.9, `install.sh`, which installs them on distributions without the Arch package, and `md-bases.sh`, which tells the stable releases that share these files |
| `kernel/` | the md fix for the write-intent bitmap of external metadata (Intel IMSM too) on kernels 6.18 and later: two patches |
| `kernel/blk-discard/` | a block layer fix: `discard_max_bytes` can be set again after it was set to 0 (kernels from 6.17, 6.12.42 on); for mainline, 7.3.1 and 6.12 |
| `util-linux/` | an optional libblkid prober: `blkid` and udev then see the disks as `amd_raid_member` |
| `tools/` | `amdraid_dump.py`, `amdraid_fix_legacy.py`, `imsm-bitmap-probe.sh` ([usage.md](usage.md#tools)) |
| `tests/` | the test suite: `run.sh`, its stages, fixtures ([tests/README.md](https://github.com/exeroom536/mdadm-amd/blob/main/tests/README.md)) |
| `test-data/` | a public CC0 dump of an X399 RAID10 ([PlaidPiper/x399-raidcore-fixtures](https://github.com/PlaidPiper/x399-raidcore-fixtures)) |


## The patch series

`mdadm/series/` has 178 patches; each builds on its own with gcc and clang without new warnings, and together they
give the tree of `mdadm-amd.patch`.

- **1–40 change common mdadm code**, one change each.
  - 1–9 fix bugs of upstream and apply to it as they are: `Manage_remove()` arguments swapped since 2017; an fd of
    mdmon leaked on every removal md refuses; a faulty device removed by hand that keeps a spare out for good;
    mdmon reading an array it has just freed when a member fails with a spare in the container (found with
    AddressSanitizer); `--create` of a container failing when the bitmap question is answered yes; mdmon running an
    array again that `mdadm --stop` stopped while mdmon wrote its metadata (seen with AMD; Intel IMSM takes the same
    path, not tried); 7 works around a bug of md in kernels 6.6 to 6.17 and the stable 5.15.y to 6.12.y: right
    before a grown RAID0 turns from raid4 back into raid0, `--grow` keeps the I/O md accepts to one chunk, which
    md would otherwise map to the wrong places (seen with md 1.2, IMSM and AMD); 8 and 9: mdmon handing an array
    to its manager twice - a double free, or the free of a live array of another volume - when md stops the array
    while mdmon adds a spare to it (seen with AMD on `mdadm --stop` of a container; 9 also with IMSM, through a
    debug hook). 2–5 were reproduced with Intel IMSM.
  - 10–14, 16, 17, 23, 24 and 25 fix other things that are not AMD-specific (10, 12, 13, 23 and 25 reproduced
    with IMSM): among them an mdmon that is a zombie in the shutdown ramfs no longer taken for running (12), and
    no "has wrong uuid" about the other arrays of a container when one of them is assembled (23); 21 makes
    `--create` recognise XFS, btrfs, LUKS and LVM on a device, as it does ext2/3/4 and ReiserFS.
  - 15, 18–20, 22, 26–28, 37 and 38–40 give metadata handlers what AMD needs and export two helpers; 27 and 28
    let `--grow` change the number of disks and the size of a member array that md still keeps read-only
    (read-auto); 37 lets a format keep a member failure to the member array md failed it in, as AMD does.
  - 29–36 let external metadata run a reshape that moves the data, as AMD's migrations do: md gets the new data
    offsets the metadata records (also when the reshape goes on after a restart), the metadata handler keeps md
    behind its own log (RAID5 and RAID10), a reshape stopped before it moved anything goes on from its start, the
    arrays of a container left midway go on one after another, and data that move up are reshaped backwards,
    held - and found by `--grow --continue` - where they are, counted from the end (35, 36).
- **41–61 add the handler step by step**: reading and assembly, mdmon, rebuilds, creation, `--add` and volume
  updates, dedicated spares, the firmware's checks, RAIDABLE → RAID1, growing in place and RAID0 → RAID10, the md
  write-intent bitmap, more disks for a RAID5 and RAID1 → RAID5, more disks for a RAID0, the stripe size, a
  second migration of data a migration moved already (in place, through AMD's log of the data) and the stripe
  size of such data (back up from the end), the log of a growth in place a region behind md (56), the end
  of a migration the AMD driver carried out itself: its "100 %" short of 100 % and its log "completed" (57,
  58), a stale member of an uninitialized volume that the BIOS took out of one LD copy, recorded offline as
  the initialization ends (59), and the super of the container read once by mdmon's manager, which md may
  stop a volume under (60, 61). Each stage builds on its own and refuses what it does not support yet
  before writing anything.
- **62** documents the format in `mdadm(8)` and `mdadm.conf(5)`.
- **63–145 came with 1.6.5**, in the order they were made: each new feature of the handler with the common code it
  needs right before it, and its paragraph of `mdadm(8)` in it or right after it.
  - Common code for the features: spares at create time for a member array (70), the one-volume rule of a takeover
    left to the metadata (74), `--update` words for a subarray - `hidden`, `background-scan`, `prefer-read-0/-1`
    (89, 91, 96), md's write-mostly flag for a member of external metadata (94), a metadata handler zeroing the
    members of a new array (100, 101), a RAID0 or linear member array marked `-` starting read-only (103), `--force`
    reaching the handler of a container member (105), `--replace` and `--replace --with` of a member of a member
    array (109, 110, 113), `--grow --add` of a linear member array (128), and `mdadm.conf` lines that name a
    container whose UUID moved, followed by its members (144, 145).
  - Fixes of common code, also for other metadata: a takeover that took the mirrors out before the metadata refused
    it, leaving the array degraded (73); mdmon's manager answering the ping before it had looked at a new member
    array (85); a monitor thread stack below what glibc takes, so that mdmon locked 8 MiB of default stack in memory
    (84); `--grow` waiting the whole timeout for a delayed reshape md had started (130); a trailing newline md
    sometimes shows in `metadata_version` (131); `block_monitor()` writing back an empty version that took a member
    array out of its container (133); `--level` of a member array still read-auto (134); a reshape manager that wakes
    late and finds its array stopped and assembled again under its name (135, 136, 142); IMSM taking the slot of a
    disk a migration adds from the old map, past its end (138; found with AddressSanitizer); writes held off while
    md starts a reshape (140), without which RAID10 on kernels before 7.3 could write to the wrong place; and a typo
    in an upstream test (141).
  - The rest is the handler (`super-amd.c`) and `mdadm(8)`: hidden volumes and the background scan, the mirror AMD
    reads from, `--write-zeroes`, `-A --force` of a volume with failed members and deleted volumes in `--examine`,
    `--replace`, spare groups, RAIDABLE → RAID0, RAID10 → RAID0, the chunk of a RAID0, `--kill-subarray` of any
    stopped volume, copies of a disk, volume names and the write cache as AMD has them, a Volume grown by a disk,
    the late reshape manager (137, 143), and fixes found on the way.
- **146–167 came with 1.6.6**: fixes from a review of 63–145 and from the tests, in the order they were made.
  - Common code: `--force` given to the handler for the member array being assembled only (148); a disk dropped
    from an AMD set no longer leading `mdadm.conf` lines to its own container (147); `map_locked()` (152);
    a member array named `md_<name>` made again by name after `--grow --add` (154, 155); `--monitor` saying that
    `mdadm.conf` names a container by an old UUID (161); the monitor waking mdmon's manager when a metadata
    handler asks for a check, without which a migration could wait for good (165).
  - The handler: a member failing during `--replace` (162), what the AMD driver moved of a RAID0 stripe size
    change put back before md goes on (163, 164), a failed new mirror no target of a migration (166), and smaller
    fixes and cleanups (146, 149–151, 153, 156–160); `mdadm(8)` on the write cache of a label (167).
- **168–178 came with 1.6.7**: `--assemble --force` of a migration the AMD driver failed
  (168, 169; `mdadm(8)` 170); no AMD driver cache in the layout a stripe size change makes until it ends (171; `mdadm(8)`
  172); RAID0 → RAID10 with no new mirror in service ended at once (173, 174); no freeze of md from mdmon's monitor
  when a member fails during `--replace` (175); in common code, mdmon's manager no longer forgetting to remove a
  failed disk the monitor marked while it removed another, nor looking for a spare too early (176, an upstream bug);
  the handler asking for a spare once a disk has caught up with the live configuration (177); `-E` showing the AMD
  transform progress in per cent, not in thousandths of one (178).

`mdadm/upstream/` has the upstream fixes as stand-alone patches: `sha1.c` computing a wrong hash on big-endian
hosts and the 0.90 homehost match that depends on it, the mdmon use-after-free (patch 4 of the series), and the
bitmap question for containers (patch 5).

## Building and testing

Build as in [install.md](install.md#building-mdadm-from-source). With the patch applied, upstream's own test suite
runs as usual (`./test`); it needs devices of 1 GiB or more.

The test suite of this project is in [tests/](https://github.com/exeroom536/mdadm-amd/blob/main/tests/README.md): 1209 checks on loop devices, with the metadata of
real disks and of the emulated board as fixtures; `sudo tests/run.sh /path/to/upstream-mdadm` runs it in about 110
minutes. Metadata dumps from other boards help most —
`tools/amdraid_dump.py <disk> --brief --ring`, or the first 12 MiB of a member
(`dd if=/dev/sdX of=member.img bs=512 count=$((0x6000))`).
