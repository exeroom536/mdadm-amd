# Changes

## 1.6.7 — 2026-12-19

Where each change was tried: [VM] the test suites in a VM on loop devices (Linux 6.12 and 7.3); [Q] a VM with
AMD's own UEFI RAID driver (RAIDCoreDxe 9.3.3-00277, its BIOS menu); [W] AMD's Windows driver 9.3.3.218 in a VM;
[R] AMD's Linux driver (rcraid 9.3.3-00302) in a VM; [HW] real hardware (MSI X870E, BIOS 1.A93, the Windows driver
9.3.3.218, Linux 7.3.7, 7.3.9 and 6.18.68 LTS, packages of 1.6.7 and of its release candidate). On real hardware:
the stripe size change fix, `--assemble --force` and the end of a RAID0 → RAID10 with no new mirror in service
(below, and **Checked**); the other changes were not tried there.

**Update from 1.6.6.** **`mdmon` could hang when a member failed during `--replace`.** If a member of a RAID5 failed
while another member was being replaced, 1.6.6 `mdmon` froze md and waited for the copy to stop, but the RAID5 copy
waits for `mdmon` to record the failure first: `mdmon` hung for good, and so did every write to the volume. A RAID10
hung the same way when the failure was a real write error on the disk. The fix for a second failure during
`--replace` in 1.6.6 brought it; 1.6.5 does not have it (by the code). In the tests it hung 2 times in 21 with the copy slowed
down, and every time (10 of 10, Linux 6.12 and 7.3) with the copy at full speed, as a real `--replace` runs; with
1.6.7 0 of 20 on each, and the RAID10 with a write error 0 of 14 (12 of 12 hung with 1.6.6) [VM]. The data stay
whole. If it happens with 1.6.6 (`mdmon` in state D, the array `write-pending`, a member `faulty,blocked`):
`echo active > /sys/block/mdX/md/array_state` lets md and `mdmon` go on [VM].

**Fixed.**
- **A RAID0 stripe size change that the AMD driver took over failed** (the known issue of 1.6.6). The cause is the
  AMD driver's cache - write back and read-ahead alike: it is not made for a layout with another stripe size
  (AMD's own tools never change it), and it hangs or fails reads and writes of the part already moved. Now `mdmon`
  records the new layout of a stripe size change without the AMD driver's cache until the change ends, keeps the
  volume's setting and gives it back at the end; also for a change recorded by an older mdadm, once all its disks
  are there, and on `--update-subarray`. Without it: Windows failed or hung 3 of 3 (write back) and 3 of 4
  (read-ahead only), AMD's Linux driver 3 of 3 each; with it: Windows 4 of 4 (RAID0), 1 of 1 (RAID5), AMD's Linux
  driver 3 of 3 [W, R, VM]. On real hardware, with 1.6.6 the Windows driver failed a change started by Linux
  again, 4 s into a write (as on 3 December); with 1.6.7 it took 20 GiB written to and read back from a RAID0
  midway through the change, every sector right, Linux finished it and the volume had its cache setting back [HW];
  slowly, though: some 2 MB/s, the Windows driver moving the data at the same time and the new layout without its
  cache. RAID5 and RAID10 stripe size changes failed the same way under the AMD driver (one try
  each); a change of the number of disks alone did not (one try started by Linux, one by the AMD driver) [W]. A change the Windows driver finishes leaves the volume
  without the cache: set it again with `--update-subarray` (`mdadm(8)`) [W].
- **`--assemble --force` takes back a migration the AMD driver failed.** A volume whose migration (one md runs:
  stripe size, more disks, RAID0 → RAID10, growth in place, RAIDABLE → RAID1) the AMD driver gave up midway, its
  members out of service while their disks are fine, did not start, and `--force` did not take it. Now mdadm says
  so, and `mdadm -A --force` puts its members back in both layouts, records the migration as mdadm records its own,
  and md goes on with it from AMD's log; the new mirrors of a RAID0 → RAID10 stay out of service. Tried with the
  metadata of such a failure on real hardware (Windows driver 9.3.3.218, 3 December), a RAID0, a RAID5 3 → 4 and a
  RAID0 → RAID10 [VM]; the BIOS reads the result and rewrites nothing [Q]. On real hardware, the RAID0 stripe size
  change the Windows driver failed with 1.6.6 (above): `mdadm -A --force` put its three members back, md went on
  from 29.4 % and ended it, all 60 GiB as written [HW]. That Windows goes on with it: not tried.
- **RAID0 → RAID10 with no new mirror in service never ended** (reproduced with 1.6.6; the same code since 1.4): md ran the RAID10 degraded, the
  configuration kept both layouts and no spare was taken for the mirrors. Now `mdmon` ends it at once, as the AMD
  driver does: the volume is a RAID10, Critical, and the mirrors are rebuilt as any member out of service, onto a
  disk back or a spare [VM]; the BIOS shows it Critical and rewrites nothing [Q]. On real hardware the BIOS menu
  showed it a RAID10, Critical; the Windows driver 9.3.3.218 read it right and rebuilt both mirrors onto their
  disks by itself, and Linux then found the copies right (md check, 0 mismatches) [HW].
- **Two members failing at once could leave a failed disk in md, or no spare taken.** If a second disk failed while
  `mdmon` was removing the first one from md (a few ms), `mdmon` forgot to remove the second, or removed it but did
  not look for a spare afterwards: the volume ran degraded with a spare in the container until the next event (a
  reboot, another disk). This is in the common code of `mdmon` (upstream mdadm, IMSM too); seen with a RAID0 →
  RAID10 losing both new mirrors, about 1 run in 8 [VM].
- **A spare that missed configurations was not taken at assembly.** A spare whose disk had an older configuration is
  brought up to date by `mdmon` once it is idle; if a degraded volume had looked for a spare before that (the disks
  coming one by one), it ran degraded with the spare there until the next event. Now the volume looks again. Seen
  now and then with a RAID0 → RAID10 recorded with both new mirrors failed [VM]; other degraded volumes take
  the same path (by the code).
- **`--examine` showed the progress of an AMD transform in thousandths of a per cent** ("29297%" for 29.297 %):
  it shows per cent now ("29.297%"). Seen on real hardware; the fix tried on the metadata from there [VM].

**Known issues.**
- **RAID10: a second failure right after a `--replace` ends.** If the other member of the pair fails within some
  20 ms of the end of a replacement (before md drops the member replaced), the kernel stops the array (`MD_BROKEN`,
  writes fail until it is restarted). This is the kernel's raid10, with or without `mdmon` [VM].
- **RAIDABLE → RAID1 that the AMD driver left with its new mirror out of service** is not assembled ("a migration is
  in progress") until the AMD driver ends it (by the code).
- Otherwise as in 1.6.6, without its known issue on stripe size changes (fixed above).

**Packaging.**
- `md-bitmap-ext-dkms` covers Linux 6.18.67, 6.18.68, 7.3.8 and 7.3.9 too: their `drivers/md` files are those of
  6.18.65 and 7.3.6. The package of 1.6.6 built nothing for them, and volumes ran without the md bitmap. Its bases now
  cover 6.18.57 to 6.18.68 and 7.3.0 to 7.3.9. On real hardware DKMS built it for 7.3.9 and 6.18.68, and on both
  it loads and the volumes assemble [HW].
- The patch and the series apply to upstream mdadm `58489627` (mdadm-4.6-181, 16 December 2026) instead of
  `2a52d0ba`. Upstream moved its manual pages into `man/` and dropped its checks for kernels before 3.10, which
  three of the series' `Grow.c` changes sat next to; the AMD handler is the same. `make install` installs the same
  files. The package gives mdadm `4.6.r181.g58489627` (`provides=mdadm`).

**Tests.** In a VM (Debian 13, kernels 6.12 and 7.3.4, the emulated AMD controllers): the test suite, 1209
checks in 118 stages, all pass (on Linux 6.12; the two stages that need md-linear on 7.3.4). The project's larger set, with a stage for each fix of 1.6.7 (105 to
107): 1228 checks, all pass, on the code before the `--examine` fix; with it, the stages that read `--examine`
and 105 to 107 again: 155 checks, all pass on each kernel. The stage of `--replace` races 20 times in a row on
6.12 and stage 107 (two failures at once) 20 times on 6.12 and 7.3.4: no hang, all pass. mdadm's own test suite:
69 pass, 0 fail, 1 skipped. Each patch of the series builds with gcc and clang without new warnings.

**Checked.**
- On real hardware (MSI X870E, BIOS 1.A93, kernel 7.3.7): a RAID0 stripe size change that the Windows driver
  9.3.3.218 failed with 1.6.6, taken back by `--assemble --force` of 1.6.7, and the same change gone on with by the
  Windows driver with 1.6.7 while written to (see Fixed); the `md-bitmap-ext-dkms` module of 1.6.7 on 7.3.9. Each
  once.
- On real hardware with the 1.6.7 packages (kernels 7.3.9 and 6.18.68 LTS): a RAID0 stripe size change, 64 → 256
  KiB, finished by Linux, then the BIOS menu (Normal, 256 KB, the cache setting back) and Windows reading all of
  it right; a RAID0 → RAID10 stopped midway and run with no new mirror: it ended as a RAID10, Critical, the BIOS
  showed it so, Windows read it right and rebuilt the mirrors itself, and md found the copies right. Each once.
- Not tried: the Windows driver going on with a migration that `--assemble --force` took back; the other fixes of
  1.6.7 on real hardware (a failure during `--replace` needs a fifth test disk); md rebuilding the mirrors of such a
  RAID10 on real hardware (Windows did it first).

## 1.6.6 — 2026-12-03

**Update from 1.6.5.** 1.6.5 has five bugs that, after rare sequences of events, read old data, lose writes or
change volumes you did not name. All were found in a VM or by reading the code, none on real hardware; each was
reproduced in a VM and is gone with 1.6.6. If one of these happened to you, here is what to check.
- **RAID0 → RAID10 with a failed new mirror.** If a new mirror failed or went missing during the migration and the
  volume was assembled again (a reboot) before the migration ended, mdadm gave md that disk as in sync up to the
  migration's mark, with the data it had when it failed: reads could return old data. Reproduced with 1.6.5; 1.4
  to 1.6.4 have the same code, but 1.6.4 did not start the volume at all in the same test. RAIDABLE → RAID1 takes
  the same path (by the code). To check: an `md` check (`echo check > /sys/block/mdX/md/sync_action`, then
  `mismatch_cnt`); if the mirrors differ, compare your files with a backup and rebuild the disk that failed then
  (`--fail`, `--remove`, `--add`; not tried).
- **A RAID0 stripe size change that the AMD driver went on with.** Started by 1.6.5 (`--grow --chunk`), stopped,
  continued by the AMD driver, stopped again and finished by Linux: what was written under the AMD driver to the
  last part it had moved (in the tests 384 to 1536 sectors; by the layout up to a few MiB, at one place) was
  replaced by the old data. Reproduced with AMD's Linux driver (rcraid 9.3.3-00302) in a VM. Only 1.6.5 changes the
  stripe size of a RAID0. A RAID0 has no redundancy, so `md` check cannot see it: compare the files written while
  the AMD driver migrated it with a backup.
- **`--assemble --force` of one volume forced the others.** It put back the failed members of every volume of the
  container that could not run, also when the name matched no volume; `--grow --add --force` to a Volume did the
  same. Such a volume then starts with members that missed writes. 1.6.5. If you used it on a container where
  another volume could not run: check that volume (`md` check, your files) before you trust it.
- **`--kill-subarray` of a RAID0 or Volume being started.** In a container without `mdmon` (RAID0 and Volume
  volumes only), a volume that udev started between mdadm's check and the deletion was deleted from the
  configuration while md ran it, and the next volume's md array took its number. Found in 1.6.5 (in a VM, with a
  delay put in to hit it); older releases not checked. A volume deleted by mistake keeps its data: `mdadm
  --examine` of a member lists it with the command that creates it again over its data.
