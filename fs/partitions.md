# Partitions and the Partition Table

How one disk is divided into partitions, the two formats of the table that says where they are (MBR and GPT), how the kernel uses it, and which partitions the boot needs. The example is the machine of [README.md](README.md); this page uses disks A and B, which do not use LVM.

## 1. What a partition is

A disk is one long row of sectors. To use one disk for several things, such as the boot loader's files and the root file system, the row is divided into **partitions**: ranges of consecutive sectors, each used for one thing. The **partition table** is the list of those ranges, written at a known place at the start of the disk, like a table of contents at the front of a book. It says, for example, "partition 1 is sectors 227328 to 16777182".

- **Nothing else marks a partition.** Its sectors are ordinary sectors. A partition is only an **entry** in the table: one row of the list, a record of fixed size that says where the partition starts, where it ends or how long it is, and what type it is. The entry holds none of the partition's data; the data is in the partition's own sectors.
- **A disk can have several partitions**, as disk A has three: up to 4 with MBR (more with an extended partition) and 128 by default with GPT.
- **A partition stays inside one disk.** Each disk has its own table, and its entries can only name sectors of that disk, so no partition can reach across two disks, and a file system in a partition cannot be larger than one disk. A machine, on the other hand, can have any number of disks: several drives, and on NVMe several namespaces per drive ([disk.md](disk.md), section 2), each a block device with its own table. To use the space of several disks as one block device, LVM or software RAID is put on them instead ([lvm.md](lvm.md)).
  - "Disk" here means the block device the table is written on. If that block device is itself made of several drives, its partitions are too: a hardware RAID controller presents several drives as one disk, and a software RAID device such as `md0` can have its own partitions (`md0p1`).
- **A disk does not need a table.** A file system or an LVM physical volume can use the whole disk, as disks C and D do in [lvm.md](lvm.md). A table is needed where something must find its piece of the disk by itself, most of all the firmware at boot (section 5).
- **There are two formats**, MBR (section 2) and GPT (section 3). Both are data on the disk, read by the firmware at boot and by the kernel (section 4).
- `lsblk -f` shows the disks and their partitions as a tree, with what each holds:
  ```
  $ lsblk -f
  NAME          FSTYPE   UUID        MOUNTPOINTS
  nvme0n1
  ├─nvme0n1p1   xfs      7d3e…       /
  ├─nvme0n1p14
  └─nvme0n1p15  vfat     7A1C-3F02   /boot/efi
  nvme1n1
  └─nvme1n1p1   xfs      51ab…       /data
  ```
- `fdisk -l` and `lsblk -o NAME,PTTYPE,PARTTYPENAME` show which format a disk has (`dos` or `gpt`) and the type of each partition; `fdisk`, `gdisk` and `parted` change the table.

## 2. MBR

![The MBR on an 8 GiB disk with one partition. Sector 0 is the MBR, sectors 1 to 2047 the MBR gap, where GRUB's core.img is when the machine boots with a BIOS, and partition 1 runs from sector 2048 to the end. Sector 0, byte by byte: a jump in bytes 0 to 2, the BPB area in 3 to 89, not used, GRUB's data in 90 to 101 with kernel_sector, the sector number of core.img, GRUB's code in 102 to 439, together GRUB's boot.img of 440 bytes; the disk ID in 440 to 445, which ends the 446 bytes before the table; the table of four 16-byte entries in 446 to 509; and the signature 55 AA in 510 and 511. Entry 1, enlarged: the boot flag, the start in the old CHS format, the type 0x83 (Linux), the end in CHS, the first sector 2048 and the number of sectors 16775168, which point to partition 1](img/mbr.svg)
MBR (Master Boot Record, also called the DOS or msdos table) comes from the IBM PC and its BIOS. Everything is in sector 0, the first 512 bytes of the disk, which holds both the table and the code that a BIOS runs:

- **Bytes 0 to 439: the boot code.** On a disk that boots with GRUB and a BIOS, it is GRUB's `boot.img`, whose parts are at fixed offsets ([include/grub/i386/pc/boot.h](https://gitlab.freedesktop.org/gnu-grub/grub/-/blob/master/include/grub/i386/pc/boot.h), [grub-core/boot/i386/pc/boot.S](https://gitlab.freedesktop.org/gnu-grub/grub/-/blob/master/grub-core/boot/i386/pc/boot.S)):
  - bytes 0 to 2: a jump over the next area
  - bytes 3 to 89: the BPB area, room for the description that a FAT file system keeps there on a floppy or a partition; on a disk it is not used, and `grub-install` leaves what was there
  - bytes 90 to 101: GRUB's data, above all `kernel_sector` in bytes 92 to 99, the sector number of the next piece, `core.img`, and the BIOS number of the boot drive in byte 100
  - bytes 102 to 439: GRUB's code, which loads `core.img` and jumps to it (section 5)
