# CutefishOS explained

CutefishOS, now called **Cutefish**, is a Linux distribution built around a desktop designed to feel familiar to Mac users. If you start Files from the Dock, for example, you can browse your home folder, open a document in Preview, and find the active app’s menus at the top of the screen. Underneath those familiar gestures is a Debian Linux system. [Project overview](https://cutefish.org/) · [Upstream GitHub organization](https://github.com/cutefishos)

**Want to try it?** Follow the [step-by-step installation guide](INSTALL.md) to verify the download, make a USB on Windows, test your hardware, and install to a dedicated disk. You can stop at the live desktop and keep your existing operating system.

## Which Cutefish am I looking at?

| If the download or screenshot says… | What it means |
| --- | --- |
| CutefishOS 0.8 beta | An earlier generation. The original desktop used Qt and KDE components. Archived images and tutorials can show different installers, including Calamares and Ubiquity. |
| CutefishOS Reborn | A separately identified collection of builds, including Debian 12 and Ubuntu-based betas. Check the image name before following instructions written for one of these builds. |
| Cutefish 1.0 nightly | The image covered here. On December 8, 2026, upstream offered testing images based on Debian 13 for amd64 and arm64. The download page keeps the newest build, so record the filename if you need to report a problem. |

[Original project description](https://www.cutefishos.com/) · [Reborn image list](https://cutefish-ubuntu.github.io/download/) · [Current upstream downloads and release status](https://download.cutefish.org/)

## What Debian supplies and what Cutefish adds

**Debian supplies the operating-system base.** The Linux kernel talks to devices such as your storage controller and network adapter. Debian’s package system keeps track of installed software and the libraries it needs. Cutefish packages its own desktop components in a separate APT repository. That distinction matters when diagnosing a problem: a missing wireless adapter and a Dock that disappears involve different parts of the system. Upstream also publishes instructions for adding just the desktop to an existing Debian 13 installation. [Packaging and installation options](https://github.com/cutefishos/packaging)

**Cutefish supplies the graphical session.** After you sign in, its Wayland compositor arranges windows, directs keyboard and pointer input to the right app, and draws the result on your monitor. The Dock, app launcher, and menu bar belong to that desktop shell. Cutefish’s native apps share a C++ toolkit that uses Skia to draw controls and text. This is why Settings, Files, and the desktop feel consistent even though each has a different job. [Desktop architecture](https://cutefish.org/docs/architecture/)

**The desktop is easiest to understand by trying three tasks.** Open two apps and switch between them from the Dock. Open Files and browse a folder, then open a PDF or image in Preview. Finally, open Settings and change the Dock magnification or display scale. Those tasks exercise app launching, file handling, and the display on the hardware you intend to use. The project also develops Reef to run selected Mac apps. If one particular app is essential to you, check its compatibility and test your own workflow. [Desktop features](https://cutefish.org/) · [Reef compatibility](https://cutefish.org/reef/)

## What a nightly build means for installation

A nightly is a snapshot built from development code. Two people following the same download link on different days can receive different software. The download page provides the ISO, a SHA-256 checksum for that exact file, and a package list. The checksum lets you spot an incomplete or changed download. Upstream also publishes a build attestation for readers who want to verify which GitHub workflow produced the image. [Downloads and verification instructions](https://download.cutefish.org/)

Booting the live USB gives you a working desktop before you commit a disk. Use it to test the things that matter on your machine, such as Wi-Fi, audio over HDMI, or waking a laptop from sleep. Installing copies the system to persistent storage and sets up a bootloader so it starts after you remove the USB. The walkthrough uses a spare disk because the guided whole-disk path erases the destination. [Start the installation guide](INSTALL.md)

## Support this guide

I publish step-by-step tech guides as DeshaunDoesTech. If this one helped you try Cutefish, you can [buy me a coffee](https://buymeacoffee.com/DeshaunDoesTech).

## License and attribution

© 2026 DeshaunDoesTech. The original writing in this independent guide is licensed under [Creative Commons Attribution 4.0 International](LICENSE). You may share or adapt it, including commercially, with attribution, a license link, and an indication of changes. Cutefish software, project marks, and linked third-party materials retain their own terms.

Suggested credit: “CutefishOS explained” by [DeshaunDoesTech](https://github.com/DeshaunDoesTech/CutefishOS-Guide), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
