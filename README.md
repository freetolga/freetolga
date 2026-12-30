## Hi there, I am Tolga 👋

I'm an Electrical & Electronics Engineering student who enjoys diving deep into Electronics, Linux, and Embedded Software.

**Currently exploring:**
- **Embedded & Systems:** FreeRTOS, ARM & RISC-V microcontrollers, bare-metal bring-up, custom Linux distributions, and modern C alternatives (and their trade-offs)
- **Hardware & Electronics:** PCB design, power electronics, and audio amplifiers

![C](https://img.shields.io/badge/C-00599C?style=flat&logo=c&logoColor=white)
![C++](https://img.shields.io/badge/C++-00599C?style=flat&logo=cplusplus&logoColor=white)
![Lua](https://img.shields.io/badge/Lua-2C2D72?style=flat&logo=lua&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=flat&logo=linux&logoColor=black)
![Gentoo](https://img.shields.io/badge/Gentoo-54487A?style=flat&logo=gentoo&logoColor=white)
![Alpine Linux](https://img.shields.io/badge/Alpine%20Linux-0D597F?style=flat&logo=alpinelinux&logoColor=white)
![OpenRC](https://img.shields.io/badge/OpenRC-333333?style=flat&logo=openrc&logoColor=white)
![STM32](https://img.shields.io/badge/STM32-03234B?style=flat&logo=stmicroelectronics&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?style=flat&logo=cmake&logoColor=white)

---

## Featured Projects

### [KittyLinux](https://codeberg.org/kittylinux)
An independent, snapshot-based **slowroll Linux distribution** targeting x86 systems for daily use and embedded systems R&D.
- Built around a **forked `abuild` and `apk-tools` toolchain** with a **glibc** userland instead of musl.
- Isolated, rootless build workflow producing both `.apk` packages and later SquashFS layers.
- Custom `linux-cachyos-lts` kernel configuration paired with a static BusyBox initramfs (`kittyinitrd.sh`).
- Hardened system design with `OpenRC` and `eudev`, focusing on clean, maintainable internals, minimal attack surface, and reproducible builds.
- **Main philosophy:** Easy to use, easy to maintain.

### BlueOS (Bare-Metal Custom OS)
A custom operating system experiment targeting the original **Spreadtrum SoC** inside a Samsung B310E feature phone.
- Focused on native hardware bring-up and driving the original display directly rather than relying on external dev boards.
- Dreaming of evolving it into a broader ecosystem (**CupriteOS** — 2.x rewrite of BlueOS / **Azurite** — a systems programming language idea with DSP & deterministic reliability / **Malachite** — embedded-focused C 2D graphics library) with a REPL-based graphing calculator MVP in mind.

---

## Systems & Linux Depth

### Mobile Linux Bring-Up & Packaging
- **Gentoo on Mobile (`sweet_k6a`, now `uke`):** Booted Gentoo Linux on a Redmi Note 12 Pro 4G and planning to do the same on Xiaomi Pad 7 (using postmarketOS as a base) with a custom-packaged [SXMO](https://sxmo.org) environment. Documented on the [Gentoo Wiki](https://wiki.gentoo.org/wiki/User:Librecat/Redmi_Note_12_Pro_4G(sweet_k6a)).
- **Alpine / postmarketOS Packaging:** Hands-on experience with `abuild` / `aports` workflows and mobile Linux packaging fundamentals — [librecat/aports](https://git.disroot.org/librecat/aports) and [kittylinux/lfs-apkbuild](https://codeberg.org/kittylinux/lfs-apkbuild) *(migrating to GitHub)*.
- **Personal Gentoo Overlay & Servers:** Maintained custom hardened Gentoo profiles, local ebuild bumps, and headless Linux server setups locally.

### Former HyperbolaBSD & Toolchain Engineering
- **Userspace & Cross-Compilation:** Got `/sbin/init` running in `userspace-alpha` by statically linking core binaries via common makefiles (`bsd.prog.mk`). Enabled Linux-to-HyperbolaBSD cross-compilation, `ext2` root boot support, and a GRUB2-based boot image builder.
- **macOS Kernel Build:** Ported and debugged the kernel build workflow on macOS, documented in [librewiki](https://git.disroot.org/librecat/librewiki).
- **GCC Maintenance Experiments:** Explored rebasing an older GCC 8.5 fork onto GCC 12.5 / 16.0 (beta) and backporting C++ features from GCC 13.5 / 14.4 to 12.5.

### Little Side Projects
- **Pokémon Emerald Dynamic Battle Factory Script:** A script for dynamic Battle Factory team generation.
- **FM Demo:** Showcasing frequency modulation (FM) for a lecture project using `wxWidgets` and a `wxMathPlot` fork.
- **Gemma 4 Fine-tuning:** I tried to fine-tune `gemma4:12b` on Google Colab to see if i could get better C99 codegen out of it

---

## Find Me
- **LinkedIn** / **Kariyer.net**
- **Codeberg:** [codeberg.org/kittylinux](https://codeberg.org/kittylinux)
