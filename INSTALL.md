# Install Cutefish from a live USB

This walkthrough starts on a Windows 11 computer and installs the **Cutefish 1.0 nightly for amd64** onto a dedicated disk in a UEFI PC. It follows the upstream documentation available on December 8, 2026. Installer wording can change between builds. [About CutefishOS](README.md) · [Current ISO downloads](https://download.cutefish.org/)

## 1. Identify the USB and the installation disk

You will write to two different devices. Identify both before downloading anything.

| Device | What it does | What happens to its contents |
| --- | --- | --- |
| USB flash drive | Boots the live desktop and installer | The image writer erases it when you make the USB. An empty 8 GB stick gives the current image ample room. |
| Dedicated SSD or hard drive | Holds the installed system after reboot | The whole-disk installation erases its existing partitions and files, including Windows or recovery partitions on that disk. |

1. Back up anything you want from either device. Open a few files from the backup to check that you can read them. Disconnect the backup drive.
2. In Windows, open **Disk Management** and record the capacity and model of the intended installation drive. For the model, open the disk’s **Properties**. A Windows drive letter such as D: will be of little use in the Linux installer.
3. If Windows must stay on this PC, use a separate spare disk. With the computer powered off, disconnect other internal drives if practical. If you have only one disk and need the existing system, complete the live trial through step 5 and shut down there. This walkthrough assumes the entire destination can be erased.

## 2. Download the image for your processor

1. In Windows, go to **Settings → System → About → System type**. For an x64-based processor, choose **amd64**. This label covers both Intel and AMD x86-64 processors. An ARM-based processor needs a different image and device-specific boot support.
2. Open [Cutefish Downloads](https://download.cutefish.org/) and download the amd64 ISO. An ISO is a disk image. Leave it as a single file.
3. From the **same row**, open **SHA-256** and save the checksum together with the full ISO filename. If the nightly has changed since your download, get the ISO and checksum for the same build.

## 3. Verify the ISO before writing it

1. On Windows, open [Rufus](https://rufus.ie/), choose **SELECT**, and open the downloaded ISO. You can use its checksum feature without starting a write.
2. Click the checksum button beside **SELECT** and wait for the results. Compare all 64 characters of the **SHA-256** value with the value saved in step 2. Uppercase and lowercase letters are equivalent.
3. If the values differ, discard that ISO and download a matching pair again. When they match, close Rufus. For build-origin verification in addition to this file check, upstream provides a separate GitHub attestation procedure. [Upstream verification instructions](https://download.cutefish.org/)

## 4. Write and boot the USB

1. Open [balenaEtcher](https://etcher.io/) on Windows. Plug in the empty USB and choose **Flash from file**. Select the verified ISO.
2. Choose **Select target**. Match the USB’s capacity and device name. If you are unsure which device it is, unplug it, observe which entry disappears, reconnect it, and select that entry.
3. Choose **Flash** and allow validation to finish. If Windows subsequently offers to format the stick, cancel the prompt. Eject the USB safely.
4. Insert it into the target PC, turn the PC on, and open its one-time boot menu. The key varies by model, often F12, F11, or Esc. Select the **UEFI** entry for the USB if the menu offers a choice.
5. Start the live Cutefish session from the boot menu. Reaching the desktop means the image booted. The destination disk still needs to be selected inside the installer.

## 5. Try the desktop on your hardware

Connect to your network and load a webpage. In Settings, check the native resolution and scale of each display. Play audio through the output you normally use. On a laptop, test the keyboard, trackpad, and suspend/resume. Open Files and launch a second app from the Dock.

If an essential device fails here, record your PC model and ISO filename and investigate before installing. If you only wanted a trial, shut down, remove the USB, and boot your existing system. Files saved only in the ordinary live session may disappear after shutdown.

## 6. Install onto the dedicated drive

1. From the live desktop, open the **Cutefish installer**. Look in the app launcher if a shortcut is not visible. Select your language and check the keyboard layout when offered, especially if your password will contain symbols.
2. At disk selection, match the destination model and capacity to your notes. Select the dedicated SSD or hard drive. If two devices look identical, shut down and disconnect the drive you need to preserve before proceeding.
3. Choose the guided whole-disk option. Leave manual partitioning for a separately planned layout. **Only confirm erasure when the displayed device is the one you intend to wipe.**
4. Complete the account and time-zone prompts. Record the username and choose a password you can enter with the selected keyboard layout.
5. Review the proposed settings and disk before approving installation. Keep the PC powered while the installer copies the system, creates the account, and installs the bootloader. Wait for its completion message. [Upstream installer overview](https://cutefish.org/blog/whats-new-november-2026/) · [How installation works](https://cutefish.org/docs/architecture/)

## 7. Boot from the installed disk and check your work

1. Restart when installation finishes. Remove the USB when prompted, or shut down fully and remove it before powering on.
2. Sign in with the account you created. If needed, select the destination drive’s UEFI boot entry from the one-time boot menu.
3. Reconnect to the network. Open **Settings → General → Software Update**, check for updates, and apply those you choose. Restart if prompted. [Upstream Settings changes](https://cutefish.org/news/whats-new-reef/)
4. Create a small document in your home folder, restart with the USB still removed, and reopen it. This checks both that the installed disk boots independently and that your account saves files across sessions.

## Troubleshooting by symptom

| What you see | What to do next |
| --- | --- |
| USB is missing from the boot menu | Confirm Etcher finished validation, plug directly into a different USB port, and use the PC manufacturer’s one-time boot-menu instructions. |
| Boot menu appears but the desktop stays black | Record the GPU model and nightly filename. The desktop requires graphics support called atomic KMS. Check the project’s graphics notes before trying a newer verified nightly. [Upstream ISO notes](https://github.com/cutefishos/packaging#iso) |
| The destination disk is missing | Stop at disk selection. Check whether firmware detects the drive and whether the live system’s Disk Utility lists it. Preserve existing storage-controller settings while diagnosing a PC that also runs Windows. |
| Restart brings back the installer | Shut down, remove the USB, and choose the installed disk from the UEFI boot menu. If it has no boot entry, record the installer’s final message before considering another install. |
| An older tutorial shows Calamares or Ubiquity | Check your ISO filename. Those installers appear in older CutefishOS builds. This walkthrough covers the native installer in the Debian 13 nightly. [Older image variants](https://cutefish-ubuntu.github.io/download/) |

[Return to the CutefishOS overview](README.md) · [Support DeshaunDoesTech on Buy Me a Coffee](https://buymeacoffee.com/DeshaunDoesTech)