- **A second failure during `--replace`.** If a member failed while another member of a RAID1, RAID5 or RAID10
  was being replaced, and the volume could not do without the one replaced, 1.6.5 recorded the volume Offline
  though md went on running it: after a reboot it was not assembled ("not safe to start"), and the BIOS and
  Windows saw it failed; the data were whole. 1.6.6 cancels the replacement: the member stays in service, the
  volume runs Critical and is rebuilt onto the spare in the failed member's place. A volume left Offline so:
  `mdadm --assemble --force` with 1.6.6 (by the code).

**Fixed.**
- RAID0 → RAID10 started without the disk of one new mirror: the other new mirror sometimes stayed a spare and the
  migration never ended until the next assembly (`mdmon` common code: the monitor did not wake the manager). 1.6.5.
- With a right `mdadm.conf`, a disk the Windows driver had dropped from the set led mdadm to that disk's own
  container: `mdadm -As` did not assemble the set's volume, and mdadm asked to "update mdadm.conf". 1.6.5.
- A volume whose AMD name starts with `-` gets an md name starting with `_` (it was `/dev/md/-x`).
- `--examine` showed AMD's task priority one step low (9 of 10 as 8 of 10).
- The write cache from AMD's disk label changed the read cache of the disk too, and a disk with both caches off
  kept its write cache off with the label on.
- `--grow --add` left a Volume named `md_<name>` (`CREATE names=yes`) stopped on kernels 6.17 and later.
- `mdadm --create` with other metadata on a disk taken out of a running AMD container dropped its map lock midway.
- By the code: at the very end of a `--replace` `mdmon` could take the member replaced for failed (its disk then
  not used as a spare until `mdmon` restarted); a disk freed or a spare role set could be undone by an `mdmon` that
  another mdadm started at that moment; `--assemble --force` without `mdmon` did not report a failed write.

**New.** `mdadm --monitor` says once, in its log (and in syslog with `--syslog`), that `mdadm.conf` names an AMD
container by its old UUID; it is no event: no program is run, no mail sent.

**Known issue: do not leave a RAID0 stripe size change unfinished and boot Windows.** With the AMD driver's write
back cache on (the default), the Windows driver 9.3.3.218 gave up a change started by Linux at the first write to
the part already moved (seen once, on real hardware): the volume fails in Windows and mdadm does not start it
either, with 1.6.5 too. The data stay whole on the disks, but mdadm has no command yet that takes the change up
again: do not create, delete or initialize anything on those disks, open an issue. Let mdadm finish the change
before you boot Windows. With write back turned off before the change was started (the volume stopped: `mdadm
--update-subarray=<n> --update=no-write-back <container>`) it went through while being written in Windows, every
sector right (one try).

**Other known issues.** The write cache setting of the AMD label is applied by `mdmon`, which does not run for a
container whose volumes are all RAID0 or Volume: their disks keep the cache they have (`mdadm(8)` now says so).
Otherwise as in 1.6.5.

**Packaging.** The version only: the same upstream mdadm `2a52d0ba`, the same kernels for `md-bitmap-ext-dkms`
(6.18.57 to 6.18.66, 7.3.0 to 7.3.7). The series has 167 patches.

**Tests.** The suite now has stages for the features of 1.6.5 it lacked (75 to 99, 52 (d), 74 (b)), with small
new fixtures from AMD's Linux driver, and for the fixes of 1.6.6 (100 to 104). 1189 checks in 117 stages
pass in a VM: one, in stage 50, failed in the full run, as the test did not take a volume ID that starts with 0
(fixed, repeated); two parts that need the kernel's md-linear were skipped.

**Checked.**
- In a VM (Debian 13, kernels 6.12 and 7.3.4, the emulated AMD controllers): each bug above with a test that fails
  without its fix and passes with it (`--kill-subarray` with a delay put in). The project's larger set
  on this code: 1208 checks, all pass; mdadm's own test suite: 69 pass, 0 fail, 1 skipped.
- AMD's Linux driver (rcraid 9.3.3-00302) in emulation, going on with a RAID0 stripe size change this mdadm
  started (3 disks 64 → 256 KiB and back, 3 → 4 disks and 64 → 256 KiB at once), written to, cut off and
  finished by Linux: the volume reads as written (1.6.5: 384 to 1536 sectors old).
- On real hardware (MSI X870E, BIOS 1.A93, kernel 7.3.7, packages 1.6.6-1): a RAID0 of two SSDs made a RAID10 onto
  two HDDs, stopped midway, started without one HDD, written all over, the HDD back, stopped and assembled again:
  the HDD was not taken with its old data but rebuilt at the end, every sector as written last, `md` check clean,
  and Windows reads it right. A RAID0 stripe size change (3 disks, 64 to 256 KiB, 60 GiB) started by Linux, gone on
  with by the Windows driver 9.3.3.218 while 20 GiB were written there (write back off), finished by Linux: every
  sector right. The BIOS menu shows both volumes Normal.
- Not tried: the BIOS menu and Windows after a cancelled replacement; RAIDABLE → RAID1 with a failed new mirror.

## 1.6.5 — 2026-12-02