- **Bytes 440 to 445: the disk ID**, 4 bytes of disk signature (440 to 443) and 2 bytes after it (444 and 445). Windows uses it, and Linux shows it as the disk's PTUUID on MBR disks. When `grub-install` writes `boot.img`, it copies this part, the table and the signature from the disk into the new sector, so they stay as they were ([util/setup.c](https://gitlab.freedesktop.org/gnu-grub/grub/-/blob/master/util/setup.c)). The 446 bytes before the table are therefore the 440 bytes of code and this ID.
- **Bytes 446 to 509: the table**, 4 entries of 16 bytes: entry 1 in bytes 446 to 461, entry 2 in 462 to 477, entry 3 in 478 to 493 and entry 4 in 494 to 509. Within an entry, byte 0 is a boot flag, byte 4 the type (`0x83` for Linux data, `0x8e` for LVM), bytes 8 to 11 the first sector and bytes 12 to 15 the number of sectors (`struct msdos_partition` in [include/linux/msdos_partition.h](https://github.com/torvalds/linux/blob/master/include/linux/msdos_partition.h)). Bytes 1 to 3 and 5 to 7 hold the start and the end in CHS form, cylinder, head and sector, an addressing scheme of old hard disks that is no longer used.
- **Bytes 510 and 511: the signature** `0x55 0xAA`, which says that the sector is a valid MBR.
- **The MBR gap**: the sectors between the MBR and the first partition, 1 to 2047 here, belong to no partition. A BIOS boot uses them for GRUB's `core.img` (section 5).
- The numbers are 32 bits, so an MBR cannot describe more than 2 TiB with 512-byte sectors, and more than four partitions need an extended partition that holds further tables.

## 3. GPT

![GPT on disk A, 8 GiB, with sectors of 512 bytes. The disk: sector 0, the protective MBR; sector 1, the header; sectors 2 to 33, the entries; unused space; p14 (BIOS boot, 4 MiB) from 1 MiB; p15 (the ESP, 106 MiB) from 5 MiB; p1 (nvme0n1p1, the root file system, 7.9 GiB) from 111 MiB; and the backup entries and header at the end. GRUB is in four places: boot.img in sector 0 and core.img in p14 for a BIOS, grubx64.efi in p15 for UEFI, and /boot/grub/ on p1 for both. Sectors 0 to 33 are then drawn one below the other, each with its bytes. Sector 0, bytes 0 to 511 of the disk: GRUB's boot.img in 0 to 439, the disk ID in 440 to 445, entry 1 of type 0xEE in 446 to 461, which covers the rest of the disk, entries 2 to 4 empty, and 55 AA in 510 and 511. Sector 1, bytes 512 to 1023: the signature "EFI PART" in 0 to 7, the version, size and CRC32 in 8 to 23, this and the backup header's sectors in 24 to 39, the usable sectors in 40 to 55, the disk GUID in 56 to 71, where the entries are and their number and size in 72 to 87, their CRC32 in 88 to 91, and zeros. Sectors 2 to 33, bytes 1024 to 17407: entry 1 in 0 to 127, entries 2 to 13 empty, entry 14 (BIOS boot) in 1664 to 1791, entry 15 (EFI System) in 1792 to 1919, entries 16 to 128 empty. Entry 1, enlarged: the type GUID (Linux file system) in bytes 0 to 15, the unique GUID 9c1f… (the PARTUUID) in 16 to 31, the first sector 227328 (111 MiB) in 32 to 39, the last sector 16777182 in 40 to 47, the attributes in 48 to 55 and the name "root" (the PARTLABEL) in 56 to 127; it points to p1](img/gpt.svg)
GPT (GUID Partition Table) is part of the UEFI specification and is the usual format today, also on many machines that boot with a BIOS.

- **Sector 0 still holds an MBR, the protective MBR**, laid out as in section 2. Its table has one entry of type `0xEE` that covers the whole disk, so that tools that know only MBR see the disk as used and leave it alone. Its first 440 bytes can still hold the boot code for a BIOS.
- **Sector 1 holds the header**, bytes 512 to 1023 of the disk (`gpt_header` in [block/partitions/efi.h](https://github.com/torvalds/linux/blob/master/block/partitions/efi.h)). Within the sector: bytes 0 to 7 the signature `EFI PART`; 16 to 19 the header's CRC32; 24 to 31 its own sector and 32 to 39 that of the backup header; 40 to 47 and 48 to 55 the first and last sector partitions may use (34 and 16777182 here); 56 to 71 the disk's GUID; 72 to 79 the sector where the entries start; 80 to 83 how many entries there are and 84 to 87 how large each is; and 88 to 91 the CRC32 of the entries. Bytes 92 to 511 are zero.
- **Sectors 2 to 33 hold the entries**, bytes 1024 to 17407 of the disk: normally 128 of 128 bytes (`gpt_entry`), so entry 1 is bytes 0 to 127 of the list, entry 14 bytes 1664 to 1791 and entry 15 bytes 1792 to 1919. Within an entry: bytes 0 to 15 the partition's **type GUID** (what it is for: a Linux file system, an ESP, BIOS boot, LVM, swap), 16 to 31 its **unique GUID**, 32 to 39 and 40 to 47 its first and last sector as 64-bit numbers, 48 to 55 attribute flags, and 56 to 127 a **name** of up to 36 UTF-16 characters. An empty entry is all zeros.
- **The last 33 sectors hold a copy**: the entries in sectors 16777183 to 16777214 and the header in sector 16777215, the last one, so a damaged table can be repaired from the other copy.
- **The partition number is the entry's place in the list**, not the order on the disk. On disk A, p14 and p15 come first, but they are entries 14 and 15; the root file system is in entry 1, so it is `nvme0n1p1`.
- **The unique GUID and the name** are what udev shows as the PARTUUID and the PARTLABEL ([mounting.md](mounting.md), section 2).
- **Partitions are usually aligned** to 1 MiB (sector 2048 with 512-byte sectors), so that they start on a boundary of the disk's physical blocks and of any RAID or flash erase unit below them. That is why sectors 34 to 2047 are unused.

## 4. How the kernel uses the table

- **It reads the table** when the disk is added: `blk_add_partitions()` in [block/partitions/core.c](https://github.com/torvalds/linux/blob/master/block/partitions/core.c) tries each format in turn, `efi_partition()` in [block/partitions/efi.c](https://github.com/torvalds/linux/blob/master/block/partitions/efi.c) first and then the MBR in [block/partitions/msdos.c](https://github.com/torvalds/linux/blob/master/block/partitions/msdos.c). On a GPT disk, the MBR code sees the protective MBR's type `0xEE` and skips the disk.
- **It makes each partition a block device** that remembers its first sector (`bd_start_sect` in `struct block_device`): entry 1 of `nvme0n1`'s table becomes `nvme0n1p1`. Each read or write to the partition gets that number added before it goes to the disk (`blk_partition_remap()` in [block/blk-core.c](https://github.com/torvalds/linux/blob/master/block/blk-core.c)), so sector 0 of `nvme0n1p1` is sector 227328 of `nvme0n1`.
- **It does not read the table again by itself.** A change to the table of a disk in use reaches the kernel when it is told, with `partprobe` or `partx`, or at the next boot.
- It understands both formats whatever the firmware is, so disks that are not used to boot can have either.

## 5. Partitions and the boot

The boot is where the partition table matters most, because the firmware must find the boot loader on the disk before any operating system runs ([boot/README.md](../boot/README.md)). The firmware, a BIOS or UEFI, is a program in a flash chip on the motherboard that the CPU runs at power-on; the partition table, MBR or GPT, is data at the start of the disk. Either firmware can work with either table, but each looks for different things:
| Firmware and table | What the firmware does | Where the rest of GRUB is |
| ------------------ | ----------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------- |
| BIOS, MBR | runs the code in sector 0 (`boot.img`) | `core.img` in the MBR gap; modules and `grub.cfg` in `/boot/grub/` |
| BIOS, GPT | the same, from the protective MBR | `core.img` in the BIOS boot partition; modules and `grub.cfg` in `/boot/grub/` |
| UEFI, GPT | reads the GPT, finds the ESP, reads its FAT file system and runs a file in it | `\EFI\<distribution>\grubx64.efi` in the ESP, usually started by `shimx64.efi`; `/boot/grub/` |

- **A BIOS knows nothing about partitions or files.** It reads sector 0 and runs its 440 bytes of code, GRUB's `boot.img`, which is just enough to read one more piece of GRUB, `core.img`, from the sector named in `kernel_sector` with the BIOS's disk service, and jump to it. `core.img` understands partitions and file systems and reads the rest from `/boot/grub/`.
  - With MBR, `core.img` is in the MBR gap; the GRUB manual asks for a gap of at least 1000 KiB ([BIOS installation](https://www.gnu.org/software/grub/manual/grub/html_node/BIOS-installation.html)).
  - GPT uses part of that gap for itself, so a BIOS with a GPT disk needs a **BIOS boot partition**: a partition of type `21686148-6449-6E6F-744E-656564454649` (BIOS boot) with no file system, of at least 31 KiB and usually 1 MiB or a few, into which `grub-install` writes `core.img` directly.
- **UEFI reads the GPT itself.** It looks for the **EFI system partition** (ESP), type `C12A7328-F81F-11D2-BA4B-00A0C93EC93B` (EFI System), with a FAT file system, and loads the boot loader named in its boot entry from a file in it. Linux mounts the ESP on `/boot/efi`. The code in sector 0 and the BIOS boot partition are not used. The type names are those of util-linux ([include/pt-gpt-partnames.h](https://github.com/util-linux/util-linux/blob/master/include/pt-gpt-partnames.h)); in `gdisk` the same types are `EF02` and `EF00`.
- **A disk image that must boot both ways has both**, as disk A does, so its GRUB is in four places: `boot.img` in sector 0 and `core.img` in p14 for a BIOS, `grubx64.efi` in p15 for UEFI, and the modules and `grub.cfg` in `/boot/grub/` on p1 for both. Disk A's layout is that of Ubuntu's cloud images for x86, which put a 4 MiB BIOS boot partition as p14 and a 106 MiB ESP as p15 at the start of the disk, and the root file system as p1 after them ([livecd-rootfs, disk-image-uefi.binary](https://git.launchpad.net/livecd-rootfs/tree/live-build/ubuntu-cpc/hooks.d/base/disk-image-uefi.binary); recent builds also add a `/boot` partition as p13). Other systems number and order them differently; an installer on a physical machine usually makes the ESP p1, `/boot` p2 and root p3.
- After GRUB runs, the firmware's part is over; the kernel reads the tables itself (section 4).
  For example, on AWS: an EC2 instance starts with legacy BIOS or with UEFI, depending on the instance type and on the AMI's boot mode setting ([Boot modes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ami-boot.html)). An AMI that can start either way, with the boot mode `uefi-preferred`, needs both a BIOS boot partition and an ESP, as disk A has.

## Where it is in the source

| What                                 | Where                                                                                                                                                                                                                                                                                                                                     |
| ------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| reading the table, adding partitions | [block/partitions/core.c](https://github.com/torvalds/linux/blob/master/block/partitions/core.c)                                                                                                                                                                                                                                          |
| GPT                                  | [block/partitions/efi.c](https://github.com/torvalds/linux/blob/master/block/partitions/efi.c), [block/partitions/efi.h](https://github.com/torvalds/linux/blob/master/block/partitions/efi.h)                                                                                                                                            |
| MBR                                  | [block/partitions/msdos.c](https://github.com/torvalds/linux/blob/master/block/partitions/msdos.c), [include/linux/msdos_partition.h](https://github.com/torvalds/linux/blob/master/include/linux/msdos_partition.h)                                                                                                                      |
| adding the start sector to each I/O  | `blk_partition_remap()` in [block/blk-core.c](https://github.com/torvalds/linux/blob/master/block/blk-core.c)                                                                                                                                                                                                                             |
| GRUB's `boot.img`                    | [include/grub/i386/pc/boot.h](https://gitlab.freedesktop.org/gnu-grub/grub/-/blob/master/include/grub/i386/pc/boot.h), [grub-core/boot/i386/pc/boot.S](https://gitlab.freedesktop.org/gnu-grub/grub/-/blob/master/grub-core/boot/i386/pc/boot.S), [util/setup.c](https://gitlab.freedesktop.org/gnu-grub/grub/-/blob/master/util/setup.c) |

## References

- UEFI Forum, [UEFI Specification](https://uefi.org/specifications), chapter "GUID Partition Table (GPT) Disk Layout"
- GNU GRUB, [BIOS installation](https://www.gnu.org/software/grub/manual/grub/html_node/BIOS-installation.html)
- util-linux, [include/pt-gpt-partnames.h](https://github.com/util-linux/util-linux/blob/master/include/pt-gpt-partnames.h)
- [fdisk(8)](https://man7.org/linux/man-pages/man8/fdisk.8.html), [partx(8)](https://man7.org/linux/man-pages/man8/partx.8.html)
- AWS, [Boot modes](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ami-boot.html)

---

← [disk.md](disk.md) | → [lvm.md](lvm.md) | [README.md](README.md) | [qa.md](qa.md)
