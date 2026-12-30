# SmechOS netinst (FPE) with our own TUI installer: design draft

Status: DRAFT 2026-12-16. Nothing built yet. Items marked (verify) were inferred from the package index and must be checked.
The live ISO stays as it is. This is an additional, small ISO.

## Goal
A small ISO (target about 150-300 MB) that boots, gets network, runs a text-mode installer (TUI) of our own, and installs
SmechOS by pulling `.spkg` packages from https://pkg.smech.xyz with `spk` into the target disk.

## What already exists (from pkg.smech.xyz, 434 packages, dated 2026-12-06)
- Boot/base: `kernel` (37 MB), `live-initramfs`, `grub`, `systemd`, `systemd-runtime-libs`, `glibc-runtime`, `base-libs`, `bash`, `ncurses`, `smechos-base-files` (105 MB)
- Disk and net tools: `parted`, `e2fsprogs`, `curl`, `iwd`, `networkmanager`
- Desktop: `kde-plasma-desktop-stack`, `plasma-desktop`, `plasma-login-manager`, `plasma-workspace`, `sudo`, `spk`
- Large optional: `firmware` (680 MB), `plasma-workspace-wallpapers` (301 MB), `firefox` (87 MB), `rust` (100 MB)
- spk (Rust, public) can install into a target root with libsolv dependency resolution: `spk install <pkg> ...`

## Gaps found by name (verify; they may be bundled in other packages)
- No `dosfstools` (mkfs.vfat) for the EFI partition
- No `efibootmgr`, no `shadow` (useradd/chpasswd), no `tzdata`, no `kbd`, no `dialog`
- No installed-system initramfs generator seen (`live-initramfs` is for the live image) (verify)
- No index file at /index.json (spk reads the repo index its own way; check src/main.rs)

## Architecture
1. **ISO layout:** GRUB (UEFI first, BIOS if needed) + `kernel` + a small initramfs holding a minimal userland
   (bash, coreutils, parted, e2fsprogs, dosfstools, iwd or networkmanager, curl, spk) and the installer binary.
2. **No Calamares.** Our TUI is a single Rust binary (same language as spk), text UI (ratatui or similar mature crate).
3. **Installer flow:** welcome -> network (Ethernet or Wi-Fi) -> pick disk -> layout (EFI + root ext4, optional swap)
   -> summary and explicit "ERASE disk X" confirmation -> partition/format -> mount at /mnt
   -> `spk --root /mnt install <package set>` -> fstab, hostname, locale, timezone, user and password
   -> install GRUB, build initramfs -> enable services (NetworkManager, plasma-login-manager) -> finish and reboot.
4. **Package sets:** `minimal` (base + kernel + grub + systemd + networking), `desktop` (adds kde-plasma-desktop-stack),
   `firmware` as an optional extra because it is 680 MB.
5. **Verification:** spk checks what it downloads. The FPE release itself is unsigned (a signed manifest is planned), so say so in the docs.

## Safety rules for the installer
- Never touch a disk without a typed confirmation that names the disk.
- A `--dry-run` mode prints every command and changes nothing.
- All testing is done in a VM with a throwaway virtual disk.
- Passwords are typed into the installer and set with chpasswd or equivalent. They are never logged or stored in the ISO.

## Milestones
- M0: package-set list; find where spk takes its target root and how it reads the index; decide the missing packages.
- M1: minimal boot ISO that boots in a UEFI VM to a shell with working network and `spk`.
- M2: TUI skeleton: screens, disk listing, dry-run only.
- M3: real install into a VM disk with `spk` and a bootable result (minimal set).
- M4: users, locale, timezone, bootloader, services; desktop set.
- M5: polish, docs, publish as an additional ISO next to the live ISO (hash published).

## Decisions needed from Smech
1. TUI language and crates: Rust with a mature TUI crate (recommended, matches spk) or shell with a dialog tool.
2. Boot firmware target: UEFI only to start, or UEFI and BIOS.
3. License of the installer: MIT, GPL-3.0-or-later or other.
4. Where it lives: a new repo under Smech-Labs (name?).
5. Add the missing packages (dosfstools, efibootmgr, shadow, tzdata, kbd) to pkg.smech.xyz, or bundle them in the ISO.
