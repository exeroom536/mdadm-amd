# Testing

What was checked, on what, and what was not. Kinds of evidence: **hardware** (the test machine below),
**emulation** (the board's own RAID firmware in QEMU with emulated AMD controllers), **Windows** and **rcraid** (AMD's
own drivers, in a VM on disk images unless said otherwise), **metadata** (dumps of other boards).

## Test machine

MSI MPG X870E EDGE TI WIFI, BIOS 1.A93 (RAIDCoreDxe 9.3.3-00277), Ryzen 7 9800X3D; CachyOS (Arch-based), kernel
7.3; four SATA HDDs and two SATA SSDs. The NVMe system disk is kept by the BIOS as a Legacy disk, so there are no
NVMe arrays on real hardware.

## Distributions

| Distribution | Kernel | initramfs | Checked |
|---|---|---|---|
| CachyOS | 7.3 | mkinitcpio | hardware: the Arch package, booting from a volume |
| Arch Linux | 7.3.4 | mkinitcpio | emulation: install guide as written, booting from a volume |
| Debian 13 | 6.12 | initramfs-tools | emulation: install guide as written, booting from a volume, AppArmor on |
| Ubuntu 24.04 | 6.8 | initramfs-tools | emulation: install guide as written, booting from a volume, AppArmor on |
| Ubuntu 26.04 | 7.0 | dracut | emulation: install guide as written, booting from a volume, AppArmor on |
| Fedora 45 | 7.3.3 | dracut | emulation: install guide as written, booting from a volume, SELinux enforcing |
| AlmaLinux 9.8 and 10.2 | 5.14, 6.12 | dracut | emulation: install guide as written, booting from a volume, SELinux enforcing |
| openSUSE Tumbleweed, Leap 16.1 | 7.3.3, 6.12 | dracut | emulation: install guide as written, booting from a volume, SELinux enforcing |
| Manjaro, EndeavourOS | — | mkinitcpio, dracut | container: the Arch package built and installed; a container and a RAID1 made on loop devices and assembled again. Not booted from a volume |
| Linux Mint 22.3 | — | initramfs-tools | container: steps 1 to 3 for Debian and Ubuntu as written; volumes on loop devices as above. Not booted from a volume |
| Gentoo, NixOS, Void Linux (glibc and musl), Alpine Linux 3.24 | — | — | container: mdadm builds without warnings (Alpine needs `linux-headers` as well); not run. Their initramfs tools (genkernel, ugrd, NixOS stage 1, mkinitfs) have no integration here; Gentoo and Void can use dracut, untried |
| openSUSE Leap 15.6 | — | — | does not build: gcc 7 rejects upstream mdadm code (`platform-intel.h`) |

