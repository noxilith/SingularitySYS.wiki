# Installing

Installing copies the live system onto two partitions you make. **It erases those partitions.** Back up first, and
install on a machine or disk you can afford to lose while the distribution is this young.

## What you need

- A USB stick (the ISO is about 600 MB).
- A computer that boots **UEFI** or **BIOS**. UEFI is needed for [Secure Boot](Secure-Boot).
- A network connection, wired or Wi-Fi, for the first `forge apply` after installing.

## 1. Get the ISO

Download these four files from the newest release on the
[releases page](https://github.com/noxilith/SingularitySYS/releases) (alpha builds are marked "Pre-release"):

| File | What it is |
|---|---|
| `singularity-live.iso` | The live and install image (about 525 MB). |
| `singularity-live.iso.sig` | Its signature. |
| `SHA256SUMS` | Its checksum. |
| `singularity-release.pub` | The public key the signature is made with. |

Or build the ISO yourself: see [Building from source](Building-from-source).

## Check what you downloaded

Every ISO is published with its SHA-256 checksum (`SHA256SUMS`) and a signature (`singularity-live.iso.sig`) made with the
project's release key. The public key is `distro/keys/singularity-release.pub` in the repository:

```toml
version = 1
public_key = "ab147f6ff8ce0d608925b46dd819b7c5932e176dbc20b1239878dad193ce074e"
```

Its **key id** (the SHA-256 of that public key) is:

```
a0178076c79b3c1643e633264beab76ecd753eb8d6582621d8e855b09126dbe3
```

Check the checksum anywhere:

```bash
sha256sum -c SHA256SUMS
```

Check the signature with `forge` (on any SingularitySYS machine the release key is already trusted, so
`forge key verify singularity-live.iso` is enough; elsewhere give it the public key file):

```bash
forge key verify singularity-live.iso --pub singularity-release.pub
```

`good signature on ... by key a0178076...` means the file is exactly what the project signed. A signature belongs to one
exact file: a different or damaged ISO fails.

## 2. Write it to the USB stick

On another Linux machine (replace `/dev/sdX` with the **stick**, not a disk you care about; check with `lsblk`):

```bash
sudo dd if=singularity-live.iso of=/dev/sdX bs=4M status=progress conv=fsync
```

## 3. Boot it

Boot from the stick (usually F8, F11, F12 or Esc at power-on). The Limine menu appears; the first entry starts the system.
The live system copies itself into RAM and runs from there, so you can remove the stick afterwards. Log in as `root`,
password `root`.

## 4. Make two partitions

Use `cfdisk` on the disk you are installing to (for example `/dev/nvme0n1` or `/dev/sda`):

| Partition | Size | Type |
|---|---|---|
| Boot | about 512 MB | EFI System (for UEFI) or any small partition (for BIOS) |
| Root | the rest | Linux filesystem |

Write the table and note the two device names (for example `/dev/sda1` and `/dev/sda2`).

## 5. Install

```bash
forge strap /dev/sda2 /dev/sda1
```

The **root partition comes first, then the boot partition**. forge works out by itself whether the machine started in UEFI
or BIOS mode (`--uefi` and `--bios` force it). It will ask you to create your user and set passwords. It then:

1. formats the boot partition as FAT32 and the root as btrfs, with the subvolumes `@`, `@snapshots`, `@home`, `@store`;
2. copies the system over;
3. writes `/etc/fstab` and a starter `/etc/forge/system.toml`;
4. installs the Limine boot loader and writes its menu;
5. creates your user (in the `wheel` group, which may use `sudo`).

Useful options: `--hostname NAME`, `--yes` (do not ask for confirmation), `--no-users` (skip the account questions; root
keeps the password `root`), `--dry-run` (show the plan only).

## 6. Reboot

Remove the stick and reboot. Continue with [First steps](First-steps).

## Install onto a USB or flash drive (a system you carry)

To run SingularitySYS from a drive that you can plug into any computer, boot the live ISO and let forge do the partitioning:

```sh
cat /proc/partitions                 # find the drive's name, e.g. sdb (the stick you booted from is in memory by now)
forge strap --usb /dev/sdb
```

It erases the whole drive (it asks you to type the drive name first, and refuses a drive that is not on the USB bus or
removable unless you add `--allow-internal`), makes a GPT with a BIOS boot partition, a 512 MiB EFI partition and the
rest as btrfs, and installs Limine for **both** UEFI and BIOS computers. There is no entry in the computer's firmware
(the drive is not tied to the machine you installed it from): choose the drive in the boot menu (often F12, F8 or Esc).

Made for flash: the system is compressed (zstd) and written out less often, the kernel waits for the drive to show up,
and the installed system updates like any other (`forge upgrade` keeps both boot loaders current on the drive).
A system on a stick is slower than on an internal SSD, and a cheap stick wears out: use a good USB 3 drive or a
portable SSD.
