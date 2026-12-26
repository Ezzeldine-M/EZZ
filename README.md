# Ezzeldine-kernel

Linux 4.19 kernel for the Samsung Galaxy A23 4G (SM-A235F), maintained by Ezzeldine.

## What is in here

- Kernel tree: Linux 4.19.157, arm64, for the A235F (Galaxy A23 4G)
- Build: `.github/workflows/build-bisect.yml`, started from the Actions tab with "Run workflow". It builds the kernel, patches it with KernelPatch (kptools), and produces a plain boot image, a patched boot image, and a flashable zip of each.

## Licence

GPL-2.0, see `COPYING`. This tree comes from Samsung's published kernel source for the device, and every upstream copyright notice and attribution is kept exactly as it is.
