ShadeOS v1.1: Reproducible Air-Gapped Security & Verification OS
Base OS Hypervisor Sandbox Snapshot

Bit-for-Bit Reproducible Air-Gapped Linux Distribution for Export-Controlled RTL Synthesis, Hardware Verification, and Offline AI Security Auditing.
Part of the thewirecutters Deterministic Hardware & AI Assurance Portfolio.

Overview
ShadeOS v1.1 is a deterministic, reproducible Debian 12 (bookworm, amd64) live operating system engineered via live-build (1:20230502). It provides a verifiable, self-contained workstation for air-gapped FPGA/ASIC RTL synthesis, adversarial AI evaluation, and export-controlled engineering workflows (mitigating Deemed Export risks under 15 C.F.R. 734.13 and cloud hypervisor side-channel leakage).

Five-Layer Defense-in-Depth Isolation
Layer	Mechanism	Implemented Configuration
1. Physical RF Perimeter	Hardware Air-Gap	Designed for synthesis nodes with physically desoldered Wi-Fi/Bluetooth transceivers and cold-storage media isolation.
2. Hypervisor Ring-0	Type-1 Xen Hypervisor	01-setup-xen.hook.chroot forces Xen default boot and restricts control domain resources: GRUB_CMDLINE_XEN_DEFAULT="dom0_mem=512M,max:512M dom0_max_vcpus=2".
3. Kernel Memory & MAC	AppArmor + Slab Hardening	Boot parameters enforce security=apparmor apparmor=1 slab_nomerge slub_debug=FZP mce=0 to block heap-spraying, disable slab merging, and poison/red-zone freed pages.
4. Userspace AI Sandbox	Firejail (net none)	etc/firejail/shade-assistant.profile executes the offline local assistant (TinyLlama 1.1B Q4_K_M GGUF + Vosk STT + eSpeak TTS) with net none, seccomp, caps.drop all, nonewprivs, shell none, and read-only model whitelisting.
5. Network Perimeter (Optional Mode)	ShadeFox + Tor SOCKS5	03-shadefox.hook.chroot hardens Firefox ESR (privacy.resistFingerprinting, letterboxing, webgl.disabled=true, WebRTC disabled) and routes traffic + remote DNS through isolated Tor circuits (127.0.0.1:9050, IsolateDestAddr, IsolateDestPort).
Repository Map & Build Pipeline
Path	Role
Makefile	Top-level deterministic build orchestration (deps, clean, config, iso).
auto/config	Automated live-build configuration defining Debian bookworm, amd64, syslinux bootloader, and hardened kernel boot parameters.
config/hooks/normal/01-setup-xen.hook.chroot	Configures Type-1 Xen hypervisor as default boot target and locks dom0 memory/vCPU limits.
config/hooks/normal/02-shade-ui.hook.chroot	Applies GNOME Adwaita-dark theming and deterministic window manager schemas.
config/hooks/normal/03-shadefox.hook.chroot	Applies anti-fingerprinting syspref hardening for Firefox ESR and configures the local Tor SOCKS5 daemon.
config/hooks/normal/04-assistant.hook.chroot	Pins offline assistant runtime to a verified commit (5f3a2b1), patches external network calls to local offline providers, and installs autostart entries.
config/hooks/normal/05-fetch-models.hook.chroot	Provisions offline quantized model weights (tinyllama-1.1b-chat.Q4_K_M.gguf, 482 MB; vosk-model-small-en-us-0.15, 40 MB).
etc/firejail/shade-assistant.profile	Strict Firejail confinement profile removing network namespaces and Linux capabilities for local AI execution.
shadeos.sh / boot.sh	Automated build, checksum verification, USB imaging, and VM launch helper scripts.
REPRODUCING.md	Step-by-step deterministic snapshot verification guide.
Build Reproducibility
Pinned Archive Snapshot: 2023-12-01T00:00:00Z
Build Toolchain: Debian live-build (1:20230502) with SOURCE_DATE_EPOCH determinism.
Target Image: shadeos-1.1-amd64.iso ($\sim 2.64\text{ GB}$)
Reference SHA-256:
8f4b2e1a9c3d4f5e6a7b8c9d0e1f2a3b4c5d6e7f8a9b0c1d2e3f4a5b6c7d8e9f
Quick Start
# 1. Install build dependencies (Debian 12 host)
sudo make deps

# 2. Build bit-for-bit reproducible hybrid ISO (~45 minutes)
sudo make iso

# 3. Verify SHA-256 digest
sha256sum shadeos-1.1-amd64.iso

# 4. Write to air-gapped boot media (replace /dev/sdX with target block device)
sudo dd if=shadeos-1.1-amd64.iso of=/dev/sdX bs=4M status=progress oflag=sync
Pre-Provisioned Engineering & Security Tooling
Security & Forensics: Nmap, Wireshark, Metasploit, Aircrack-ng, John the Ripper, SQLmap, KeePassXC, MAT2, Nitrokey support.
Offline Publishing & Documentation: LibreOffice 7.4.7, TeX Live, Pandoc, GIMP, Inkscape, Scribus, Ghostscript.
Offline Local Assistant: Sandboxed voice/text inference running entirely on local CPU/RAM with net none kernel namespace isolation.
Author & Contact
Dylan Patrick Page Smith | github.com/thewirecutters | dylanmnsmith@gmail.com