**Warning: a RAID10 reshape started under writes, kernels before 7.3.** A bug of md in the kernel (`raid10`; 6.1,
6.6, 6.12 and 6.18 LTS, 6.18.66 included, and 7.2.y): a write md takes in the very moment a RAID10 reshape that
moves the data starts can have its first chunk written into the new data area, over old data not moved yet, while
its own place keeps the old data; the reshape then moves that chunk on as old data. It hits `mdadm --grow --chunk`
of an AMD RAID10 (since 1.5), and the chunk or the number of disks of any md RAID10, md 1.2 included. Silent: no
I/O error, and `md` check finds nothing, both mirrors having the same. Fixed in 7.3 by commit 798d79a7 ("md:
suspend array when sync_action=reshape"), which is not in the stable releases. 1.6.4 and earlier, as any mdadm
without this change, do not work around it.
- 1.6.5 holds writes off while md starts a reshape (a suspended range over the whole array around `sync_action`),
  for any metadata: the volume may stay in use. On 7.3 and later the kernel does it itself.
- If you changed the stripe size of an AMD RAID10, or the chunk or the number of disks of an md RAID10, while it
  was being written, on such a kernel: compare the data with a backup or with checksums of your files; `md` check
  cannot tell. Only writes in flight as the reshape started are hit: a volume idle then is not. RAID5 is not hit
  (md waits for its writes), nor, by the code, RAID0, which md reshapes as a RAID5.
- Found in a VM: a test changing the stripe size of an AMD RAID10 of 3 × 2 under writes failed about once in 12
  runs, also with 1.6.4. With a write held at that moment it happens every time on 6.12.113, 6.18.63 and 7.2.12,
  AMD and md 1.2 alike, never on 7.3.4 nor on 7.2.12 with that commit. 6.1.y and 6.6.y lack it too (by the sources).

**mdadm.conf after the UUID of an AMD container changed.** AMD records no ID of a set of disks; mdadm makes the
container's UUID from the lowest DeviceID among its disks, so it changes when that disk leaves the configuration or
one with a lower DeviceID comes: a disk freed (below), a failed disk replaced, `mdadm --monitor` giving it to another
array, a disk added by mdadm or the BIOS menu, the Windows driver dropping one. The volumes keep their UUIDs. With
the old UUID in `mdadm.conf`, 1.6.4 and earlier: `mdadm --assemble --scan`, as the initramfs of Debian and Ubuntu
runs it, assembled nothing and said nothing, so a system with its root on a volume did not boot; `mdadm -I` with
`AUTO -all` (as Fedora writes it) neither; `mdadm -I` without it assembled the volumes under other names
(`/dev/md/amd0`, `/dev/md/<volume>_0`). 1.6.5 finds the container by the volumes whose `ARRAY` lines name it, takes
the new UUID for that run and says "mdadm.conf names the container of ... by UUID ..., it has ... now: update
mdadm.conf". Then update the lines (`mdadm --examine --scan`) and the initramfs (`mkinitcpio -P`,
`update-initramfs -u`, `dracut -f`). Other metadata keep their container UUIDs.

**New.**
- Hot replacement: `mdadm <volume> --replace <disk>` of a member of a RAID1, RAID10 or RAID5 copies it onto the
  spare a rebuild would take, the member in service meanwhile; `--with <disk>` names the disk (a global spare, a
  dedicated one of the volume, or another initialized disk of the container with room). AMD has no replacement in
  place: it is recorded as a rebuild, the BIOS menu shows the volume Critical meanwhile, the AMD drivers go on with
  one stopped midway, and the disk replaced ends up Ready.
- `--kill-subarray` deletes any volume that is not running, not only the last ones: the later volumes and their md
  arrays go down one subarray number while they run, as AMD numbers them (not while one of them is reshaped).
- RAID10 → RAID0 (`--grow --level=0`): one member of each mirror stays, the data in place, the other disks free.
  RAIDABLE → RAID0 as `rcadm -T -r0` does it, in two steps: `--grow --level=0`, then `--grow --raid-devices=N`.
- The stripe size of a RAID0 (`--grow --chunk`, also with `--raid-devices`), recorded as AMD records it for a RAID5.
- A Volume gets one more member at its end (`mdadm --grow <volume> --add <disk>`), the data in place; AMD has no
  such change. mdadm stops and assembles the Volume again; if it is in use, md runs it larger from the next assembly.
- Spares: `-x N` at `--create` with the disks named gives a RAID1, RAID10 or RAID5 dedicated spares, as `rcadm -C`
  does; `--add` to a container with no `mdmon` (only RAID0 and Volume volumes), so that such a RAID0 can grow; with
  `POLICY ... action=spare` a blank disk plugged in becomes a global spare, and `mdadm --monitor` moves spares of a
  `spare-group` into an AMD container and gives its global spares to the other arrays (the disk then leaves the AMD
  set). Before, no such disk reached an AMD container ("cannot read 8:112").
- Freeing a disk: `mdadm <container> --remove <disk>`, then `mdadm --zero-superblock <disk>`, drops it from the
  configuration, as Clear Metadata of RAIDXpert2; the BIOS menu then shows it New. `--add` takes back a disk whose
  label was wiped while the configuration still has it, and a blank disk the Windows driver recorded as a non-RAID
  one (it records every new disk so), as AMD's Initialize does; one with a partition table, a file system or RAID
  metadata is refused, also with `--force`, but a spare of another md array, as `mdadm --monitor` moves it, is taken.
- `mdadm --assemble --force` of a volume AMD records with failed members until it cannot run (a RAID5 that lost two
  disks to a cable fault, one after the other): as many go back as it needs, the last to leave first, as AMD's
  Recover does; it runs Critical, and the next assembly needs no `--force`.
