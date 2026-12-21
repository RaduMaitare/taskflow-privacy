# Handoff: install Wild OS in a virtual machine on this PC

Paste everything below into a new Claude Code session running on the PC.

---

I want to try **Wild OS** in a virtual machine on this PC before installing it for real. Please set it up with me. I prefer step-by-step instructions.

## What Wild OS is
- A free, open-source Linux desktop (GPL-3.0) laid out like Windows. Website: https://wildos.io, source: https://github.com/wildorigins/wildos, help: https://help.wildos.io
- Built on **Debian 13** with **KDE Plasma 6**, Kicksecure hardening, and Flatpak/Flathub in its Store.
- Its installer is **Calamares** (graphical). Full-disk encryption is on by default.
- It is young and made by one developer, and has been tested on only a small range of hardware.
- Download **only** from https://wildos.io/download/. A similarly named "Wild-OS Linux" on SourceForge looks like a separate project, so don't use it.

## What I want you to do
1. **Check this PC first:** which operating system it runs, whether CPU virtualization (VT-x / AMD-V) is available and switched on, how much memory there is (16 GB is ideal, 8 GB is the minimum) and how much free disk space (about 70 GB needed). Tell me if anything is missing before going further.
2. **Pick a virtual machine app and tell me which one and why.** On Windows: VirtualBox (installable with `winget`) or the built-in Hyper-V. On Linux: QEMU/KVM with virt-manager. **Ask me before installing anything** or changing system settings. I'll approve the admin prompts.
3. **Download the Wild OS ISO** from wildos.io/download, and verify its checksum or signature if the site publishes one.
4. **Create the VM:** 4–8 GB memory, 2–4 CPU cores, a 64 GB virtual disk. Check help.wildos.io for whether it needs UEFI, and turn on 3D acceleration if the VM app offers it. Then start it from the ISO.
5. **Guide me through the graphical installer** screen by screen. I'll click through it in the VM window unless you can do it yourself. Remind me to write down the disk-encryption password.
6. **Don't set up Wild OS's "Windows mode"** inside the VM. It runs its own virtual machine with Windows 11 Pro, and that rarely works well inside another VM.
7. When it's installed, tell me how to start, stop and snapshot the VM.

## Background
- An earlier cloud session couldn't do this: it had no hardware virtualization and couldn't reach wildos.io.
- My PC shows in Claude's Remote Control list as **ARNOLD-II**, but I call it ARNOLD. I'm not yet sure these are the same machine.

## Afterwards
Next I want to **build apps for Wild OS**. Anything that runs on Debian 13 / KDE Plasma 6 should work: Qt/QML or KDE Kirigami (closest to the native look), GTK, Python, Electron/Tauri, ideally packaged as a Flatpak. My GitHub repo `radumaitare/taskflow-privacy` may be the first app to bring over. Ask me before starting on it.
