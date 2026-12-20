---
title: mdadm-amd — AMD RAIDXpert2 (RAIDCore) arrays on Linux with mdadm
description: Run AMD RAIDXpert2 / RAIDCore RAID arrays (X399, X570, X670, X870) on Linux with mdadm and the kernel's own md driver, without the rcraid binary module. Arrays stay usable by the BIOS and Windows.
---
**AMD RAIDXpert2 arrays on Linux with the kernel's own md — no `rcraid` blob.**

[Source on GitHub](https://github.com/exeroom536/mdadm-amd) · [Русский](https://github.com/exeroom536/mdadm-amd/blob/main/README.ru.md) · [Install](install.md) · [Usage](usage.md) · [Testing](testing.md) ·
[Format](format.md)

AMD RAIDXpert2 ("RAIDCore") is the RAID built into AMD chipsets (X399, X570, X670, X870…). Its arrays are made in
the BIOS menu or by the Windows driver and kept in undocumented on-disk metadata; for Linux AMD offers only
`rcraid`, an out-of-tree binary module. This project teaches **mdadm** that format (`--metadata=amd`), the way it
already handles Intel IMSM: md runs the arrays, the disks stay on the stock `ahci`/`nvme` drivers, and `mdmon`
keeps the metadata where the BIOS and Windows expect it.

> **Warning**
> **Experimental.** mdadm-amd writes RAID metadata, and a bug can cost you an array. Back up first, try it on spare
> disks first, and never load `rcraid` on the same disks at the same time. It has been tested on one AMD board.
>
> **1.6.6: update to 1.6.7.** If a member fails while another is being replaced (`--replace`), 1.6.6 `mdmon` can
> hang, and every write to the volume with it ([CHANGELOG](https://github.com/exeroom536/mdadm-amd/blob/main/CHANGELOG.md)). 1.6.5 and earlier: update too.

## Features

- **Assemble and run** the arrays the BIOS and Windows make: Volume, RAID0, RAID1, RAID10, RAID5 and RAIDABLE, on
  SATA and NVMe; single-disk Legacy (non-RAID) records are kept as they are.
- **Create** containers and volumes that the BIOS menu and the Windows driver show as Normal.
- **mdmon** keeps the volumes' state, initializes them, and rebuilds onto spares or a returning disk the way the AMD
  driver does; an interrupted rebuild goes on after a reboot from where it stopped.
- **Migrate** as AMD does: a RAIDABLE volume into a RAID1 or a RAID0; a RAID1, RAID10 or RAID5 to a larger size in
  place; a RAID0 into a RAID10 and back; more disks for a RAID0 or a RAID5; a RAID1 of two into a RAID5; one more
  disk at the end of a Volume. A migration stopped midway goes on at the next assembly; the AMD drivers finish one
  this mdadm started, and the other way round.
- **Change the stripe size** of a RAID0, RAID5 or RAID10 in place (`--grow --chunk`), which AMD's own tools cannot
  do; the BIOS menu and the Windows driver take the result.
- **Manage** as AMD's tools do: replace a disk while the volume runs (`--replace`), delete any volume, hide one, set
  its preferred mirror and background scan, zero it at create, free a disk, force a volume with failed members
  back, re-create a deleted one.
- **Boot from a volume**: mkinitcpio, initramfs-tools and dracut, with a clean shutdown of the root volume.
- **md write-intent bitmap** for RAID1, RAID10 and RAID5: after a crash only the parts being written are resynced.
- **Repairs** the Legacy record of the system disk that the BIOS menu can break.

| Level | Assemble | Create | Notes |
|---|:---:|:---:|---|
| Volume (linear) | ✓ | ✓ | needs the `md-linear` kernel module |
| RAID0 | ✓ | ✓ | |
| RAID1 | ✓ | ✓ | 2 disks |
| RAID10 | ✓ | ✓ | 2 × n disks |
| RAID5 | ✓ | ✓ | 3 to 8 disks |
| RAIDABLE | ✓ | ✓ | one disk, grows into a RAID1 or a RAID0 |
| RAID6, RAID50 | — | — | no AMD platform is known to enable them |

## Quick start

Build and install: see [docs/install.md](install.md) for Arch Linux, Debian and Ubuntu, Fedora, RHEL and its
rebuilds, and openSUSE. On Arch Linux:

```sh
sudo pacman -S --needed base-devel git
git clone https://github.com/exeroom536/mdadm-amd.git
cd mdadm-amd/packaging/arch
cp ../../mdadm/mdadm-amd.patch ../dkms/* .
makepkg -s
sudo pacman -U mdadm-amd-[0-9]*.pkg.tar.zst
```

Arrays made in the BIOS are assembled by udev at boot, or by hand:

```sh
sudo mdadm --assemble --scan
cat /proc/mdstat
sudo mdadm --examine /dev/sda           # what the AMD metadata on a disk says
```

Make a new set of disks and a RAID1 on it:

```sh
sudo mdadm --create /dev/md/amd0 --metadata=amd --raid-devices=4 /dev/sd[abcd] --run
sudo mdadm --create /dev/md/data --level=1 --raid-devices=2 --size=100G /dev/md/amd0
```

More — spares, RAIDABLE, the md bitmap, failed disks, booting — in [docs/usage.md](usage.md).

## Limitations

- One AMD board tested so far; NVMe arrays only in emulation. See [docs/testing.md](testing.md).
- Migrations tried on real hardware, with the BIOS menu and Windows: growing a RAID1, a RAID10 or a RAID5 in place,
  RAID0 → RAID10, more disks for a RAID0 or a RAID5, a RAID1 of two into a RAID5, the stripe size of a RAID0, a
  RAID5 and a RAID10. RAIDABLE → RAID0, RAID10 → RAID0, a Volume grown with `--add` and
  `--replace` only in emulation (the BIOS menu, AMD's Linux driver) and, but for the Volume, with Windows in a VM.
- Kernels before 7.3 (6.1, 6.6, 6.12 and 6.18 LTS, 7.2.y) can put the first chunk of a write in the wrong place if
  it comes as a RAID10 reshape starts (`--grow --chunk` or more disks, any metadata); 1.6.5 holds writes off for that moment,
  1.6.4 and earlier do not ([CHANGELOG](https://github.com/exeroom536/mdadm-amd/blob/main/CHANGELOG.md)).
- A second migration of a volume whose data a migration moved already (more disks again in place, through AMD's
  log of the data; the stripe size, the data going back up): on real hardware a RAID5 and a RAID10, finished by
  the Windows driver; other levels in emulation with AMD's Linux driver. More disks and another stripe size at once are refused for such a volume.
- No 4Kn disks (AMD has no format for them), no `missing` disks at create, one AMD disk set per system.
- `--create` stays within what the BIOS menu allows (8 disks per volume, 12 arrays); `--force` goes past it.
- The md bitmap on kernels 6.18 and later needs an md fix from [`kernel/`](https://github.com/exeroom536/mdadm-amd/tree/main/kernel). The optional `md-bitmap-ext-dkms` package
  carries it for Linux 6.18.57–6.18.68 and 7.3.0–7.3.9; without it volumes run without the md bitmap
  ([details](install.md#the-md-bitmap)).

## Documentation

| | |
|---|---|
| [Install](install.md) | building and installing on each distribution, booting from a volume, the md bitmap |
| [Usage](usage.md) | creating and managing arrays, spares, failures, compatibility with the BIOS and Windows |
| [Testing](testing.md) | what was tested where, what was not, what is not supported |
| [Development](development.md) | repository layout, the patch series, the kernel and util-linux patches |
| [Tests](https://github.com/exeroom536/mdadm-amd/blob/main/tests/README.md) | the test suite (1209 checks on loop devices) and how to run it |
| [Format](format.md) | the on-disk format, with a source for each statement (in Russian) |
| [Firmware bugs](firmware-bugs.md) | known problems of the AMD RAID firmware |
| [AMD drivers](amd-drivers.md) | how AMD's drivers, firmware and menu behave differently from md, and what mdadm does about it |
| [Benchmark](benchmark.md) | md against AMD's own Linux and Windows drivers on the same volumes |

## Roadmap

- [x] Assemble, run and create Volume, RAID0, RAID1, RAID10, RAID5 and RAIDABLE volumes
- [x] `mdmon`: initialization, rebuilds onto spares and returning disks, dedicated and global spares
- [x] Boot from a volume (mkinitcpio, initramfs-tools, dracut)
- [x] md write-intent bitmap; RAIDABLE → RAID1 migration
- [x] Detect XFS, btrfs, LUKS and LVM on a disk at `--add` and `--create`, as ext2/3/4 and ReiserFS
- [x] Start a volume that the boot does not need, left inactive after booting with a disk missing
- [x] Growing a volume in place, RAID0 → RAID10
- [x] More disks for a RAID0 or a RAID5, RAID1 → RAID5
- [x] Stripe size change, which AMD's own tools do not offer
- [x] A second migration of a volume whose data a migration already moved (AMD's log of the data)
- [x] Hot replacement of a disk (`--replace`, `--with`); removing a volume from the middle of a container, RAID10 → RAID0
- [x] RAIDABLE → RAID0; growing a Volume with `--add`
- [x] Spare policies: `POLICY action=spare`, `spare-group` in `--monitor`, an AMD container as a donor of spares
- [x] Freeing a disk; taking a disk that Windows marked as a Legacy disk
- [x] AMD's Prefer Read as md write-mostly, the background scan setting, zeroing at `--create`
- [x] Forced assembly of a volume with failed disks; re-creating a deleted volume
- [ ] TRIM on a volume again after md turned it off (a block layer fix as a DKMS module)
- [ ] The md bitmap carried into AMD's map, so that Windows resyncs only the dirty parts after a crash

## How it was made

The code, the tests and the notes on the format were written by **Claude Opus 5.5**, an AI model by Anthropic,
using Claude Code. The whole code was then checked in a separate pass by **Claude Fable 5.2**, which also wrote the
fixes of that pass. The tests on the hardware were run by the models too. No person has reviewed the code. Each
patch of the series says which models wrote it.

The format was worked out for interoperability, from the metadata on our own disks, the firmware modules of our own
board and a public X399 dump; the layout of some structures was cross-checked with the type information (DWARF) in
AMD's Linux SDK, as [joeytroy/amd-raid-driver](https://github.com/joeytroy/amd-raid-driver) did. No AMD code is
copied. Legal basis: the interoperability exceptions (EU Directive 2009/24/EC art. 6, Russian Civil Code art.
1280(2), US DMCA §1201(f)).

## Contributing

Issues are welcome, especially metadata dumps from other boards (`tools/amdraid_dump.py --brief --ring /dev/sdX`).
The project is maintained as time allows, with no guarantees.

Thanks to [joeytroy/amd-raid-driver](https://github.com/joeytroy/amd-raid-driver) and to the authors of
[PlaidPiper/x399-raidcore-fixtures](https://github.com/PlaidPiper/x399-raidcore-fixtures).

## License

GPL-2.0-or-later ([LICENSE](https://github.com/exeroom536/mdadm-amd/blob/main/LICENSE)), as mdadm. `util-linux/amd_raid.c`: LGPL-2.1-or-later, as libblkid.
`test-data/x399-raid10-plaidpiper/`: CC0 1.0.