For 1.3 (upstream `5542bf40`), each emulation row started from the distribution's cloud image: the commands of
[install.md](install.md) as written, on the running system (the boot steps in a chroot of the system copied onto
the volume); then booting from an NVMe RAID1 made by this mdadm, with a second RAID1 of two SATA disks in the same
container. Each system rebooted without a resync; booted with an NVMe disk missing (the root volume started
degraded) and with a SATA disk missing (the other volume started degraded by mdadm's last-resort timer, 30 to 65
seconds after boot); each disk coming back was rebuilt into its slot, and `md` check found the volumes clean
(once, on Leap 16.1, a check right after the rebuild of the root counted 128 sectors; two more rebuilds and every
later check were clean). No SELinux or AppArmor denials for `mdadm` or `mdmon`. The Uninstall steps ran as
written on the same systems, with the root still on the volume; Ubuntu 26.04 hung then (see install.md). Boot
loader systemd-boot; root file system ext4. Volume (`md-linear`) ran on Arch, Ubuntu 26.04, Fedora, AlmaLinux 9 and
10 and openSUSE; Debian 13 and Ubuntu 24.04 have no `md-linear`. The md bitmap ran on the kernels before 6.18
(AlmaLinux 9 and 10, Debian 13, Ubuntu 24.04, Leap 16.1); on the 7.x kernels `mdadm` ran the volume without it, as
[install.md](install.md#the-md-bitmap) says. The container rows used the same 1.3 sources: podman with loop devices,
docker for the builds.

The optional md bitmap module outside Arch (`packaging/dkms/install.sh`), in emulation on openSUSE Tumbleweed
(kernel 7.3.3, DKMS 3.3.0, SELinux enforcing) with the root on an NVMe RAID1 volume: DKMS built `md_mod` from the
7.3.1 base, the initramfs took it, and the system booted from the volume with it. A RAID1 of two 32 GiB SATA disks
was given the bitmap (`consistency_policy` bitmap) and the VM was reset in the middle of a write: 18 of 504 bits
set, resync in 5.5 seconds (165 seconds on the same volume before the module), `md` check clean, the data intact.
`rpm -V` found the kernel package whole with the module in and after `--remove`, which brought the kernel's own
`md_mod` back. With `module.sig_enforce=1` the kernel rejected the module, signed by the DKMS key, and no volume
started. No SELinux denials. The tree the script lays out is the same, file for file, as that of the Arch package
(built in a container). Fedora 45 (7.3.3) and Ubuntu 26.04 (7.0) build md into the kernel; there the script stops.

## Hardware

- 1.1, kernel 7.3.4: `md-bitmap-ext-dkms` built from its 7.3.4 base; RAID1 volumes on the SSDs and on the HDDs
  run with the md bitmap.
- Volumes made in the BIOS menu (Volume, RAID0, RAID1, RAID10, RAID5) read by this mdadm; RAID0, RAID1, RAID10 and
  RAID5 run under it.
- Volumes made by this mdadm (Volume, RAID0, RAID1, RAID10, RAID5) shown as Normal by the BIOS menu; Linux boots
  from a RAID1 and from a RAID5 volume (the RAID5 one also while still initializing).
- A member failed out of all its volumes and added back: rebuilt into its slots, `md` check clean. Reboots in the
  middle of a rebuild and of an initialization: both resumed from their mark, also with the root on the rebuilding
  volume. Shutdown with the root on a volume leaves it clean, also after an update replaced the running `mdmon`.
- A dedicated spare set by this mdadm: a member of a RAID1 and of a RAID5 failed, the RAID1 rebuilt onto its spare,
  the failed disk recorded offline as the AMD driver records it; added back, the RAID5 rebuilt, `md` check clean.
- A RAIDABLE volume made in the BIOS menu grown into a RAID1 onto a global spare, with a reboot in the middle (the
  migration went on from its mark); the BIOS menu then showed a RAID1, Normal; a full `md` check of the mirror,
  clean.
- The md bitmap with the md fix (through the DKMS package): RAID1 on HDDs and on SSDs, RAID10 and RAID5. A hard
  reset while they were written: one bit set on each, the BIOS wrote nothing at boot, resync in one to seven
  seconds instead of hours; a mirror that differed in the chunk being written was made whole, and a MiB spoiled on
  purpose in a clean chunk was left alone. Without the fix `mdadm` says so and runs the volumes without a bitmap.
  The BIOS menu shows these volumes Normal and does not touch their bitmap area.
- SATA hot plug: a disk removed while running left its RAID1 and the container at once and was recorded as failed;
  added back, the mirror rebuilt onto it, `md` check clean.
- TRIM policy; repair of the Legacy record of the NVMe system disk with the script.
- Windows 10 LTSC installed on a RAID1 of two SATA SSDs made by this mdadm (the AMD driver 9.3.3.218 added to
  the image, boot files on the volume's own ESP): it boots from the volume. Windows → Linux → Windows: after
  Windows, this mdadm assembled the volume without a resync, `md` check clean, NTFS readable; Windows booted again
  after `mdmon` had written the configuration.
- Dual boot from two volumes on the same two SSDs: Linux with its root on one RAID1 made by this mdadm, Windows
  on another. Linux → Windows → Linux → Windows: every Linux boot without a resync, `md` check of both volumes
  clean; a 2 GiB file Windows wrote had the same SHA-256 under Linux and again under Windows.
- AMD's Windows driver (9.3.3, from WinPE) and Linux driver (rcraid 9.3.3-00302) read and wrote a RAID0 made and a
  RAID1 grown by this mdadm. Speed against them on the same volumes: [benchmark.md](benchmark.md).
- 1.4: `--detail-platform` lists the board's controllers and disks. A RAID1 of two HDDs grown in place by this
  mdadm, 50 to 100 GiB: the BIOS menu shows it Normal at the new size, and the installed Windows (driver
  9.3.3.218) sees a 100 GiB disk and reads the same data. Grown again to 200 GiB and stopped at 62 %, then
  Windows booted: the Windows driver finished the migration from that mark; Linux then assembled the volume
  without a resync, `md` check clean, the data the same.
- 1.5, on two HDDs and two SATA SSDs, volumes of 4 to 8 GiB per disk with random data at their start and end: the
  stripe size of a RAID5 of 3 disks 64 → 128 KiB and of a RAID10 of 4 disks 64 → 256 KiB; a RAID5 of 3 → 4 disks
  (a dedicated spare on a disk of the container); a RAID1 of two SSDs → a RAID5 of 3; a RAID0 of 2 → 3 disks (a
  global spare). Each time `md` check clean and the data the same; the BIOS menu shows the volume Normal at its
  new stripe size, size or level, and Windows (driver 9.3.3.218) reads the same data. A RAID5 stripe size change,
  a RAID5 of 3 → 4 and a RAID0 of 2 → 3, each stopped about halfway by this mdadm: the BIOS menu shows
  "Transform", Windows reads the volume right and finishes the migration; Linux then finds it Normal, the data the
  same. A RAID5 stripe size change and a RAID0 of 2 → 3 stopped before md moved anything went on from the start at
  the next assembly. A disk one configuration behind, which md kept in sync, got the current one from `mdmon`
  within seconds, and the next migration of its volume went through. The reshape runs under systemd
  (`mdadm-grow-continue@`) on this distribution.
- 1.5 fixes, kernel 7.3.5: an SSD failed in md in a RAID5 (HDD + two SSDs) that shares it with a RAID0 (two SSDs
  + HDD): `mdmon` failed it in the RAID5 alone; the RAID0 stayed Normal with it and the disk online, also after
  the container was stopped and assembled again. The BIOS menu shows the RAID5 Critical with all three disks
  online and the RAID0 Normal; Windows (driver 9.3.3.218, booted from its RAID1 volume) reads the same data from
  both and leaves the RAID5 as it was. The RAID5 then rebuilt onto a dedicated spare (an HDD of the container):
  Normal, `md` check clean, the data the same. Linux booted twice from its RAID1 volume with this release (kernel
  7.3.1): `mdmon` took over from the initramfs, no resync, shutdown without waiting for `mdmon`, `md` check of the
  Linux and the Windows volume clean.
- 1.5.1, kernel 7.3.5, a RAID10 of two HDDs and two SATA SSDs (1 GiB per disk) with each sector holding its own
  number, stripe size 64 → 128 KiB: before the fix such a volume stopped with `mdadm -S` at 31 % came back at 64 %, a
  third of it in the old layout. With 1.5.1: a second migration manager forced on the running volume (the first
  one killed, udev started another) went on from the AMD log, the data right; five `mdadm -S` at 9 to 13 % - the
  volume never ran again, after assembly md went on from where it was, every sector right, `md` check clean. Stopped
  at 31 %, assembled (md went on at 32 %), stopped again at 60 %: Windows (driver 9.3.3.218) read the volume right
  and finished the change; Linux then found it at 128 KiB, every sector right, `md` check clean.
- 1.6, kernel 7.3.5, the same disks: a RAID10 2 × 2 whose data a first stripe size change had moved down changed
  back to 64 KiB - backwards, from the end, the data 9 MiB up -, stopped with `mdadm -S` twice and assembled
  (`mdadm-grow-continue@` went on from the AMD log), every sector right, stopped at 60 %: Windows (driver
  9.3.3.218) finished it; Linux then found 64 KiB, every sector right, `md` check clean. A RAID5 of two HDDs and an
  SSD (64 → 128 KiB, its data moved down) got the fourth disk in place, stopped at 30 % and 60 % the same way;
  Windows finished it: 3 GiB, every sector right, `md` check clean. The BIOS menu showed that RAID5 Normal, 128 KB,
  its four disks online, and wrote nothing to the disks.
- 1.6.1, the same disks: a RAID5 of two HDDs and an SSD, a RAID10 of the four disks and a RAID1 of the HDDs, each
  grown in place from 1 to 2 GiB a member, the new part holding random data first, stopped with `mdadm -S` twice
  and assembled (going on from the AMD log), finished by Windows (driver 9.3.3.218): `md` check clean on all
  three, every sector of the old part right. With 1.6 the RAID5 so finished had 7680 sectors of wrong parity:
  the Windows driver goes on from the region after the log's mark, see the changelog. A RAID10 and a RAID5 grown
  so by Linux to the end: the BIOS menu shows each Normal with 4.2 GB, and writes nothing to the disks.
- 1.6.4, kernels 7.3.6 and 6.18.65 LTS: `md-bitmap-ext-dkms` built from its new bases, its `md_mod` loaded; a
  RAID10 of the four disks runs with the md bitmap, `md` check clean; the volumes made earlier assembled, their
  data as written.
- 1.6.1 and 1.6.4: a RAID0 of two SSDs made a RAID10 by Linux onto two HDDs (global spares), `md` check clean; the
  BIOS menu shows it Normal, its four disks online, and Windows (driver 9.3.3.218) reads every sector right.
- 1.6.5 (a build before its last fixes): `--kill-subarray` of a volume with two running volumes after it
  renumbered them while they ran; a disk freed with `--remove` and `--zero-superblock` left the configuration, the
  BIOS menu showed it New, Delete Array of its Non-RAID array made it Ready with the same DeviceID, and `--add`
  made it a global spare again.
- 1.6.5, kernels 7.3.6 and 6.18.66 LTS (`md_mod` from `md-bitmap-ext-dkms` 1.6.5): the stripe size of a RAID10
  of two HDDs and two SSDs and of a RAID0 of two HDDs changed 64 <-> 128 KiB while each was being written all
  over (once on 7.3.6, six times on 6.18.66): every sector as written, `md` check clean; the BIOS menu shows both
  Normal with 128KB, Windows (driver 9.3.3.218) Healthy, every MiB read right.
- 1.6.6, kernel 7.3.7: a RAID0 of two SSDs made a RAID10 onto two HDDs, stopped midway, started without one HDD,
  written all over, the HDD back, stopped and assembled again: the HDD was not taken with its old data but rebuilt at
  the end; every sector as written last, `md` check clean, Windows reads it right. A RAID0 stripe size change (3
  disks, 64 → 256 KiB, 60 GiB) started by Linux: with the AMD driver's write back on, the Windows driver 9.3.3.218
  gave it up at the first write to the part moved (the volume failed; the data were whole: with the configuration from
  before put back, Linux read all 60 GiB right); with write back off it went on while 20 GiB were written there, and
  Linux finished it, every sector right; the BIOS menu shows both volumes Normal. A RAID0 of 3 disks, 64 → 256 KiB,
  by Linux to the end, three times. Each of the two Windows tries was done once.
- 1.6.7 (packages of the release candidate before the `--examine` fix), kernel 7.3.7: the same RAID0 stripe size
  change, started by Linux and stopped at 1.7 %. With 1.6.6 the Windows driver 9.3.3.218 (write back on, the
  default) failed it again 4 s into a write and recorded it failed on the disks; `mdadm --assemble --force` of
  1.6.7 put its three members back, md went on from 29.4 % and ended it, all 60 GiB as written. With 1.6.7 (the
  new layout without the AMD driver's cache) Windows wrote 20 GiB to it midway and read them back right, slowly
  (some 2 MB/s, its driver moving the data at the same time); Linux finished it, all 60 GiB right, and the volume
  had its cache setting back. Kernel 7.3.9: the `md-bitmap-ext-dkms` module of 1.6.7 loads and the volumes
  assemble. Each try was done once.
- 1.6.7, kernels 7.3.9 and 6.18.68 LTS: a RAID0 of 2 SSDs, 64 → 256 KiB, by Linux to the end — the BIOS menu shows
  it Normal, 256 KB, with its cache setting back, and Windows reads all 20 GiB right. A RAID0 of 2 SSDs → RAID10
  onto 2 HDD spares, stopped midway and run without the HDDs: `mdmon` ends it as a RAID10, Critical; the BIOS menu
  shows it so; Windows reads all 8 GiB right and rebuilds both mirrors onto the HDDs by itself; Linux then runs it
  with 4 of 4, the data right, md check 0. On 6.18.68 LTS the module of 1.6.7 loads and the volumes assemble. Each
  once.

## Emulation

The board's RAIDCoreDxe in QEMU with emulated AMD SATA and NVMe controllers:

- arrays made in its menu and by this mdadm (RAID0, RAID1, RAID10, RAID5), Linux booting from an NVMe RAID1 (also
  degraded), rebuilds onto a global spare, the controller check;
- volumes with an md bitmap shown Normal, the menu and the firmware at boot leaving the bitmap area alone;
- dedicated spares made in the menu: `mdmon` rebuilt each RAID1 onto its own spare, the menu then showed the
  volumes Normal; spare roles set by this mdadm are shown by the menu as such;
- volumes of up to 12 disks on two controllers accepted by the menu and the Windows driver;
- with the root on a RAID1, the shutdown hook unmounted the root and stopped the volume 8 times of 8, also after an
  update had replaced the running `mdmon`; a reboot in the middle of the root's rebuild went on from its mark;
- a stale member of an uninitialized RAID1 (NVMe) or RAID10 that the menu took out of one LD copy only (1.6.4):
  its rebuild cut short midway, the menu shows the volume Critical and mdadm finishes the rebuild (the RAID1 from
  its mark), the data as written (1.6.1 assembled such a RAID1 in sync, the menu showed it Normal, the mirrors
  apart past the cut).
- `mdadm --stop` of a RAID10 midway through its resync while the rebuild of a RAID5 on the same disks waited
  (1.6.4): `mdmon` lives, the RAID5 is rebuilt, `md` check 0 for both (1.6.1 to 1.6.3, the same code: `mdmon`
  crashed with a double free and left the RAID5 write-pending).
- 1.6.5, the menu: hidden volumes Hidden; spares from `--create -x` Dedicated; disks added without `mdmon` or under
  `POLICY` Global, a RAID0 made a RAID10 and volumes rebuilt onto them Normal; a replacement Critical midway and
  Normal at its end, the disk replaced Ready; RAIDABLE → RAID0 Transform midway; RAID10 → RAID0, RAIDABLE → RAID0, a
  RAID0 of another stripe size (its Cache Tag Size), a Volume grown with `--add` and a re-created volume Normal; a
  RAID5 assembled with `--force` Critical; a freed disk, or one `mdadm --monitor` gave to an md array, New. The
  firmware reads all members of a grown Volume, and of two disks with one DeviceID takes the original and shows the
  copy New.

## AMD drivers

- **Windows driver** 9.3.3 (RAIDXpert2): takes Volume, RAID0, RAID1, RAID10 and RAID5 arrays and a RAIDABLE made by
  this mdadm with the data intact; Volume, RAID10 and RAID5 the other way round too; members that come back after
  Windows ran without them. Initialization, rebuild and the RAIDABLE → RAID1 migration go on from the other one's
  mark both ways. Volumes with an md bitmap: the driver leaves its area alone; after Windows wrote a volume, `mdmon`
  does not trust the md bits. 1.6.1 (9.3.3.218 in a VM): a RAID0 → RAID10 and a RAIDABLE → RAID1 migration
  stopped midway are finished by the driver from the start of the region in the AMD log, repeating it, so nothing
  is left out (the future mirrors held random data first); growing in place goes on from the region after it -
  with 1.6 that left a strip out of sync, with 1.6.1 nothing (the same as on real hardware, see the changelog).
- **Windows driver** 9.5.0-00201 (in a VM): takes RAID0, RAID1, RAID10 and RAID5 volumes made by this mdadm with the
  data intact, and the other way round (a RAID5 it made, data it wrote); a rebuild it started is finished by
  `mdmon`; a member that fell behind during its rebuild is not taken back. After Linux crashed while writing, it
  clears the AMD bitmap without checking the volume ([usage.md](usage.md#working-with-the-bios-and-windows));
  9.3.3 starts a check of the mirrors then, but makes them agree only near the start of the volume, and does not
  check RAID5 parity. 1.2: after such a crash and 9.5, Linux resyncs the volumes
  (RAID1, RAID5, RAID10; a RAID1 with the md bitmap by its bits) and `md` check finds them clean; a rebuild and an
  initialization 9.5 started and `mdmon` finished leave no flag of 9.5, and its next check runs to the end.
- **Windows driver** 9.3.3.329 (WHQL, March 2026; in a VM, against 1.3): volumes made by this mdadm (RAID0, RAID1,
  RAID5, RAID10, RAID1 with an md bitmap) are normal in Windows and read the same data both ways; a RAID5 made by
  `rcadm` is assembled by this mdadm. A rebuild or an initialization started by either side and finished by the
  other, and a Windows check (Verify) cut short, end as normal on both sides with the same data, `md` check clean.
  Where 9.3.3.218 and 9.5 differ, 9.3.3.329 does as 9.3.3.218: no flag of its own on the volume, and after a Linux
  crash it starts its check of the mirrors, which leaves them unchecked past the start of the volume; `mdmon`
  resyncs such volumes at the next assembly. 1.4, with 9.3.3.329 and 9.3.3.218: a rebuild target that lost the
  end of its rebuild, rebuilt again by `mdmon`: Windows boots after Linux, its volumes normal, the data the same.
- **Windows drivers** 9.3.3.329 and 9.5 (in a VM) and the 1.5 migrations of this mdadm: a RAID5 of 3 → 4, a
  RAID1 of two → a RAID5 of 3, a RAID0 of 2 → 3, the stripe size of a RAID5 and of a RAID10. Finished, the
  volume is normal in Windows at its new size, level and stripe size, with the same data; stopped about halfway,
  Windows reads it right and finishes the migration, and Linux then assembles it without a resync, `md` check
  clean, the data the same. Reading a RAID10 while Windows finished its stripe size change stalled the volume
  with 9.3.3.218, 9.3.3.329 and 9.5 alike (disks slowed down in the VM); after a hard power-off, mdadm went on
  from the mark Windows had written and finished, the data the same.
- **Windows driver** 9.3.3.218 (in a VM) and 1.6.5: hidden volumes, the scan setting, spares from `-x` and added
  without `mdmon`, RAID10 → RAID0, volumes renumbered by `--kill-subarray`, zeroed volumes (its check clean), a
  volume assembled with `--force` (Critical), a re-created volume, a freed disk (New), a disk Windows had recorded
  non-RAID and mdadm added (Windows rebuilt a RAID1 onto it); finished by Linux: the stripe size of a RAID0,
  RAIDABLE → RAID0, `--replace --with`, a name, Prefer Read; cut off by a power cut and finished by Windows: a
  replacement, RAIDABLE → RAID0, a RAID0 stripe size change. The data the same both ways, `md` check clean. Of two
  disks with one DeviceID, Windows takes the one on the lower port, also a stale copy.
- **Linux driver** rcraid (9.3.3-00302 and 9.3.2): takes the arrays made by this mdadm with the data intact; on a
  member failing, missing at start and coming back, it and `mdmon` pick the same spares and placements. A RAIDABLE →
  RAID1 migration started by one and interrupted is finished by the other. Interrupted rebuilds and
  initializations go on from the other one's mark both ways. 1.4: volumes this mdadm grew in place (RAID1, RAID5,
  RAID10) or made a RAID10 from a RAID0 are normal under it with the data intact; such a migration stopped midway
  goes on under the other, both ways; for the same RAID1 `rcadm -T` writes the records `mdmon` writes. Volumes its
  migrations gave more disks (RAID0, RAID5, RAID1 → RAID5) are assembled by this mdadm and read the same data.
  1.5: the same migrations made by this mdadm (more disks for a RAID0 or RAID5, RAID1 → RAID5) and its stripe size
  changes (RAID5, RAID10) write the records `rcadm -T` writes; stopped midway or before the first region, they are
  finished by the driver, and the driver's own ones in the middle by `mdmon`, the data the same both ways; the
  driver takes a stripe size change, which its tools do not offer, through to the end too. Two migrations the
  driver left in one container are finished by mdadm one after the other. A volume the driver recorded offline,
  whose disks went away together and came back, is taken back by mdadm without a rebuild and is normal under the
  driver again. 1.6.3: the driver's own migrations onto more disks (a RAID0 of 2 → 3, a RAID5 of 3 → 4) cut
  short in their last milliseconds, after its log went "completed" and before its final record, go on from
  the log's mark or run as they are, the data the same; 1.6.1 reshaped them from the start and lost the data (1.5 to
  1.6.2 have the same code). 1.6.4: an uninitialized RAID10 whose stale member the BIOS menu had taken out of one
  LD copy only, its rebuild cut short midway: after 1.6.4 the driver goes on from the mark and the volume reads
  back as written; after 1.6.1 it took the member for in service and "rebuilt" it from itself, the data past the
  cut stale. 1.6.5: hidden volumes and the scan setting both ways; it reads each mirror from the member mdadm set as
  preferred; volumes zeroed by `--write-zeroes` Normal, its check clean; RAID10 → RAID0, a Volume grown with
  `--add`, volumes renumbered by `--kill-subarray` and a volume re-created over its data Normal with the data the
  same; RAIDABLE → RAID0, the stripe size of a RAID0 of 2 and 3 disks (both directions) and the replacement of a
  RAID1 member, stopped midway by either side and finished by the other, the data the same; names both ways; the
  disk write cache set by the label. A volume it was zeroing and left unfinished is initialized by md from its
  mark, and it then ends it Normal. 1.6.6: a RAID0 stripe size change this mdadm started (3 disks 64 → 256 KiB
  and back, 3 → 4 disks and 64 → 256 KiB at once), gone on with by the driver, written to and cut off, finished by
  Linux: the volume reads as written (1.6.5 put the old data back over 384 to 1536 sectors written under the
  driver).

## Metadata only

An ASRock X670E RAID0 of two NVMe drives (our dump) and an ASUS X399 RAID10 (public dump, `test-data/`).

## Test suites

- The test suite in [tests/](https://github.com/exeroom536/mdadm-amd/blob/main/tests/README.md), on loop devices with metadata of real disks and of the emulated
  board: 1209 checks in 118 stages for 1.6.7, all pass (on Linux 6.12; the two stages that need md-linear on 7.3.4); 1189 in 117 for 1.6.6 (one failed in the full run by a fault of the test, fixed and repeated; two
  parts skipped, they need md-linear; 865 for 1.6.5, 856 for 1.6.4, 850 for 1.6.3, 845
  for 1.6.1, 842 for 1.6, 797 for 1.5.1, 791 for 1.5, 639 for 1.4, 586 for 1.3, 573 for 1.2, 545 for 1.1; for 1.0: 530
  checks, 504 of them also on a plain VM without the controllers). Since 1.6.6 it has the stages of the features of
  1.6.5 too, which were tried before with a larger set of stages of the project on the same VM (1122 checks for
  1.6.5, all pass; on kernel 7.3.4 with the md bitmap module, 1126 before the `mdadm.conf` change). That set for
  1.6.6, with a stage for each of its fixes: 1208 checks, all pass; for 1.6.7: 1228 checks, all pass, and the
  stage of `--replace` races 20 times in a row on Linux 6.12.
- The same suite with mdadm and mdmon built with AddressSanitizer and UBSan: no reports. A fuzzer on the metadata
  parser: no crashes. (Both for 1.0; for 1.6.5 the project's fuller test set under the sanitizers on a build before
  its last fixes, and the stages those fixes touch on the release: no reports.)
- The upstream mdadm test suite: no regressions (1.6 and 1.6.1: 69 pass, 0 fail, 1 skipped on upstream `4cd7d33c`;
  1.5 and 1.1: 67 pass, 0 fail, 1 skipped, the same as upstream `5542bf40` alone; not run again for 1.6.3, whose fix
  is in `super-amd.c` alone; 1.6.4, whose changes to `--grow` and `mdmon` are common code: 69 pass, 0 fail, 1
  skipped, as for 1.6.1; 1.6.5 on upstream `2a52d0ba`: 69 pass, 0 fail, 1 skipped, and of the 40 long reshape tests
  the CI leaves out 39 pass, `07changelevelintr` failing now and then as without the patch; 1.6.6: 69 pass,
  0 fail, 1 skipped; 1.6.7 on upstream `58489627`: 69 pass, 0 fail, 1 skipped). The upstream CI build
  matrix; no new compiler warnings on the distributions above and on i686, s390x, powerpc and musl (for 1.0; for
  1.1 to 1.6.7 each patch of the series builds with gcc and clang without new warnings).

## Not tested

NVMe arrays on real hardware; booting with a disk missing on real hardware (the root volume or another volume
started degraded); the md bitmap with the AMD drivers on real hardware; the
controller check refusing a disk on real hardware; distributions other than the test machine's on real hardware;
GRUB with shim; root file systems other than ext4 on a volume; booting from a volume on Manjaro, EndeavourOS, Linux
Mint and the distributions checked by build only; RHEL itself; the md bitmap module under Secure Boot (with the
DKMS key enrolled) and its rebuild by DKMS on a kernel update outside Arch; RAID0 → RAID10 stopped midway and
finished by Windows on real hardware; a RAID1 →
RAID5 or a RAID10 stripe size change stopped midway and finished by Windows, and migrations with the Windows
driver 9.5 or 9.3.3.329, on real hardware (in a VM they were); reading a RAID10 on real disks while Windows
finishes its stripe size change; two migrations left in one container, and a volume the AMD driver recorded offline taken back,
on real hardware; a migration of the volume that holds the root file system (going on from the initramfs);
a disk that does not take the transform log (a write error on that sector; in emulation and with the Windows
drivers in a VM it was), and a disk that goes away or fails in every volume it serves with this release, on real
hardware (it needs a disk unplugged; SATA hot plug was tried with an earlier release, see Hardware);
the BIOS menu with the second migration of a volume whose data a migration moved already and with the stripe size
change of such a volume (1.6; on real hardware the Windows driver finished both, see Hardware);
how the Windows driver ends its own migrations onto more disks (1.6.3 takes them as rcraid ends them);
a stale member of an uninitialized volume, recorded offline by 1.6.4, with the Windows driver and on real
hardware, and a RAID1 on NVMe in that state with AMD's Linux driver (it does not run NVMe in emulation); the
workaround of the md raid0 bug (1.6.4) on real hardware, for raid10 → raid0 and the size change of an external
RAID0 (the same path by the code), and for buffered writes (writeback);
the changes of 1.6.5 on real hardware, but for deleting a volume from the middle and freeing a disk (hot
replacement, RAIDABLE → RAID0, RAID10 → RAID0, the stripe size of a RAID0, a Volume grown with `--add`, spares at
`--create`, `POLICY` and `spare-group` spares, hidden volumes, Prefer Read, `--write-zeroes`, `--assemble --force`,
re-created volumes, copies of disks, the disk write cache, names) and its RAID10 workaround; a Volume grown with
`--add`, `POLICY` spares and the disk write cache with the Windows driver; `--replace --with`, `POLICY` and
`--monitor` spares with AMD's Linux driver (its replacement only of a RAID1 member); NVMe disks with `--replace`
and copies; booting through an initramfs after the container's UUID changed; the RAID10 workaround on 6.1 and 6.6
(they lack the kernel fix by their sources), and reads that come as a RAID10 reshape starts (the workaround holds
writes only); the fixes of 1.6.6 on real hardware but for the two migrations above, the BIOS menu and Windows after
a replacement given up for a second failure, and RAIDABLE → RAID1 with a failed new mirror (the fix of RAID0 → RAID10 covers it by the code);
the fixes of 1.6.7 on real hardware but for the RAID0 stripe size change with Windows, `--assemble --force` of it
and the end of a RAID0 → RAID10 with no new mirror in service (the `mdmon` fixes for `--replace` and for two
failures at once, a spare taken once it caught up), md rebuilding the mirrors of such a RAID10 (Windows did it
first), and Windows going on with a migration that `--assemble --force` took back;
other boards and BIOS versions.

## Not supported

`--grow` other than RAIDABLE → RAID1 or RAID0, growing a RAID1, RAID5 or RAID10 in place, RAID0 → RAID10 and back,
more disks for a RAID0 or RAID5, RAID1 → RAID5, the stripe size of a RAID0, RAID5 or RAID10 (of a volume whose data
a migration moved already too) and one more member at the end of a Volume (`--add`); `--replace` of a member of a
RAID0, Volume or RAIDABLE, or of a degraded volume or one in a migration; more disks and another stripe size at
once for a volume whose data a migration moved already (AMD would move the data in place,
in regions md cannot keep to); RAID6, RAID50 and distributed spares (no AMD platform we know of enables them; such volumes are not
assembled); 4Kn disks (AMD has no format for them); creating a volume with `missing` disks (refused, as for IMSM);
a second AMD RAID disk set in one system (all RAID disks of a system share one configuration).
