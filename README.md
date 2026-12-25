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

## Prerequisites & Tools

- **[AudioRelay](https://audiorelay.net/downloads)** — closed-source, free-to-use desktop utility installed on both Windows 11 and macOS. *(This repository documents the configuration workflow only; no software is redistributed.)*
- **[VB-Cable](https://vb-audio.com/Cable/)** *(optional)* — free virtual audio cable driver for Windows if you prefer a dedicated virtual output device instead of AudioRelay's built-in virtual audio option.
- **Audio MIDI Setup** — built into macOS (no download required; used only for the optional Multi-Output Device setup).
- **Hardware** — a single **direct Ethernet cable**, plus a USB-C/Thunderbolt Ethernet adapter if either laptop lacks an RJ45 port.
- **AirPods** paired to your MacBook.

## Step-by-Step Setup

### Step 1: Direct Ethernet Connection

1. Plug one end of the Ethernet cable into your Windows 11 laptop and the other into your MacBook (via an adapter if needed).
2. Confirm both operating systems detect a connected Ethernet adapter.

### Step 2: Static IP Setup & Link Verification

Configure both Ethernet interfaces on the same private subnet so no router is required. *(The addresses below are an example—leave Gateway/Router and DNS blank so normal internet traffic stays on Wi-Fi.)*

- **Windows 11** (`Settings → Network & internet → Ethernet → IP assignment → Edit → Manual`):
  - **IP address:** `192.168.10.1`
  - **Subnet mask:** `255.255.255.0`
  - **Gateway / DNS:** *(leave blank)*
  - Set the Ethernet network profile to **Private** (`Network profile type → Private`).
- **MacBook** (`System Settings → Network → Ethernet → Details → TCP/IP → Manually`):
  - **IP address:** `192.168.10.2`
  - **Subnet mask:** `255.255.255.0`
  - **Router / DNS:** *(leave blank)*

**Optional link check:** Run `ping 192.168.10.1` from macOS (or `ping 192.168.10.2` from Windows). Windows Defender Firewall blocks ICMPv4 Echo Requests by default, so a timed-out ping does not automatically mean the Ethernet link is broken.

### Step 3: Windows 11 AudioRelay Server

1. Open **AudioRelay** on Windows 11 and go to the **Server** tab.
2. Select your **Virtual** audio device (AudioRelay's virtual option or **VB-Cable**) as the audio source being streamed.
3. If prompted by **Windows Defender Firewall**, allow **AudioRelay** on **Private** networks.
4. **Output switching workflow:**
   - **Shared AirPods mode:** Set Windows 11 system sound output to the **Virtual** audio device so all Windows audio routes into AudioRelay instead of the built-in speakers.
   - **Normal Windows mode:** Switch Windows 11 system sound output back to your laptop speakers when you are done sharing audio.

### Step 4: macOS AudioRelay Receiver & AirPods Output

1. Confirm your **AirPods** are connected to the MacBook and selected in `System Settings → Sound → Output`.
2. Open **AudioRelay** on macOS. When prompted, allow **Local Network** access (`System Settings → Privacy & Security → Local Network`).
3. Go to the **Player** tab and set **Audio device** to **AirPods** (or **System default** to follow macOS output).
4. Connect directly to the Windows Ethernet IP (e.g., **`192.168.10.1`**) instead of relying solely on auto-discovery—this ensures audio traffic routes over the **direct Ethernet cable** rather than Wi-Fi.

### Optional: macOS Multi-Output Device (Audio MIDI Setup)

If you want Windows/macOS audio played through **AirPods** and another output device simultaneously:

1. Open **Audio MIDI Setup** on macOS (`Cmd + Space` → `Audio MIDI Setup`).
2. Click **`+`** (bottom-left) → **Create Multi-Output Device**.
3. Check **AirPods** along with any other output device(s) you want to use.
4. Choose your **Primary Device / Clock Source** and leave **Drift Correction** **unchecked** on it; check **Drift Correction** on every **secondary** device to keep playback synchronized.
5. Select the new **Multi-Output Device** as the output in AudioRelay (or macOS `System Settings → Sound`).

## Latency & Audio Quality Tuning

- **Confirm Ethernet routing:** Connecting by the Windows static Ethernet IP (e.g., `192.168.10.1`) avoids Wi-Fi jitter, router hops, and accidental wireless routing.
- **Buffer size trade-off:** Start with AudioRelay's default buffer. Step it down gradually for tighter lip-sync in video/gaming, and nudge it back up if you hear crackling.
- **Match sample rates:** Set the Windows Virtual device and macOS output device to matching sample rates where supported (e.g., `48 kHz`) to minimize resampling overhead.

## Troubleshooting

| Issue | Likely Cause | Fix |
| :--- | :--- | :--- |
| **MacBook cannot discover Windows server** | Windows Firewall blocking Private network, macOS Local Network permission disabled, or subnet mismatch. | Set Windows Ethernet profile to **Private**, allow **AudioRelay** in Windows Firewall, enable **Local Network** for AudioRelay on macOS (`System Settings → Privacy & Security → Local Network`), and connect directly by the Ethernet IP (e.g., `192.168.10.1`). |
| **`ping` times out** | Windows Firewall blocks ICMPv4 Echo Request by default. | Check Ethernet link status/adapter lights on both laptops, confirm both use the same subnet (e.g., `192.168.10.x` / `255.255.255.0`), and test AudioRelay directly by IP. |
| **Connected, but no audio in AirPods** | Windows output still set to speakers instead of Virtual, wrong output selected in macOS AudioRelay, or muted volume. | Switch Windows system output to the **Virtual** device, verify **AirPods** (or your **Multi-Output Device**) is selected in AudioRelay Player, and check volume/mute on both laptops. |
| **Audio crackling, dropouts, or high latency** | Traffic routing over Wi-Fi instead of Ethernet, buffer set too low/high, or mismatched sample rates. | Reconnect explicitly to the Windows Ethernet IP (`192.168.10.1`), adjust the buffer slightly upward for stability (or downward for lower latency), and match sample rates (e.g., `48 kHz`). |
| **Double audio or echo from Windows speakers** | Windows audio is still playing locally in addition to being streamed. | Set Windows 11 system output solely to the **Virtual** audio device while in shared AirPods mode. |
| **Audio stops after sleep/wake or unplugging cable** | Ethernet interface reset or AudioRelay dropped the session. | Confirm both Ethernet adapters show connected status, verify the Windows Server tab is running, and reconnect/restart AudioRelay on macOS. |
| **Audio drift or out-of-sync with Multi-Output Device** | Incorrect **Drift Correction** configuration in macOS Audio MIDI Setup. | Open **Audio MIDI Setup**, leave **Drift Correction** **unchecked** on the Primary Device / Clock Source, and check it on secondary output device(s). |
