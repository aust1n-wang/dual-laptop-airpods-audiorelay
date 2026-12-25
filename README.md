# Dual-Laptop AirPods Audio Routing (Windows 11 + MacBook)

A low-latency, wired audio setup using **AudioRelay** over a **direct Ethernet cable** so one pair of **AirPods** can stay connected to a **MacBook** while seamlessly hearing system audio from a **Windows 11** laptop—no Wi-Fi jitter, no router required, and no constant Bluetooth re-pairing.

## Overview

Working across both a MacBook and a Windows 11 laptop usually forces a choice between switching AirPods back and forth or wearing separate headsets. Connecting both laptops directly with a single Ethernet cable, routing Windows output to a **Virtual** audio device, and streaming through **AudioRelay** into macOS gives you rock-solid, minimal-latency audio on a single pair of AirPods.

## Signal Flow

```text
Windows 11 (Output -> Virtual Audio Device)
                    │
                    ▼
            AudioRelay Server
                    │
                    ▼
           Direct Ethernet Cable
                    │
                    ▼
      MacBook (AudioRelay Receiver)
                    │
                    ▼
   AirPods (or Multi-Output Device)
```

## Prerequisites

- **Windows 11** laptop and **MacBook** connected directly with a **single Ethernet cable** (use a USB-C/Thunderbolt Ethernet adapter on macOS if needed)
- **AudioRelay** installed on both Windows 11 and macOS
- A **Virtual** audio output device on Windows 11 (**AudioRelay** includes a virtual audio output option; alternatively, you can install a separate virtual cable driver such as **VB-Cable** if preferred)
- **AirPods** paired to macOS

## Step-by-Step Setup

### 1. Direct Ethernet Link (No Router Required)

1. Connect the Windows 11 laptop and MacBook directly with a single Ethernet cable.
2. Configure each laptop's Ethernet interface so both sit on the same private subnet—either let **link-local (APIPA)** addressing assign automatically, or set **manual static addresses** (*example only—no default gateway or DNS required*):
   - **Windows 11** (`Settings → Network & internet → Ethernet → IP assignment → Edit → Manual`):
     - IP address: `192.168.10.1`
     - Subnet mask: `255.255.255.0`
     - Gateway / DNS: *(leave blank)*
   - **MacBook** (`System Settings → Network → Ethernet → Details → TCP/IP → Manually`):
     - IP address: `192.168.10.2`
     - Subnet mask: `255.255.255.0`
     - Router / DNS: *(leave blank)*
3. Verify connectivity before launching AudioRelay by running `ping <other-laptop-address>` from either machine's terminal. *(Note: Windows Defender Firewall blocks ICMP `ping` requests by default, so a timed-out ping does not necessarily mean the cable or Ethernet link is broken.)*
4. **Firewall & Local Network permissions:**
   - **Windows 11:** Ensure the direct Ethernet network profile is set to **Private**, and allow **AudioRelay** through **Windows Defender Firewall** on Private networks if auto-discovery doesn't see it.
   - **macOS:** Allow **Local Network** access for **AudioRelay** in `System Settings → Privacy & Security → Local Network`.

### 2. Windows 11 (Server & Output Switching)

1. Open **AudioRelay** on Windows 11 and switch to the **Server** tab.
2. Select the **Virtual** audio device as the source being streamed to the MacBook. *(AudioRelay includes a virtual audio output option; alternatively, you can install a separate virtual cable driver such as VB-Cable if preferred.)*
3. **Switching workflow:**
   - **Shared AirPods mode:** Set the Windows 11 system sound output to the **Virtual** audio device so audio flows straight into AudioRelay instead of the laptop speakers.
   - **Normal Windows mode:** Switch Windows 11 system sound output back to your built-in laptop speakers whenever you want standalone playback.

### 3. MacBook (Receiver & Output)

1. Connect your **AirPods** to your MacBook and confirm they are selected as the active **Output** device in **System Settings → Sound**.
2. Open **AudioRelay** on macOS and switch to the **Player** tab.
3. Under **Audio device**, select your **AirPods** (or **System default** to follow your active macOS output).
4. In the **Servers** list, click your Windows 11 laptop to connect—or enter its direct Ethernet address manually if auto-discovery is blocked.

#### Optional: Multi-Output Device (Audio MIDI Setup)

When you want audio sent to AirPods **and** another output device at the same time on macOS:

1. Open **Audio MIDI Setup** on macOS (`Cmd + Space` → `Audio MIDI Setup`).
2. Click **`+`** in the bottom-left corner → **Create Multi-Output Device**.
3. Check **AirPods** alongside any other desired output device.
4. Choose your **Primary Device / Clock Source** and leave **Drift Correction** **unchecked** on it, then check **Drift Correction** on the **secondary** device(s) to keep playback in sync and prevent audio drift.
5. Select the new **Multi-Output Device** as the output in AudioRelay (or macOS **System Settings → Sound**).

## Latency & Quality Tuning

- **Wired advantage:** Using a direct Ethernet cable removes Wi-Fi congestion, packet loss, and router hops, letting you run lower buffer sizes reliably.
- **Buffer size:** Start with the default buffer size and step down gradually until you reach the lowest setting that stays free of crackling for gaming or video.
- **Sample rate:** Match sample rates across Windows (Virtual device) and macOS (AirPods / Multi-Output Device) where supported (e.g., 48 kHz) to avoid unnecessary resampling overhead.

## Quick Troubleshooting

- **Server not discovered on macOS:** Check the direct Ethernet IP/subnet settings, verify the Windows Ethernet profile is **Private**, allow **AudioRelay** through Windows Defender Firewall, confirm **Local Network** permission is enabled on macOS (`System Settings → Privacy & Security → Local Network`), and try connecting manually using the Windows Server tab address.
- **No sound in AirPods on Windows:** Double-check that Windows 11 system output is switched to the **Virtual** audio device, AudioRelay Server is running, and macOS AudioRelay Player is connected with **AirPods** (or your **Multi-Output Device**) selected.
- **Audio crackling or sync drift:** Increase the AudioRelay buffer size slightly, and if using a macOS Multi-Output Device, verify **Drift Correction** is checked on secondary devices only (unchecked on the Primary Device / Clock Source).
- **Disconnected after sleep/wake:** Reconnect in the macOS AudioRelay **Player** tab and confirm Windows output is still set to the **Virtual** device.

## Tools Used

- **AudioRelay** — low-latency local network audio streaming (Server on Windows 11, Player on macOS)
- **Windows 11** — audio source with **Virtual** output device switching (AudioRelay virtual device or VB-Cable)
- **macOS** — audio receiver with **Audio MIDI Setup** (optional Multi-Output Device + Drift Correction)
- **Direct Ethernet Cable** — dedicated point-to-point link between both laptops
- **AirPods** — unified wireless playback
