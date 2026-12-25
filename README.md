# Dual-Laptop AirPods Audio Routing (Windows 11 + MacBook)

A low-latency local network audio setup using **AudioRelay** so one pair of **AirPods** can stay connected to a **MacBook** while simultaneously hearing system audio from a **Windows 11** laptop—no constant Bluetooth re-pairing or hardware audio switcher required.

## Overview

Working across both a MacBook and a Windows 11 laptop usually forces a choice between switching AirPods back and forth or wearing separate headsets. By keeping AirPods paired exclusively to macOS and streaming Windows 11 output over the local network via AudioRelay, both machines play through the same AirPods with minimal setup.

## Signal Flow

```text
Windows 11 (AudioRelay Server)
        │
        ▼
  LAN / Wi-Fi / USB
        │
        ▼
MacBook (AudioRelay Receiver)
        │
        ▼
     AirPods
```

## Prerequisites

- **Windows 11** laptop and **MacBook** on the same local network (or connected via USB tethering)
- **AudioRelay** installed on both Windows 11 and macOS
- **AirPods** paired and selected as the output device on macOS

## Step-by-Step Setup

### 1. Windows 11 (Server)

1. Open **AudioRelay** on Windows 11 and switch to the **Server** tab.
2. Under **Audio device**, select the output device whose audio you want to stream (your default speakers/headset output).
3. If prompted by **Windows Defender Firewall**, allow AudioRelay on **Private** networks so the MacBook can discover and connect to the server.
4. Confirm the server shows as running and note the local server address displayed in the app (if auto-discovery doesn't pick it up).
5. *(Optional)* Mute your physical Windows laptop speakers or lower their volume if you want audio exclusively in your AirPods.

### 2. MacBook (Receiver)

1. Connect your **AirPods** to your MacBook and verify they are set as the system **Output** device in **System Settings → Sound**.
2. Open **AudioRelay** on macOS and go to the **Player** tab.
3. Under **Audio device**, select your **AirPods** (or leave it on **System default** so it follows your active macOS output).
4. In the **Servers** list, click your Windows 11 laptop to connect. If it doesn't appear automatically, enter the local IP address shown on the Windows Server tab and connect manually.

## Latency & Quality Tuning

- **Network choice:** Prefer **Ethernet**, **USB tethering**, or **5 GHz Wi-Fi** over 2.4 GHz Wi-Fi to minimize jitter and packet drops.
- **Buffer size:** Start with the default buffer size. If audio is smooth and you want tighter lip-sync for gaming or video, step the buffer down gradually until you find the lowest stable setting without crackling.
- **Sample rate:** Match the Windows output device sample rate and macOS output rate (e.g., 48 kHz) where supported to reduce resampling overhead.
- **Power management:** Keep Wi-Fi power-saving features from throttling throughput when plugged in during long sessions.

## Quick Troubleshooting

- **Audio crackling or dropouts:** Increase the AudioRelay buffer size slightly, switch to 5 GHz Wi-Fi / wired / USB tethering, or reduce network congestion on the local link.
- **Windows server not discovered on macOS:**
  - Verify both laptops are on the **same subnet / local network** (guest Wi-Fi networks often isolate devices from each other).
  - Confirm **Windows Defender Firewall** allows AudioRelay on **Private** networks.
  - Connect manually using the local address displayed on the Windows Server tab.
- **No sound after sleep or wake:** Reconnect in the AudioRelay **Player** tab on macOS, and double-check that AirPods are still selected as the active output device on macOS and that the Windows Server tab is running.

## Tools Used

- **AudioRelay** — local network audio streaming (Server on Windows, Player/Receiver on macOS)
- **Windows 11** — audio source
- **macOS** — audio receiver and mixer
- **AirPods** — unified wireless output