- `--examine` lists the volumes deleted from the configuration that its history still holds, each with the
  `mdadm --create --assume-clean` command that makes it again over its data (AMD's "Recreate a Deleted Array").
- `--update-subarray=N --update=hidden` / `no-hidden` of a stopped volume, as Hide / Un-Hide of the AMD tools;
  mdadm does not start a hidden volume (1.6.4 started one the AMD tools had hidden). `--update=background-scan` /
  `no-background-scan` sets the AMD drivers' background scan, also while the volume runs.
- AMD's Prefer Read of a RAID1 or RAID10 makes md's other members write-mostly, so md raid1 reads from the disks the
  AMD drivers read from (md raid10 does not avoid write-mostly ones); `--update=prefer-read-0` / `prefer-read-1` /
  `no-prefer-read` sets it, also while the volume runs, and `--write-mostly` at `--create`.
- `--create --write-zeroes` zeroes a new volume, as `rcadm -C -z`, with no initialization afterwards.
- Volume names as AMD takes them: 1 to 31 printable ASCII characters, none of `( ) ^ , | = " . [ ] \`, no two of one
  md name; a warning past the 17 characters the BIOS shows. `--examine` and `--detail` show a name AMD gave as AMD
  has it.
- A disk's write cache that the AMD software turned off or on (kept in the disk's label) is set so by `mdmon`, as
  the AMD driver does at each start; before, a cache turned off for AMD stayed on under Linux. NVMe is left alone.
- `--examine` and `--detail` give AMD's states, tasks, attributes and task priority in words.

**Fixed.**
- A volume the AMD driver was zeroing (`rcadm -C -z`) and left unfinished ran read-write as a RAID1 or RAID0, and the
  AMD driver, going on later, would zero what Linux had written. Now md initializes a RAID1, RAID10 or RAID5 left so
  from where the zeroing got to; a RAID0 or Volume is read-only.
- A copy of a member (dd, a cloning tool) carries its DeviceID, and mdadm took whichever of the two it read first:
  with the device names swapped at the next boot the volumes ran on the stale one (in a VM: RAID1 mirrors apart, a
  RAID0's data lost); `--add` of a copy gave it the DeviceID of the disk in service, and `--remove` of a copy took
  the spare role from its original. Now the newer configuration wins, then the disk md runs, then the one the
  DeviceID was made for (by its serial number, as the BIOS finds it), and `mdmon` makes the copy older; `--add`
  makes a copy a new disk. The Windows driver takes the disk on the lower port, a copy too: detach or wipe copies.
- A configuration last written by AMD's Linux driver, its disks coming one by one: a disk serving only RAID0 or
  Volume volumes that came after `mdmon` started was kept out of them for good, and they did not start.
- A global spare the Windows driver lost while running and got back was never rebuilt onto: mdadm kept the
  untyped record Windows gave it. It is made a RAID disk again, as both AMD drivers do.
- `--grow --level=0` of a RAID10 or RAID1 alone in its container was refused only after one member of each mirror
  was taken out, leaving it degraded for nothing (mdadm's `Grow.c`; by the code, IMSM the same with two volumes).
- An uninitialized RAID5 missing a member started only with `--force` (the AMD drivers run it Critical): a root on
  it booted in Windows but not in Linux. It now starts unless the bitmap shows a crash.
- A RAID10 growing in place or a RAID0 becoming a RAID10, a member failed, the system down before the end: the volume
  came back read-only for good. A new mirror missing when such a RAID0 was started held it for good. Both now go on
  degraded, as with the AMD driver.
- Common code of mdadm, for any external metadata (IMSM too): a member array left read-only without `mdmon` when
  another process held its container as it started; two mdadm at once reading md's `metadata_version` with an extra
  newline (a race in md: `--grow` refused, an empty line in `--detail --export`); a spare that came while mdadm held
  the monitor off detaching a member array from its container (by the code); a late `--grow` reshape manager
  managing an array stopped and assembled again under its name (for AMD: its window, `sync_max` and AMD's log of the
  migration on the new array; for IMSM: its window reset, the container unfrozen); a reshape held at its start up
  to 30 s; IMSM reading past a buffer, and `mdmon` able to fail the wrong disk, for a container stopped midway
  through a migration that adds disks; an `mdmon` stack that glibc refuses and replaces with 8 MiB of locked memory
  (12.4 MiB locked, now 4.4).

**Packaging.**
- `md-bitmap-ext-dkms` and `packaging/dkms/install.sh` built nothing for kernels with `+` after the number, as
  Debian's (`7.3.4+deb13-amd64`, backports): they build for them now.
- Its bases cover 6.18.57 to 6.18.66 and 7.3.0 to 7.3.7: 6.18.66 and 7.3.7 have the `drivers/md` files of 6.18.65
  and 7.3.6 (the `md.c` of 6.18.66 lacks the raid10 fix above).
- The patch and the series apply to upstream mdadm `2a52d0ba` (mdadm-4.6-143, 27 November 2026) instead of
  `4cd7d33c`; upstream moved its udev rules into `udev/`, the AMD handler relies on none of the changes, and
  `make install` installs the same files. The package gives mdadm `4.6.r143.g2a52d0ba` (`provides=mdadm`).

**Known issues.**
- On kernels before 7.3 the workaround starts the reshape manager some 50 ms after the reshape instead of about 1
  ms. A native array whose chunk or layout is changed with `--backup-file`, stopped in that moment, is then refused
  by `mdadm --assemble --backup-file` ("Failed to restore critical section for reshape, sorry."); the data are
  intact, `--invalid-backup` assembles it. mdadm alone has the same, narrower window. AMD takes no backup file.
- By the code, a read in the moment a RAID10 reshape starts may still go to the wrong place on those kernels (the
  workaround holds writes only; not seen in the tests, nothing is written wrong by it).
- After the container's UUID changed: a container line with no volume lines cannot be followed; a spare or a free
  disk that comes at boot before the members is left out of the container (with `AUTO -all`) until `mdadm.conf` is
  updated. After deleting a volume from the middle, make the `ARRAY` lines again: the later ones change `member=`.
- Otherwise as before.

**Tests.** Stage 53: a RAID10 chunk change with a write held right at its start (needs `strace`). Stage 74:
`mdadm.conf` of `-Es` or `-Ds` after the container UUID moved, through `-As` and `-I` (1.6.4 fails). Stages 5, 7, 10,
21, 23, 31, 38, 53 and 54 check the new behaviour where they checked a refusal. 865 checks in 87 stages, all pass in
a VM with the emulated AMD controllers (kernel 6.12). Most new features are not in this suite yet: they were tried
with a larger set of stages of the project on the same VM (1122 checks, all pass).

**Checked.**
- On real hardware (the test machine, a build of this release before its last fixes): `--kill-subarray` of a
  volume with two running volumes after it, which were renumbered while running; a disk freed with `--remove` and
  `--zero-superblock`: the BIOS menu showed it New, Delete Array of its Non-RAID array made it Ready with the same
  DeviceID, and `--add` made it a global spare again. With this release (packages 1.6.5-1, kernels 7.3.6 and
  6.18.66 LTS with `md_mod` from `md-bitmap-ext-dkms`): the stripe size of a RAID10 of two HDDs and two SSDs and
  of a RAID0 of two HDDs changed 64 <-> 128 KiB while each was being written all over, once on 7.3.6 and six
  times on 6.18.66: every sector as written, `md` check clean; then the BIOS menu showed both Normal with 128KB,
  and Windows (driver 9.3.3.218) showed them Healthy and read every MiB right.
- In emulation (the board's firmware in QEMU), the BIOS menu: hidden volumes Hidden; `-x` spares Dedicated, disks
  added without `mdmon` or under `POLICY` Global, a RAID0 made a RAID10 or volumes rebuilt onto them Normal; a
  replacement Critical midway, Normal at the end, the disk replaced Ready; RAIDABLE → RAID0 Transform midway;
  RAID10 → RAID0, RAIDABLE → RAID0, a RAID0 of another stripe size, a grown Volume and a re-created volume
  Normal; a RAID5 assembled with `--force` Critical; a freed disk, or one `mdadm --monitor` gave to an md array,
  New. The firmware reads all members of a grown Volume, and takes the original, not a copy.
- AMD's Linux driver (rcraid 9.3.3-00302) in emulation: hidden volumes and the scan setting, both ways; it reads each
  mirror from the member set as preferred; zeroed volumes Normal, its check clean; RAID10 → RAID0, a grown Volume,
  renumbered volumes and a re-created one Normal with their data; RAIDABLE → RAID0 and RAID0 stripe size changes
  (2 and 3 disks, both directions) and a RAID1 replacement, stopped midway by one side and finished by the other,
  the data the same; names both ways; it sets the disk write cache by the label, as `mdmon` now does.
- The Windows driver 9.3.3.218 in a VM: hidden volumes, the scan setting, `-x` spares and spares added without
  `mdmon`, RAID10 → RAID0, renumbered volumes, zeroed volumes, a volume assembled with `--force` (Critical), a
  re-created volume, a freed disk (New), a disk Windows had marked non-RAID and mdadm added (Windows rebuilt a RAID1
  onto it); finished by Linux: RAID0 stripe size, RAIDABLE → RAID0, `--replace --with`, a name, Prefer Read; cut
  off by a power cut and finished by Windows: a replacement, RAIDABLE → RAID0, a RAID0 stripe size change. Data the
  same both ways, `md` check clean.
- In a VM (kernel 6.12, the emulated AMD controllers): the project's fuller test set all pass; its stages for these
  changes fail on the code before them. Under AddressSanitizer and UBSan (the whole set on a build before the last
  fixes, the stages they touch on the release): no reports. On a Debian kernel 7.3.4 with the md bitmap module from
  DKMS, the set before the `mdadm.conf` change: all pass, Volume included. The upstream test suite on `2a52d0ba`: 69
  pass, 0 fail, 1 skipped, as for 1.6.4; of the 40 long reshape tests its CI leaves out, 39 pass and
  `07changelevelintr` fails now and then, as it does without the patch. `mdadm.conf` after the UUID changed, on loop
  devices: `--assemble --scan`, `-I` with and without `AUTO`, two AMD containers, each volume on its own container;
  with the UUID unchanged the same output as before.
  Booting in a VM through the board's firmware after the container's UUID changed, the old `mdadm.conf` in the
  initramfs: Debian 13 (initramfs-tools), Fedora (dracut) and Arch (mkinitcpio) boot with the root volume under
  its old name (1.6.4: Debian and Fedora stop in the emergency shell, Arch names it `<volume>_0`). The message is
  on the initramfs console; the system journal has it on Arch only with `rd.udev.log_level=debug`.
- Not tried on real hardware: the rest of this release (on 6.18.66 the race the workaround closes is narrow: the
  runs above show no harm, not the bug). Not tried:
  the Windows driver with a grown Volume, `POLICY` spares or the write cache; AMD's Linux driver with `--with` and
  `POLICY` or `--monitor` spares; NVMe with `--replace` and copies; the kernel workaround on 6.1 and 6.6.

## 1.6.4 — 2026-11-26

**Fixed.**
- The rebuild of a stale disk in an uninitialized RAID1 or RAID10 (made in the BIOS menu or by Windows, never
  started in Linux) could be lost without a trace. In such a volume the BIOS menu takes a disk that missed a
  configuration out of the second copy of the volume's record only, the one that tracks the initialization, and
  leaves it in service in the first; md then rebuilds that disk. When md began the rebuild before the
  initialization ended - a RAID1 of NVMe disks that come before the SATA disks of the container, as udev usually
  brings them, or a RAID10 with a disk of another volume coming late - `mdmon` ended the initialization by
  dropping the second copy, and the rebuild was recorded from a record with its target in service. Cut short
  midway (a power cut, a reboot), the rebuild was lost: mdadm assembled the volume in sync, the BIOS menu showed
  it Normal, AMD's Linux driver "rebuilt" it from the stale disk, and the part past the cut stayed stale on that
  disk, read back whenever a read went to it. Now `mdmon` records such a disk offline as the initialization ends:
  the menu shows the volume Critical, and mdadm (an older one too) and AMD's Linux driver go on with the rebuild.
- Who is hit, all at once: an uninitialized volume; one of its disks missed a configuration while the volume was
  not running (mdadm writes one then only for a reason, such as a failure in another volume on the same disks);
  the BIOS menu wrote a configuration before Linux saw that disk again (Initialize Disk of a new disk, say); the
  order of disks above; a rebuild cut short. Rare, and silent. Seen in emulation with 1.6.1 for a RAID1 and a
  RAID10; 1.6.2 and 1.6.3 have the same code; earlier releases were not checked. On a volume already hit, `md`
  check (`echo check > /sys/block/mdX/md/sync_action`, then `mismatch_cnt`) finds the mirrors apart.
- The known issue of 1.6.3, a bug of md in the kernel (`raid0`, kernels 6.6 to 6.17 and the stable 5.15.y,
  6.1.y, 6.6.y and 6.12.y), is worked around: right before md turns a RAID0 grown onto more disks from raid4 back
  into raid0, `mdadm --grow` limits the I/O md accepts to one chunk (`queue/max_sectors_kb`), so that I/O in that
  moment reads and writes the right places. A RAID0 may stay in use while it grows. The change is in the common
  code of `--grow`, for any metadata (md 1.2, IMSM, AMD); on 6.18 and later the kernel needs none of it.
- `mdmon` could crash with a double free, or free the live array of another volume, when md stopped a volume
  while `mdmon` was adding a spare to it: `mdadm --stop` of a RAID10 midway through its resync while the
  rebuild of a RAID5 on the same disks waited for it (AMD runs one transform at a time in a container, so a
  rebuild that waited is offered just as the other volume stops), or `mdadm --stop` of the container in that
  state. The container was left without `mdmon`, the RAID5 write-pending. Seen in emulation with 1.6.1 and
  1.6.3 (the RAID10 case in 5 of 5 tries with 1.6.3; the stop of the container in 3 of 20 runs, quietly). The
  fix is in the common code of `mdmon` (`managemon.c`, `monitor.c`; Intel IMSM takes the same path, seen there
  only with a debug hook that forces the moment) and in `super-amd.c`.

**Packaging.** `md-bitmap-ext-dkms` covers Linux 6.18.65 and 7.3.6 too, whose `drivers/md` changed: for them the
package of 1.6.3 built nothing, and volumes ran without the md bitmap. Its bases now cover 6.18.57 to 6.18.65 and
7.3.0 to 7.3.6.

**Known issues.** As in 1.6.1.

**Tests.** Stage 72: the stale member of an uninitialized RAID1 that the menu took out of the second copy, the
disks from the BIOS menu's own records, the NVMe disks coming first: md rebuilds it, and `mdmon` records it
offline as the initialization ends (1.6.3 fails). Stage 73: a RAID0 of 2 → 3 grown under O_DIRECT reads, AMD
and md 1.2: no wrong read, also across the level change (1.6.3 fails on a kernel with the bug). 856 checks in
86 stages, all pass in a VM with the emulated AMD controllers (kernel 6.12).

**Checked.** In emulation (the board's firmware in QEMU, AMD's Linux driver rcraid 9.3.3-00302 in a guest): a
RAID1 on NVMe and a RAID10 in that state, their rebuild cut short midway. With 1.6.1 the RAID1 was assembled in
sync with the mirrors apart past the cut (`md` check 273920) and the menu showed it Normal; rcraid "rebuilt" the
RAID10 from its stale disk and read stale data back. With 1.6.4 the menu shows them Critical, mdadm finishes the
rebuild (the RAID1 from its mark), rcraid finishes the RAID10, and the volumes read back as written (SHA-256),
`md` check 0; the menu then shows the RAID1 Normal. rcraid with the RAID1 on NVMe was not tried (it does not run NVMe
in emulation). In a VM on kernel 6.12.116: without the workaround every grow of a RAID0 of 2 → 3 disks gave
wrong reads to O_DIRECT readers in the moment of the level change (AMD 24 of 24, md 1.2 8 of 8, IMSM 7 of 7),
and a write landed on other data; with it, no wrong read or write in 15 grows (AMD, md 1.2 and IMSM, 6 of them
under writes); on 7.2.12 the bug does not show. Not tried: Windows and real hardware (the md bug does not
involve the BIOS or Windows), raid10 → raid0 and the size change of an external RAID0 (the same path by the
code), buffered writes.
In emulation, `mdadm --stop` of a RAID10 midway through its resync with the rebuild of a RAID5 waiting:
`mdmon` alive in 5 of 5 tries, the RAID5 rebuilt, `md` check 0 for both; `mdadm --stop` of a container with a
rebuild waiting, 20 of 20 runs without a crash (1.6.3: 3 of 20; the last of the four changes, in `super-amd.c`,
was checked by this one only); with a debug hook that stops the volume at the worst moment, on loop devices, 12
of 12 without a crash or a descriptor closed twice, AMD and IMSM (without the change to `monitor.c`: AMD crashed
3 of 3, IMSM freed a live array 6 of 6).
Each of the 62 patches of the series builds with gcc and clang without new warnings, and
together they give the tree of the patch; the Arch packages build with the PKGBUILD of `packaging/arch/`;
`md-bitmap-ext.patch` and the two md patches of `kernel/` apply to 6.18.65 and 7.3.6. On the test machine, kernels
7.3.6 and 6.18.65 LTS of CachyOS: the packages installed over 1.6.3, `md_mod` built by DKMS from the new bases and
loaded, a RAID10 of two HDDs and two SATA SSDs ran with the md bitmap, `md` check clean; the volumes made earlier
assembled and read back as written. mdadm's own test suite: 69 pass, 0 fail, 1 skipped on upstream `4cd7d33c`, as
for 1.6.1.

## 1.6.3 — 2026-11-23

**Fixed.**
- A migration onto more disks that the AMD driver itself was carrying out — more disks for a RAID0 or a RAID5, a
  RAID1 into a RAID5 (`rcadm -T`; the Windows driver's Transform is not tried) — and that was cut short in its last
  milliseconds was reshaped by mdadm again from the start when it assembled the volume: md read the old layout over
  the data the AMD driver had moved already, and the whole volume was lost. The AMD driver ends such a migration
  so: its log of the migration goes "completed", a few milliseconds later the "100 %" record, then the log is
  cleared and the final record written. A power cut, a crash or a reset after the log went "completed" and before
  the final record left a state mdadm did not take as far as it was: it took only a log "started", and only a
  "100 %" of exactly 100 % (the AMD driver writes the "100 %" of a RAID0 that grows its capacity at the old
  capacity: 67.29 % for a RAID0 of two onto three). Now md goes on from where the copy ended, or runs the volume
  as it is when the copy is done, as the AMD driver does.
- Who is hit: a volume whose migration the AMD driver began, cut short in that window and then assembled by this
  mdadm — 1.5 to 1.6.2 have the same code (tried with 1.6.1; 1.6.2 has the same mdadm). In emulation the window
  was 10 to 60 ms at the end of a migration of a RAID0, 2 to 6 ms of a RAID5. Migrations this mdadm began are not
  hit: mdmon writes no "completed" log, and its "100 %" is 100 %. If the AMD driver's migration of yours was cut
  short and the volume has not been assembled by mdadm since, install 1.6.3 first. A volume already hit cannot be
  repaired by mdadm.

**Known issues.** A bug of md in the kernel (`raid0`, kernels 6.6 to 6.17 and the stable 5.15.y, 6.1.y, 6.6.y
and 6.12.y; fixed in 6.18 along the way, commit e0ed2bca7bef): I/O that reaches md in the moment a RAID0 grown
onto more disks (`mdadm --grow --raid-devices`, with any metadata, not only AMD) changes from raid4 back to
raid0 can read data of other places and write to the wrong places, silently. Found in a VM on kernel 6.12.116,
reproduced with md 1.2 and IMSM too. On those kernels grow a RAID0 with the volume idle (unmounted, or nothing
reading or writing it until the growth ends); on 6.18 and later there is no need. A workaround in mdadm will
come in the next release. Otherwise as in 1.6.1.

**Tests.** Stage 71: the end of migrations of AMD's Linux driver (rcraid 9.3.3-00302) cut short at moments of that
window, the disks made from rcraid's own records of those moments — a RAID0 of 2 → 3 (the log "completed"; the
"100 %" record with the log and without it) and a RAID5 of 3 → 4: md goes on from the log's mark or runs the volume
at once at its new size, and the RAID5 is ended by mdmon as the AMD driver ends it. 850 checks in 84 stages, all
pass in a VM with the emulated AMD controllers.

**Checked.** In emulation with rcraid 9.3.3-00302, on volumes with random data: the four states of stage 71 with
their data — 1.6.1 reshaped the RAID0 and the RAID5 from the start, and the volume read back different, also after
it was assembled again; 1.6.3 reads them back as written, also after assembling them again; rcraid itself finishes
the same states with the data intact. A RAID1 into a RAID5 ends with the same records and was not tried with
data. Not tried: the Windows driver (whether it ends its migrations the same way),
real hardware. Each of the 56 patches of the series builds with gcc and clang without new warnings, and together
they give the tree of the patch; the Arch packages build with the PKGBUILD of `packaging/arch/`. mdadm's own test
suite was not run again: the fix is in the AMD handler (`super-amd.c`) alone.

## 1.6.2 — 2026-11-23

Packaging only: mdadm and mdmon are the same as in 1.6.1.

**Fixed.**
- `md-bitmap-ext-dkms` was built for kernels that load only modules signed by their own key
  (`CONFIG_MODULE_SIG_FORCE`), such as `linux-cachyos-eac` of CachyOS (November 2026, for Easy Anti-Cheat). Such a
  kernel refuses the module DKMS signs with its own key, even with that key enrolled, and does not fall back to its
  own `md_mod`: no md array would start there, and a system with its root on a volume would not boot with that
  kernel. DKMS now skips such kernels, and they keep their own `md_mod` (arrays work, without the md bitmap).

**Checked.** In an Arch container with the headers of `linux-cachyos-eac` and `linux-cachyos` 7.3.5-2 and DKMS
3.4.5: 1.6.1 builds the module for both kernels; 1.6.2 skips the EAC kernel and builds for the other one. The
packages built and installed on the test PC (kernels 7.3.5 and 6.18 LTS). The EAC kernel itself was not booted:
that it refuses the module is read from its configuration (`MODULE_SIG_FORCE`, no machine keyring).

## 1.6.1 — 2026-11-22

**Fixed.**
- Growing a RAID1, RAID10 or RAID5 in place (`mdadm --grow --size`, since 1.4), stopped midway and then finished
  by the Windows driver, left a strip of the new part without its mirror copy or parity: from where md had
  stopped to the end of the region mdmon had logged (a region is 9 MiB of the volume for a RAID1, 16 MiB for a
  RAID10, 9 MiB a data disk for a RAID5). The Windows driver (9.3.3.218) takes the region at the log's mark as done
  and goes on from the next one; AMD's Linux driver repeats it. mdmon now logs the region below the one md is in,
  so that either driver goes on at or below where md stopped. User data written before the growth were not
  touched; a disk failing there later would have read wrong data back. Found on real hardware: a RAID5 finished
  by Windows had 7680 sectors of wrong parity, exactly in that strip.
- If such a growth of yours was finished by Windows, a check shows it (`echo check >
  /sys/block/mdX/md/sync_action`, then `mismatch_cnt`), and `repair` instead of `check` rewrites it.
- Growing in place refuses a volume smaller than one region of the log: there is no region
  below its old end to log.

**Tests.** Stage 70: the new part of a RAID1 different on its two halves, the growth stopped midway — md has
mirrored everything below the end of the logged region, where the Windows driver goes on; the growth of a too
small volume is refused. Stage 48 checks the log a region lower. 845 checks in 83 stages, all pass in a VM with
the emulated AMD controllers. mdadm's own tests on `4cd7d33c`: 69 pass, 0 fail, 1 skipped.

**On real hardware** (MSI X870E, BIOS 1.A93, kernel 7.3.5). A RAID5 of three disks, a RAID10 2 × 2 and a RAID1,
1 GiB a member grown to 2 GiB, the new part filled with random data first, stopped with `mdadm -S` twice and
going on after assembly, then finished by the Windows driver: `md` check clean on all three, every sector of the
old part right (with 1.6 the RAID5 showed the bug above). The BIOS menu shows the RAID5 of 1.6's second migration
as Normal, 128 KB, all disks online, and writes nothing to the disks; after the release, a RAID10 and a RAID5
grown by Linux: Normal with the new size, nothing written.

## 1.6 — 2026-11-22

**Base.** The patch and the series now apply to upstream mdadm `4cd7d33c` (mdadm-4.6-132, 20 November 2026) instead
of `5542bf40`. Upstream renamed `mdopen.c` to `mddev.c` (one line of the `Makefile` in the patch follows it),
dropped `raid5extend.c` and the static build, and added tests and an IMSM `--data-offset`; the AMD handler relies on
none of it. The package gives mdadm `4.6.r132.g4cd7d33c` (`provides=mdadm`).

**New.**
- A volume whose data a migration moved already (more disks, RAID1 → RAID5, stripe size) gets more disks again
  with `mdadm --grow --raid-devices` (a RAID0 or a RAID5), as AMD does it: in place, the first stripes through the
  log of their data AMD keeps in front of each member. A migration stopped in those first stripes, by mdadm or by
  the AMD driver, is finished there as the volume is assembled, before md runs it; before, such a volume was not
  assembled, or ran as it was with the migration left recorded.
- `mdadm --grow --chunk` of such a volume (a RAID5 or a RAID10): the data go back up 9 MiB, from the end of the
  volume, as the AMD driver would move them; md reshapes it backwards. More disks and another stripe size at once
  stay refused for such a volume: one, then the other. Two fixes of mdadm's own `Grow.c` and `sysfs.c` (patches 32
  and 33 of `mdadm/series/`): a reshape whose data move up is held from its end - also where `mdadm --grow --continue`, as the
  `mdadm-grow-continue@` unit runs it under systemd, takes it on -, and md is given the new data
  offsets the way it takes higher ones.
- Both tried in emulation with AMD's Linux driver (rcraid 9.3.3), both ways: it finishes ours stopped midway,
  mdadm finishes its own, the final records the same as the AMD driver's; on real hardware the Windows driver
  finishes ours (below).

**Fixed.**
- Going on with the AMD driver's own second migration of a RAID0 (more disks again, stopped midway) could hang for
  good (1.5 and 1.5.1): md was held across a stripe of the old layout, a read of that stripe waited for md, and
  mdadm, moving the window of writes it holds, waited for that read. The window now moves only where stripes of
  both layouts end, and assembly takes such a migration on to that point first. Reproduced on loop devices from
  the AMD driver's own marks (RAID0 of 3 → 4 and 4 → 5 disks); gone with the fix.
- A safeguard: mdadm refuses a migration whose record would not read back as one md reshapes — mdadm would then
  reshape the volume its own way, without the AMD log. No such case is known.

**Tests.** Stages 65 (a second migration of a RAID0 and a RAID5 in place, ours and the AMD driver's, stopped in
the first stripes), 66 (the stripe size of such a volume changed backwards, ours and the AMD driver's, stopped
midway), 67 (no hang with a reader where md is held midway through a stripe of the old layout), 68 (stripe
size changes one after another without a pause) and 69 (that change backwards carried on by `mdadm --grow
--continue`, its manager killed at the start, midway and after assembly), with two new fixtures of the AMD driver's snapshots
(`2026-11-19-rcraid-second-migration/`, `2026-11-20-rcraid-chunk-backwards/`); stages 51, 53 and 54 check what
changed for data moved already. 842 checks in 82 stages, all pass in a VM with the emulated AMD controllers.
mdadm's own tests on `4cd7d33c`: 69 pass, 0 fail,
1 skipped (two more tests upstream).

**On real hardware** (MSI X870E, BIOS 1.A93, kernel 7.3.5; two HDDs and two SATA SSDs, 1 GiB of each, every sector
holding its own number). A RAID10 2 × 2 whose data a first stripe size change had moved down: `--grow --chunk=64`,
backwards; stopped with `mdadm -S` twice, it went on after assembly under systemd from the AMD log, every sector
right while md reshaped; stopped at 60 %, the Windows driver (9.3.3.218) finished it: 64 KiB, the data 9 MiB
higher, every sector right, `md` check clean. A RAID5 of three disks (64 → 128 KiB first, the data moved down) got
a fourth disk in place (`--add-spare`, `--raid-devices=4`), stopped at 30 % and 60 % the same way: Windows finished
it, 3 GiB, every sector right, `md` check clean. The first run of the RAID10 change stood at 0: `mdadm --grow
--continue`, which carries a reshape on under systemd, read the progress of a reshape md runs backwards as counted
from the start (fixed before the release, patch 32; stage 69). Not looked at with this release: the BIOS menu.

## 1.5.1 — 2026-11-21

**Fixed.**
- A RAID10 stopped with `mdadm -S` in the middle of a stripe size change (`mdadm --grow --chunk`) could come back
  with part of one region left in the old layout: after assembly the volume read wrong data there, silently (`md`
  check found nothing). While md cleans up the reshape it was stopped in, it shows the whole volume done for a few
  milliseconds, and the migration manager took that for the end of the region and recorded the next one as
  reached. In a VM 9 of 50 stops of small volumes went wrong with 1.5, none of 50 with the fix; RAID5 and RAID0
  did not show it.
- A RAID10 of six disks (3 × 2) whose stripe size change was stopped in every other region of the migration did
  not go on after assembly: "Cannot continue reshape", the volume stayed read-only, and while it stood so it read
  wrong data in the part md had moved already (the data on the disks were intact). mdadm held md where the
  migration goes on from in the units of a RAID5, a position md refuses for a RAID10 of three mirror pairs; a
  RAID10 of four disks went on by chance. A fix of mdadm's own `Grow.c`, and the same in `Assemble.c` for a volume
  that waits for another migration of its container (that case not tried). The wrong reads are the kernel's: its
  raid10 reads a reshape that stands still with the old data offset, native arrays too; with the fix the reshape
  goes on instead.
- A RAID10 whose stripe size change was stopped with `mdadm -S` could come back with up to a third of the volume
  left in the old layout (on real hardware: a RAID10 of four disks stopped at 31 % was assembled at 64 %, and all
  between read wrong data; `md` check found nothing). Three things went wrong together. `mdmon` wrote the metadata
  as md ended the reshape it was stopped in, then told md to go on - and so ran the volume it had just stopped again
  (a fix of mdmon's own `monitor.c`; Intel IMSM takes the same path, not tried). The volume that came back made udev
  start a second migration manager (`mdadm-grow-continue@`) as the first one left; it took how far md had been let
  go for where md was - for a RAID10 twice that, as mdadm's `Grow.c` counted a RAID10's position as a RAID5's (fixed
  too) - and recorded the migration in the AMD log there, where md went on from after assembly. The manager now goes
  on from the AMD log on the disks, as md and the AMD driver do after assembly. It also no longer takes the whole
  volume that `/proc/mdstat` shows for a moment as md is interrupted without being frozen first for the end of a
  region, and no longer crashes (SIGSEGV) when the container was stopped by the time it ended. In a VM, a second
  manager on a running volume left the data wrong every time before the fix (3 of 3) and never with it; `mdadm -S`
  ran the volume again in 21 of 24 stops before, in none of 9 with it.

**Tests.** Stages 62 (a RAID10 stopped with `mdadm -S` midway through a stripe size change, 24 times), 63 (a
RAID10 of 3 × 2 and of 2 × 2 stopped at different places goes on after assembly) and 64 (a second migration
manager on a running RAID10, md interrupted without being frozen, `mdmon` and a volume stopped with `mdadm -S`):
797 checks in 77 stages, all pass in a VM with the emulated AMD controllers. mdadm's own tests pass as
before (67 pass, 1 skipped, as upstream).

**On real hardware** (the board, Windows with driver 9.3.3.218): a RAID10 of two HDDs and two SSDs stopped with
`mdadm -S` midway through a stripe size change (five times; and twice in a row, then finished by Windows),
and a second migration manager forced on it - every sector right after assembly, `md` check clean
([docs/testing.md](docs/testing.md#hardware)). The BIOS menu was not looked at with this fix (it showed such a
volume as "Transform" with the first one).

## 1.5 — 2026-11-19

**New.**
- `mdadm --grow --raid-devices` gives a RAID0 or a RAID5 more disks, and `mdadm --grow --level=5
  --layout=right-asymmetric --raid-devices=N` makes a RAID1 of two a RAID5, as the AMD migrations (`rcadm -T`) do:
  md reshapes the volume and moves the data of each member 9 MiB down, as AMD does. The new disks come from the
  container's spares as with AMD: the volume's dedicated spares (`--add-spare`, also a disk of the container with
  room) first, then the global ones; a RAID0 takes global spares only.
- `mdadm --grow --chunk` changes the stripe size of a RAID5 or a RAID10 in place (64, 128 or 256 KiB), which AMD's
  own tools do not offer; it is recorded as an AMD migration, and the AMD drivers take it.
- Tried on real hardware with the BIOS menu and Windows (driver 9.3.3.218): RAID5 of 3 → 4 disks, RAID0 of 2 → 3,
  RAID1 of two → RAID5 of 3, the stripe size of a RAID5 and of a RAID10. Stopped midway by mdadm, the BIOS menu
  shows the volume as "Transform" and the Windows driver finishes the migration; the same both ways with AMD's
  Linux driver in emulation. In a VM, the Windows drivers 9.3.3.329 and 9.5 take them the same way. A RAID10
  stripe size change stopped midway is best finished before the volume is read under Windows: reading it while
  the Windows driver carries the change on may stall it (all three driver versions; the data stay safe).
- A volume in the middle of such an AMD migration is now assembled, and `mdmon` finishes the migration.
- A migration stopped before md moved anything goes on from the start at the next assembly, as with the AMD driver
  and IMSM; before, a RAID5 dropped it and a RAID0 kept it recorded until the next `--grow`. A fix of mdadm's own
  `Assemble.c` and `Grow.c`: a reshape that moves the data, at its start, is continued like one in the middle.
- Several migrations the AMD driver left in one container are finished one after the other, without a new
  assembly; a volume that waits for its turn is assembled read-only. A fix of `Assemble.c` and `Grow.c` too.
- A volume the AMD driver recorded offline because all its disks went away together is taken back without a
  rebuild when they come back with the same configuration, also one at a time, as the AMD driver does; not when
  they bring different ones (the AMD driver takes it then, with mirrors that differ). Volumes whose members all
  fell behind together are assembled from them. Tried in emulation with AMD's Linux driver.
- `md-bitmap-ext-dkms` covers Linux 6.18.64 and 7.3.5 too: their `drivers/md` is that of 6.18.63 and 7.3.4.
  Built for CachyOS 7.3.5.

**Fixed.**
- A disk that did not take the AMD transform log (a write error on that one sector) kept the log from the disks after
  it: an initialization or a rebuild went on from the start after a restart, and the AMD driver could read no mark.
  The log now goes on every disk that takes it, and the disk that did not take it is failed in md where the volume
  runs on without it, as the AMD driver fails it: its copy, left behind, is read by no one. Where the volume cannot
  do without it (a RAID0 being reshaped, a volume degraded already) the reshape waits at its region, and so do the
  writes to the region; they wait too while md does not reshape (frozen, interrupted). (With the migrations that
  move data, new in this release, it would have lost data written meanwhile.) Tried with AMD's Linux driver in
  emulation: it fails such a disk's element the same way; the Windows drivers 9.3.3.218, 9.3.3.329 and 9.5 (in a
  VM) take the degraded volume, finished by Linux or stopped midway and finished by Windows, with the same data.
- A disk md failed in one volume was failed by `mdmon` in every volume of the container, recorded offline and
  written to no more: a RAID1 or RAID5 sharing the disk lost it for no reason, and the metadata differed from what
  the AMD driver writes. It is now failed in that volume alone, as the AMD driver records it (tried with AMD's
  Linux driver in emulation, and with the Windows drivers 9.3.3.218, 9.3.3.329 and 9.5 in a VM: the other volumes
  normal, the disk online, the data the same; on real hardware the BIOS menu and Windows 9.3.3.218 see it so
  too, see [docs/testing.md](docs/testing.md#hardware)); a disk failed in every volume it serves, one a configuration write
  failed on, and one that goes away are recorded offline, as IMSM does. If the Windows driver then rebuilds a
  volume onto such a disk, mdadm resyncs that volume once. The change in mdmon's own code is used by no other
  format.
- With an `mdmon` that had exited but was not reaped (the shutdown ramfs of systemd), mdadm took it for running:
  `--stop` of a container waited 5 s and said "still running", and `-I` of a container left its volume read-only
  without mdmon. mdadm also no longer holds the container while it starts mdmon, which could cost about 4 s when an
  mdmon was coming up at the same time. Both in mdadm's own code, for IMSM as well.
- `mdadm -A <volume> --uuid=... <container>` (or `--name`) no longer says "<container> has wrong uuid" for each
  other volume of the container before the one it assembles; for IMSM as well.
- A member the AMD driver had recorded as away (its disk not found, the volume not written since) stayed so while
  md wrote the volume without it: had the disk come back under the AMD driver, the driver would have taken its
  stale copy without a rebuild. It is now recorded as failed before the first write, as the AMD driver does.
- A disk that joined the container after `mdmon` had written the configuration, and that md runs in sync, now
  gets the current configuration at once; a migration of its volume no longer refuses to start.

**Tests.** Stages 51 (RAID5 + disks, RAID1 → RAID5), 52 (two disks away together), 53 (the chunk), 54 (RAID0 +
disks), 55 (migrations stopped before their first region), 56 (volumes recorded offline), 57 and 60 (a member
that does not take the transform log), 58 (a zombie `mdmon`), 59 (`-A --uuid`, `--name`) and 61 (a member failed
in one volume); fixtures `tests/fixtures/2026-11-15-rcraid-chunk/`, `2026-11-16-rcraid-chunk-begun/`,
`2026-11-15-rcraid-away/` and two more snapshots in `2026-11-15-rcraid-migrations/`: 791 checks in 74 stages.

**On real hardware** (the board, its BIOS menu and Windows with driver 9.3.3.218): the migrations and a member
failed in one volume, booting Linux and Windows from volumes with this release ([docs/testing.md](docs/testing.md#hardware)).
Not there yet: a disk that does not take the transform log (emulation and a VM only), a disk that goes away or
fails in every volume it serves, and two disks away together (they need the disks unplugged).

## 1.4 — 2026-11-15

**New.**
- `mdadm --grow --size` makes a RAID1, RAID10 or RAID5 larger in place, and `mdadm --grow --level=10` makes a
  RAID0 of n disks a RAID10 of 2n with n spares of the container, as the AMD migrations (`rcadm -T`) do. The
  migration is recorded as the AMD driver records it: stopped midway, it goes on from where it was, under md or
  under AMD's Linux driver 9.3.3-00302, both ways; such a migration that driver started is finished by `mdmon`.
  Tried in emulation with that driver; not with Windows or the BIOS.
- `mdadm --detail-platform -e amd` (and `--export`) shows what the AMD firmware takes for RAID: the EFI variable
  `AMD_RAID`, the controllers it makes the firmware take with the disks behind them and their serial numbers, the
  levels, chunk sizes and limits of `--create`. A controller path as the argument shows that one only.
- `packaging/dkms/install.sh` installs the optional md bitmap module (the one of `md-bitmap-ext-dkms`) on
  distributions without the Arch package; tried on openSUSE Tumbleweed in emulation. Fedora 45 and Ubuntu 26.04
  build md into the kernel: there only a kernel rebuilt with `kernel/` gets the fix. With Secure Boot, the DKMS key
  must be enrolled first, or no md array starts ([install.md](docs/install.md#the-dkms-module-without-the-arch-package)).

**Fixed.**
- Volumes that an AMD migration grew by adding disks (RAID0 or RAID5 onto more disks, RAID1 → RAID5) are now
  assembled. Such a migration moves the data of each member down, to 1 MiB into its extent, and leaves them there;
  mdadm took the volume for a broken one ("member extents are not where AMD puts them"). Tried in emulation with
  `rcadm -T` of AMD's Linux driver 9.3.3-00302: the volumes read the same under md as under that driver, `md`
  check clean. Not tried with RAIDXpert2 in Windows. A volume in the middle of such a migration is still not
  assembled.
- A rebuild target that lost the end of its rebuild (its write cache gone at a power loss, so that it holds
  the configuration of the rebuild's middle) is rebuilt again from the start. Before, `mdmon` wrote it the
  current configuration when it rebuilt another volume onto that disk, and the volume it had been rebuilt into
  started in sync with mirrors that differ; the Windows driver does the same. Tried in emulation, and in a VM
  with the Windows driver 9.3.3.329 and 9.3.3.218 after Linux: Windows boots, its volumes Normal, the data the same.
- After `mdmon` took over a configuration the AMD driver wrote, disks that came after its first write (spares, for
  one) kept the AMD driver's configuration; that driver then took its own configuration as the newer one and the
  volume offline. Found in emulation with AMD's Linux driver after its migration; it can happen with any
  configuration of the AMD driver whose spares come after the members.
- `mdadm --grow --size` of a volume of a container that was assembled but not yet written to (md keeps it
  read-only until the first write) failed with "Cannot set device size: Read-only file system". A fix of
  mdadm's own `Grow.c`, as it already does when the number of disks changes.
- `mdmon` tells the kernel log of a write of the configuration, the transform log or the AMD bitmap that keeps
  failing once, and once more when it goes through again; before, it wrote the line at every write it tried.

**Tests.** Stages 45 (`--detail-platform`), 46 (a write that keeps failing), 47 (volumes after AMD migrations;
fixtures `tests/fixtures/2026-11-15-rcraid-migrations/`), 48 (growing in place), 49 (RAID0 → RAID10; fixtures
`tests/fixtures/2026-11-15-rcraid-grow/`) and 50 (a rebuild target that lost the end of its rebuild): 639 checks in 63 stages.
`tests/run.sh` unmounts the suite's work area when it ends (it stayed mounted, and the work directory could not be
removed without `umount`).

**Docs.**
- `mdadm(8)` and [usage.md](docs/usage.md#growing-a-volume-raid0--raid10): growing a volume in place and
  RAID0 → RAID10. The patch series has 35 patches: a new one of common code (21, `--grow --size` of a read-auto
  member array) and a new stage of the handler (33, the migrations).
- The Windows driver 9.3.3.329 tried in a VM against 1.3 ([testing.md](docs/testing.md#amd-drivers)): no difference
  from 9.3.3.218 that matters to this mdadm. After a Linux crash 9.3.3.218 and 9.3.3.329 make the mirrors agree only
  near the start of the volume (testing.md said they checked the mirrors); `mdmon` resyncs such volumes anyway.
- The roadmap no longer lists DKMS modules: `md-bitmap-ext-dkms` is an optional package, and the TRIM
  fix (`kernel/blk-discard/`) cannot be a module at all: it is in the block layer, which is built into the kernel.

## 1.3 — 2026-11-15

**Fixed.**
- A volume whose check (Verify) in Windows was cut short, by a power loss for one, is no longer assembled read-only:
  md resyncs it from where the AMD driver's transform log has it, and `mdmon` records the check as completed, as
  the AMD driver does; Windows then takes the volume as Normal (tried with the Windows driver 9.5.0-00201 and
  9.3.3.218 in a VM). The end of an initialization now also clears the transform fields the AMD driver clears.
- After a boot with a disk missing, a volume the boot does not need is started degraded as well, 30 to 90 s after
  boot, by mdadm's own last-resort timer. Before, it stayed inactive until `mdadm --run`: the timer started in the
  initramfs was stopped at the switch to the real root. Tried in emulation on Arch, CachyOS, Debian 13, Ubuntu
  24.04 and 26.04, Fedora 45, AlmaLinux 9.8 and 10.2, openSUSE Tumbleweed and Leap 16.1; not on real hardware.
- `mdadm --create` of a Volume (linear) on a kernel without `md-linear` (Debian 13, Ubuntu 24.04) is refused before
  anything is written. Before, the volume was written into the AMD configuration and then failed to start.

**Tests.** Stages 43 (a check cut short in Windows) and 44 (a Volume on a kernel without `md-linear`): 586 checks in
57 stages. The scripts in the repository are executable again (after a clone, `tests/run.sh` failed with
"Permission denied"), and `run.sh` says so when files of an earlier run as root are in its work directory.

**Packaging.**
- Drop-ins for `mdadm-last-resort@.timer` and `.service` (`IgnoreOnIsolate`, the initramfs waits for a running
  `mdadm --run`, a 90 s start timeout) in the Arch package and the dracut module; a `local-bottom` script for
  initramfs-tools.

**Docs.**
- The install guide was followed as written, booting from a volume in emulation, on Arch, Debian 13, Ubuntu 24.04
  and 26.04, Fedora 45, AlmaLinux 9.8 and 10.2, openSUSE Tumbleweed and Leap 16.1; Manjaro, EndeavourOS and Linux
  Mint were checked in containers, Gentoo, NixOS, Void and Alpine build. Fixes from that: the dnf versionlock plugin
  on RHEL 9 and 10, Uninstall steps for Ubuntu 26.04 and openSUSE, a warning not to uninstall with the root on a
  volume, which kernels ship `md-linear` ([testing.md](docs/testing.md#distributions)).

**Known issues.**
- Debian and Ubuntu with the root on a volume: restart `mdmon@` after installing a new build, or the root volume
  resyncs after the next reboot ([install.md](docs/install.md#debian-and-ubuntu-initramfs-tools)).

## 1.2 — 2026-11-14

**New.**
- After Linux crashed while writing and the Windows driver cleared the AMD bitmap without checking the volume
  (9.5.0 does that; 9.3.3 leaves RAID5 parity unchecked), md now resyncs the volume at the next assembly: `mdmon`
  keeps its own copy of the bitmap's state, in a sector of the volume's reserved area the AMD drivers do not write,
  and `--examine` reports it (patch 25). Tried with the Windows driver 9.5.0-00201 in a VM on RAID1, RAID5 and
  RAID10, and on a RAID1 with the md bitmap (resynced by its bits only); not tried with 9.3.3.

**Fixed.**
- A rebuild or an initialization started by the Windows driver 9.5.0 and finished by `mdmon` no longer leaves that
  driver's flag `0x20000000` on the volume.
- `/etc/mdadm.conf` of the Arch package said `DEVICE partitions`, so `mdadm --assemble --scan` assembled AMD
  containers but not the volumes in them. It now says `DEVICE partitions containers`. Booting was not affected:
  udev assembles the volumes. A changed `/etc/mdadm.conf` is kept by pacman (`.pacnew`): add `containers` by hand.

**Tests.** Stages 41 (a crash, then the AMD bitmap cleared as Windows 9.5 does) and 42 (the flag of Windows 9.5 at the
end of a transform mdmon finishes): 573 checks in 55 stages.

**Packaging.**
- The package version is now the mdadm-amd release (`1.2`; a build between releases `1.1.r<n>`) instead of the
  mdadm version (`4.6.r112.g5542bf40`); `provides=mdadm` still gives the mdadm version. Pacman sees the change as
  a downgrade once: install the new package with `pacman -U`, later releases upgrade as usual.
- `replaces=raidtools` dropped (inherited from the Arch package, meaningless here).
- `md-bitmap-ext-dkms` covers Linux 6.18.57 to 6.18.63 too (the `linux-lts` of Arch and CachyOS), with three more
  bases: 6.18.57, 6.18.61, 6.18.63. Tried on Arch `linux-lts` 6.18.63 in a VM: the md bitmap runs, a crash
  resyncs the dirty chunk only.

## 1.1 — 2026-11-14

**Base.** The patch and the series now apply to upstream mdadm `5542bf40` (mdadm-4.6-112, 12 November 2026) instead
of `cd27b828`. The AMD handler did not change for it: the upstream changes since (`sysfs_read()`, `load_sys()`
return codes, llbitmap in `--detail`/`--examine`, the udev "change" event after a spare is taken) touch nothing it
relies on.

**New.**
- `mdadm --create`, for any metadata, recognises XFS, btrfs, a LUKS volume and an LVM physical volume on a device
  and asks before going on, as it already did for ext2/3/4 and ReiserFS (patch 15 of `mdadm/series/`).
- `--add` to an AMD container refuses a disk that holds one of these too; `--force` wipes it.

**Packaging.**
- `md-bitmap-ext-dkms` covers Linux 7.3.0 to 7.3.4 (was 7.3.1 to 7.3.3). It carries `drivers/md` of 7.3.1 and of
  7.3.4 and builds from the one of the target kernel; a kernel of any other release keeps its own `md_mod`.
  `packaging/dkms/md-bases.sh` tells which stable releases share these files. The DKMS module version is now the
  package version; upgrading the package from 1.0 replaces the module.

**Tests.** Stage 40 (the file systems and volumes above at `--create` and `--add`): 545 checks in 53 stages.

**Known issues.**
- After Linux crashed while writing to a RAID1, RAID10 or RAID5, the Windows driver 9.5.0 clears the AMD
  write-intent bitmap without checking the volume, and 9.3.3 checks mirrors but not RAID5 parity. Start Linux
  first after such a crash, or run `repair` on the volume from Linux
  ([usage.md](docs/usage.md#working-with-the-bios-and-windows)).
- A rebuild started by the Windows driver 9.5.0 and finished by `mdmon` leaves a flag of that driver set on the
  volume (bit `0x20000000` of the volume flags). Data and state are not affected; the driver takes the volume as
  Normal.
- The md bitmap needs the `kernel/` fix on 6.18 and later; a DKMS module is provided only for 7.3.0 to 7.3.4.

**Checked for this release** ([docs/testing.md](docs/testing.md)): the test suite, 545 of 545, on a VM with the
emulated AMD controllers; the upstream test suite as on upstream alone (67 pass, 1 skipped); each patch of the
series builds with gcc and clang without new warnings; the Arch packages on the test machine with kernel 7.3.4
(RAID1 volumes run with the md bitmap); the Windows driver 9.5.0-00201 in a VM.

## 1.0 — 2026-11-13

First release: assembly, `mdmon` and creation of AMD RAIDXpert2 (RAIDCore) Volume, RAID0, RAID1, RAID10, RAID5 and
RAIDABLE volumes; rebuilds onto dedicated and global spares and returning disks; the RAIDABLE → RAID1 migration;
the md write-intent bitmap; booting from a volume (mkinitcpio, initramfs-tools, dracut); upstream mdadm `cd27b828`.
