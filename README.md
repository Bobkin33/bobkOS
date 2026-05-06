<div align="center">
  <h1>🐗bobkOS🐗</h1>
  <h3>Run what you want. Bork the rest.</h3>

  [![Status: Pre-Alpha](https://img.shields.io/badge/Status-Pre--Alpha-red)](https://github.com/yourname/bobkos)
  [![Kernel: Python](https://img.shields.io/badge/Kernel-Python-blue?logo=python&logoColor=white)](https://www.python.org/)
  [![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
</div>

---

## ❓ What is bobkOS?

bobkOS is an operating system built from scratch around one idea: **you decide what runs on your machine.**

No hidden services. No telemetry. No background tasks you didn't ask for. A fresh boot loads the kernel, drops you into a shell, and waits for orders. Everything else is your call.

bobkOS is written in Python, compiled to native code, targeting x86_64 with UEFI boot.

**Nothing works yet. This is day zero.**

---

## 🎯 Core Philosophy

Modern operating systems are lying to you. They claim to be idle while dozens of services phone home, index files, check for updates, and collect diagnostics. You didn't ask for any of this.

bobkOS does things differently.

### The Promises

| Promise | What it means |
|---------|---------------|
| **Transparency** | Every process has a name, a purpose, and a parent. No mystery PIDs. No cryptic daemons. |
| **User Authority** | You can kill any process. Including system ones. The kernel doesn't depend on user-space services. |
| **Zero-Background Boot** | Kernel, shell, nothing else. WiFi driver? Start it manually. Audio? When you need it. File indexer? Never. |
| **Kill Switch** | One keybind. Every non-essential process terminates instantly. CPU usage drops to near-zero. RAM frees up. Your machine goes quiet. |
| **No Telemetry** | bobkOS doesn't phone home. It doesn't collect usage data. It doesn't care what you do. It's your computer. |

---

## 🐗 Meet Bork

Bork is the mascot of bobkOS. A European wild boar. He watches your processes. He judges them. When you hit the kill switch, Bork smashes every useless background task with zero hesitation.

Bork doesn't trust your background processes. Neither should you.

---

## ⚡ Bork Modes

bobkOS ships with three operating modes, all accessible via keyboard shortcuts.

| Mode | Shortcut | Behavior |
|------|----------|----------|
| **Bork Silent** | Default | Normal operation. Bork watches. Processes run if you started them. |
| **Bork Watch** | `Ctrl+Shift+W` | Live process tree with CPU, RAM, and I/O per process. Sorted by resource usage. Suspicious entries flagged. |
| **Bork Smash** | `Ctrl+Shift+X` | All non-essential processes killed instantly. Kernel services only. CPU freed. RAM cleared. Ready for your real work. |

---

## 🧱 Planned Architecture


---

## 🌍 The bobkOS Ecosystem

bobkOS is more than a kernel. It's a platform with its own first-party applications — all built on the same principles: transparency, user control, zero bloat.

| Service | bobkOS Alternative | Description |
|---------|-------------------|-------------|
| **Package Manager** | **Burrow** | Install, update, remove. Every package lists its dependencies and background needs upfront. |
| **Browser** | **Claw** | A browser that shows you exactly what scripts and connections each tab is running. |
| **Messaging** | **Echo** | Peer-to-peer, no central server. Works over LAN and internet. No account required. |
| **File Sync** | **Den** | Self-hostable cloud storage. Files appear in your home directory. No third-party server. |
| **App Store** | **Lair** | Curated software for bobkOS. Every app declares its resource usage before you install. |
| **Streaming** | **Howl** | Stream your desktop or gameplay to friends. Peer-to-peer, no platform in the middle. |
| **Social** | **Pack** | Friend list, invites, in-app overlays. No algorithms. No ads. No feed. Just presence. |
| **Audio** | **Hum** | System-wide audio mixer. Per-app volume, spatial sound, and a built-in music player. |
| **Dev Tools** | **Fang** | IDE, debugger, profiler, and 3D scene editor for building bobkOS applications. |
| **Maps** | **Trail** | 3D map viewer using OpenStreetMap data. Explore the world as a miniature landscape. |

### Ecosystem Principles

- **Privacy-First** — Everything is local by default. Cloud features are opt-in and self-hostable.
- **No Surveillance** — No telemetry. No tracking. No advertising SDK baked into the OS.
- **Interoperable** — Single identity layer. One account works across all native apps.
- **Open Protocols** — All service communication uses documented, open protocols. Build your own compatible alternative anytime.
- **Python Native** — Core services written in Python, same as the kernel.

---

## 📋 Feature Wishlist

### Kernel & Core
- [ ] Bootable kernel image (UEFI x86_64)
- [ ] Basic memory management (paging, allocation)
- [ ] Interrupt handling (keyboard, timer, mouse)
- [ ] Framebuffer access via UEFI GOP
- [ ] Preemptive multitasking
- [ ] User-mode process isolation
- [ ] Filesystem support
- [ ] Network stack
- [ ] Audio subsystem

### Process Management
- [ ] Transparent process tree with full lineage
- [ ] Per-process resource counters (CPU, RAM, I/O)
- [ ] Kill switch with configurable safe list
- [ ] Whitelist mode (only approved processes can spawn)
- [ ] Process watchdog with user-defined rules

### Ecosystem Services
- [ ] Burrow — package manager
- [ ] Claw — web browser
- [ ] Echo — messaging
- [ ] Den — file sync
- [ ] Lair — app store
- [ ] Howl — streaming
- [ ] Pack — social layer
- [ ] Hum — audio system
- [ ] Fang — developer toolkit
- [ ] Trail — 3D maps

---

## 🛠️ Tech Stack (Planned)

| Layer | Technology |
|-------|------------|
| Kernel Language | Python (restricted subset, AOT compiled) |
| User-Space Language | Python |
| Bootloader | UEFI-compatible, written in Assembly |
| Build System | Make + custom Python-to-native compiler |
| Target Architecture | x86_64 (ARM64 later) |
| Package Format | Self-contained bundles with sandbox manifests |
| Testing | QEMU, VirtualBox |

---

## 🚀 Quick Start (Nothing to run yet)

```bash
git clone https://github.com/yourname/bobkos.git
cd bobkos
make run    # This will fail. It's supposed to.

bobkos/
├── kernel/           # Kernel source
│   ├── core/         # Boot entry, GDT, IDT
│   ├── mm/           # Memory manager
│   ├── sched/        # Scheduler
│   ├── proc/         # Process manager (Bork's domain)
│   ├── net/          # Network stack
│   └── io/           # Input/output drivers
├── boot/             # Bootloader code
├── services/         # First-party ecosystem apps
│   ├── burrow/       # Package manager
│   ├── claw/         # Web browser
│   ├── echo/         # Messaging
│   ├── den/          # Cloud sync
│   ├── lair/         # App store
│   ├── howl/         # Streaming
│   ├── pack/         # Social layer
│   ├── hum/          # Audio system
│   ├── fang/         # Developer tools
│   └── trail/        # 3D maps
├── lib/              # Runtime support libraries
├── tools/            # Build tools and compiler
├── docs/             # Design notes and references
├── tests/            # Kernel tests
├── Makefile          # Build everything
└── LICENSE