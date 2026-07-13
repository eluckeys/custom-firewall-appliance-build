# Custom pfSense Installer Remastering

A case study in building a fully automated, rebrandable bootable installer
image for pfSense (FreeBSD-based firewall OS), so that a themed firewall
appliance can be deployed to end-user hardware with a single install —
no manual post-install configuration required.

> **Note:** This was built as part of a client engagement. Client-specific
> branding, configuration, and the final ISO are not included here — this
> repo documents the technical approach and the problems solved along the way.

---

## Goal

Take the stock pfSense Community Edition installer and produce a new,
still-genuinely-bootable ISO that:

- Runs the standard pfSense installer wizard (partitioning, disk selection —
  unchanged)
- Ships with a custom WebGUI theme (CSS, logo, favicon, footer) already baked in
- Ships with a default configuration (hostname, theme preference) preloaded
- Requires **zero manual steps** after install completes

This is different from simply cloning a pre-configured VM disk — the
requirement was a true installer that works on arbitrary target hardware/VMs,
not a disk image tied to one machine.

---

## Approach

### 1. Extracting the installer

pfSense ships as a hybrid BIOS/UEFI-bootable ISO. The actual WebGUI files
(PHP, CSS, images) live inside a compressed archive (`base.txz`) that the
installer extracts onto the target disk during setup — so branding has to be
injected into that archive, not the top-level ISO filesystem.

```bash
mount -o loop pfSense-CE-*.iso /mnt/pfsense-mount
cp -a /mnt/pfsense-mount/. ./pfsense-remaster/
```

### 2. Compression format mismatch

`base.txz` looked like a standard `xz`-compressed tarball based on its
extension, but decompression failed:

```
xz: (stdin): File format not recognized
```

`file` revealed the archive was actually **Zstandard**-compressed — newer
pfSense releases changed compression format but kept the legacy `.txz`
extension. Fixed by extracting/repacking with `tar --zstd` instead of
assuming `xz`.

### 3. Injecting the custom theme

With the base archive extracted, custom CSS/logo/favicon files were copied
into the correct WebGUI paths (`usr/local/www/css/`, etc.), and `head.inc` /
`foot.inc` were replaced with versions referencing the new theme.

### 4. Filesystem permission corruption (root cause of a hard-to-diagnose boot failure)

After repacking and installing, the resulting system threw PHP fatal errors
(`Call to undefined function ...`) and flagged core config files as
world-writable — a red flag for a broken install.

Root cause: the working directory used to extract/repack `base.txz` was on
an **NTFS-formatted** drive. NTFS has no concept of POSIX ownership,
permission bits, or symlinks — so every file in the FreeBSD base system got
flattened to `777`/root on extraction, silently corrupting the security
model the OS depends on.

**Fix:** created a loopback ext4 filesystem image on top of the NTFS drive,
mounted it, and did all extraction/repackaging *inside* that ext4 volume so
Unix permissions round-tripped correctly:

```bash
dd if=/dev/zero of=ext4-workspace.img bs=1M count=2500
mkfs.ext4 ext4-workspace.img
mount -o loop ext4-workspace.img ./ext4-mount
# all tar extraction / repacking happens under ext4-mount from here on
```

### 5. Checksum validation failure

After repacking `base.txz` with the new contents, the installer refused to
proceed:

```
The checksum for base.txz does not match. It may have become corrupted...
```

pfSense validates `base.txz` against a `MANIFEST` file containing its SHA-256
hash and byte size. Recomputed both after each repack and patched the
manifest:

```bash
sha256sum base.txz
stat -c%s base.txz
sed -i "s|<old-hash>\t<old-size>|<new-hash>\t<new-size>|" MANIFEST
```

### 6. Rebuilding a bootable hybrid ISO

pfSense's ISO uses El Torito boot with **two** boot catalog entries — a BIOS
boot image and a separate embedded UEFI FAT image — not a simple bootloader
file. Used `xorriso -report_el_torito` against the original ISO to recover
the exact boot image layout, extracted the embedded UEFI image, and rebuilt
the ISO referencing both:

```bash
xorriso -indev original.iso -report_el_torito plain
dd if=original.iso of=efiboot.img bs=2048 skip=<LBA> count=<blocks>

xorriso -as mkisofs \
  -R -J -no-emul-boot -boot-load-size 4 -boot-info-table \
  -b boot/cdboot -eltorito-alt-boot \
  -e --interval:appended_partition_2:all:: -no-emul-boot \
  -append_partition 2 0xef efiboot.img \
  -o custom.iso .
```

### 7. Preloading default configuration

To avoid the freshly installed system defaulting to generic hostname/theme
settings, a default `config.xml` was placed at the path pfSense's `/conf`
symlink resolves to on a live system (`/cf/conf/config.xml`) inside the
repacked base archive — so first boot comes up already configured, no
WebGUI-side setup needed for those settings.

### 8. Validation

Every change was validated end-to-end by booting the rebuilt ISO in a fresh
KVM/libvirt VM (not just re-using an already-installed disk), running the
full pfSense installer, and confirming:

- Installer completes without errors
- First boot succeeds with no PHP fatals
- WebGUI comes up fully themed with no manual steps

---

## Skills demonstrated

- FreeBSD/pfSense internals (base system layout, `/cf/conf` symlink behavior,
  installer manifest validation)
- Low-level ISO 9660 / El Torito hybrid boot structure (`xorriso`)
- Filesystem semantics debugging (NTFS vs POSIX permissions) via first-principles
  root-causing of a corrupted, hard-to-diagnose boot failure
- KVM/libvirt (`virt-install`, disk bus/firmware troubleshooting) for
  reproducible end-to-end validation
- General debugging discipline: isolating variables, re-testing on a clean
  VM each iteration rather than trusting an already-modified system
