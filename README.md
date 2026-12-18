# CachyOS Kernel for Surface Devices

### NOTE

If you want camera fixes for a surface 6 (tested by me) or other surface laptops coming from https://github.com/linux-surface/kernel/pull/181 use the branch `sp6-cameras`. I also use a patched version of libcamera but they don't accept AI patches so it's just a local build to fix crashes. Let me know if you want it, hopefully the fixes will make it into upstream someday.

This repository includes the files needed to build an optimized CachyOS kernel including custom patches for Microsoft Surface devices. The patches are based on the work from the linux-surface repository. The patches have been updated to ensure compatibility with CachyOS's patches.

The Microsoft Surface patches and per-version config fragment are pulled directly from the official [linux-surface/linux-surface](https://github.com/linux-surface/linux-surface) repository at build time. The git ref to check out is controlled by the `_surface_ref` variable in each `PKGBUILD`:

- `linux-cachyos-surface` builds against the pre-patched kernel tarball published by CachyOS at [CachyOS/linux/releases](https://github.com/CachyOS/linux/releases) (e.g. `cachyos-7.3.9-1.tar.gz`). This tarball is vanilla Linux with all the CachyOS base optimisations (BBR3, cachy, fixes, ntsync, t2, zstd, amd-cache-optimizer, …) pre-applied — it replaces the now-removed `0001-cachyos-base-all.patch` for kernel 6.18+. The packaging revision is selected by `_tagrel` (independent of this PKGBUILD's `pkgrel`). The linux-surface tag to check out is built from `_surface_ver` (kernel version part, defaults to `${pkgver}`) and `_surface_rel` (e.g. `1`), giving a default `_surface_ref="arch-${_surface_ver}-${_surface_rel}"`. **It's important to keep the CachyOS and linux-surface kernel versions aligned** — running a surface patch set built against a different point release can break hardware support (e.g. the touchscreen stopping working). `_surface_ver` is split out only as an escape hatch for the times the two projects publish different point releases; override it only when you've confirmed a near-version patch set still works.
- `linux-cachyos-surface-lts` deliberately stays on a real kernel.org LTS line (currently Linux 6.12.x, supported by upstream LTS through approximately December 2026). It uses the stock kernel.org tarball plus the still-present `${_major}/all/0001-cachyos-base-all.patch` meta-patch from `cachyos/kernel-patches` — that meta-patch was retired for 6.18+ but remains available for 6.12. The PKGBUILD includes a commented-out template for the pre-baked tarball switch (along the lines used by the mainline variant) for the future kernel bump past 6.12. Its `_surface_ref` defaults to `master` because upstream's `arch_lts-*` tag series stopped at 4.19. Note: upstream `CachyOS/linux-cachyos`'s own `linux-cachyos-lts` variant has redefined "lts" to mean "previous stable cachyos kernel"; this repo intentionally keeps the original kernel.org-LTS meaning so Surface owners get the longest maintenance window per major bump.

To bump the mainline kernel: pick a tag from [CachyOS/linux/releases](https://github.com/CachyOS/linux/releases) that **matches an available [linux-surface/linux-surface/tags](https://github.com/linux-surface/linux-surface/tags) kernel version**, then update `_major`/`_minor`/`_tagrel` and `_surface_rel`. With `_surface_ver` defaulting to `${pkgver}`, that's usually the only change needed. Only set `_surface_ver` explicitly if the two projects diverge on the point release for that month — and prefer waiting for them to realign, since mismatched versions can break Surface hardware (touchscreen, type cover, sensors). The patch set itself is discovered automatically from `patches/${_major}/*.patch` in the upstream repo. linux-surface only tags an `arch-` release once Arch ships its own matching kernel, which can lag the `debian-`/`fedora-` releases by days; since only the distro-neutral `patches/` and `configs/` files are used (the Arch package just symlinks to them), `_surface_ref` can point at the matching `debian-<ver>-<rel>` tag in the meantime.

_**NOTE:** The configuration files and prebuilt kernels are optimized for X86_64_v3 instruction sets, this should be fine for most Surface devices, but might not work on very old (1st or 2nd gen) devices._

## Branch `sp6-cameras`: Surface Pro 6 camera support

This branch is a personal build for the **Surface Pro 6 (model 1796)**. It adds working front (OV5693) and rear (OV8865) cameras, plus the IR camera's illuminator (OV7251), on top of the normal linux-cachyos-surface build. Only the `linux-cachyos-surface` variant is changed; `-lts` is untouched. Use `main` unless you have this hardware.

**What it adds:** `linux-cachyos-surface/sp6-cameras.diff`, applied in `prepare()` right after the linux-surface patches (it is made against them). It contains:

- The drivers from [linux-surface/kernel PR #181](https://github.com/linux-surface/kernel/pull/181) (head `f89440a2`):
  - OV8865: frame-length register fix (long exposures gave black frames), blanking reset on mode change, finer gain steps.
  - OV5693: Bayer-phase and binned-mode fixes.
  - OV7251: IR illuminator strobe.
  - Orientation quirks for the Surface Pro 4/5/6 and Book 2, so images come out upright and unmirrored.
- DMI entries for the `Surface_Pro_6_1796_Commercial` SKU, which the PR doesn't list. These cover sensor flip, ipu-bridge rotation, the IR strobe, and a 30 fps default for the rear 800x600 mode.
- Two OV8865 fixes that aren't in the PR yet:
  - HBLANK is now derived from the sensor's SCLK (144 MHz native, 72 MHz binned), so the reported line time matches the real ~26.8 µs. Without this, newer libcamera versions, which set the frame length themselves, run the rear camera at about a third of the requested frame rate.
  - Minimum vertical blanking of 20 lines in the binned modes. Below that the CIO2 loses sync.

**Updating:** merge `main` into this branch as usual. If the build stops at "Applying sp6-cameras.diff..." with rejects, linux-surface has changed one of the camera files, and the diff needs regenerating against the new surface-patched tree. Once PR #181 is merged upstream, the diff shrinks to just the Pro 6 entries and the two OV8865 fixes.

**Userspace:** the cameras work through libcamera (PipeWire's libcamera plugin for browsers and video calls). Image quality depends on libcamera's IPU3 lens-shading support (v0.8+) and per-sensor tuning files, which are not part of this repo.

## Variants

### linux-cachyos-surface

This variant is as close to the original cachyos kernel as possible, it is build using Clang LTO mode `full` with llvm for maximum performance.

### linux-cachyos-surface-lts

This variant is based on the original cachyos lts kernel, but is build with gcc for better stability and support.

## Installation Instructions

### Build from source

To build the kernel and header files from source, run the following commands within CachyOS (or any Arch derivative):

```bash
sudo pacman -S base-devel
git clone https://github.com/jonpetersathan/linux-cachyos-surface
cd linux-cachyos-surface/linux-cachyos-surface
makepkg -si --skipinteg
```

Or alternatively using docker:

```bash
docker run --name kernelbuild -v $PWD:/pkg cachyos/docker-makepkg-v3
sudo pacman -U linux-cachyos-surface-*.pkg.tar.zst
```

_**NOTE:** Per default the linux-cachyos-surface kernel is configured in LTO mode `full`, this may take a bit longer to compile and requires more ram. It can be changed by updating the following line in the PKGBUILD:_
```bash
# Clang LTO mode, only available with the "llvm" compiler - options are "none", "full" or "thin".
# ATTENTION - one of three predefined values should be selected!
# "full: uses 1 thread for Linking, slow and uses more memory, theoretically with the highest performance gains."
# "thin: uses multiple threads, faster and uses less memory, may have a lower runtime performance than Full."
# "thin-dist: Similar to thin, but uses a distributed model rather than in-process: https://discourse.llvm.org/t/rfc-distributed-thinlto-build-for-kernel/85934"
# "none: disable LTO
: "${_use_llvm_lto:=full}"
```

### Install prebuilt packages

You can also just install one of the prebuilt kernels by downloading the kernel and header files from [here](https://github.com/jonpetersathan/linux-cachyos-surface/releases) and run:

```bash
sudo pacman -U linux-cachyos-surface-*.pkg.tar.zst
```

## Acknowledgements

- Maximilian Luz: [surface-linux/surface-linux](https://github.com/linux-surface/linux-surface)
- Peter Lung: [CachyOS/linux-cachyos](https://github.com/CachyOS/linux-cachyos)
