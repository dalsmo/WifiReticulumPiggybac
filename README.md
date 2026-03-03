# WiFi Reticulum Piggyback

This repository documents an experiment: can native Reticulum-style messaging run in parallel with regular Wi-Fi traffic on standard router hardware?

Reticulum can already run *over* Wi-Fi as normal network traffic. That is **not** the target here.

The goal is to explore whether a Wi-Fi router can act like an RNode-class device (similar in concept to LoRa nodes), transmitting and receiving native Reticulum-compatible frames on 2.4 GHz or 5 GHz. For now, this concept is referred to as **RfiNode**.

If routers can be flashed to work as RfiNodes while still functioning as normal Wi-Fi routers, dense urban environments with overlapping home networks could potentially be covered without specialized hardware.

Long term, the idea is to build an OpenWrt (or similar) extension that can dual-use radio hardware for both conventional Wi-Fi and Rfi traffic.

## Initial Approach

Wi-Fi routers use the IEEE 802.11 standard for frame transmission, including address fields and payload data.

Initial research setup:
- Raspberry Pi
- Kali Linux
- Nexmon
- Scapy

This setup is useful for monitor mode and custom 802.11 frame injection.

## Minimal Research Workflow

### 1) Enable monitor mode

```bash
ip link set wlan0 down
iw wlan0 set type monitor
ip link set wlan0 up
```

### 2) Inject a custom frame (Scapy example)

```python
from scapy.all import *

dot11 = Dot11(
    type=0,
    subtype=8,
    addr1="ff:ff:ff:ff:ff:ff",
    addr2="02:11:22:33:44:55",
    addr3="02:11:22:33:44:55",
)

beacon = Dot11Beacon()
essid = Dot11Elt(ID="SSID", info="ResearchNet")

frame = RadioTap() / dot11 / beacon / essid

sendp(frame, iface="wlan0mon", loop=1)
```

This transmits custom beacon frames.

## Setup Links (Kali / Raspberry Pi)

- https://www.kali.org/blog/raspberry-pi-wi-fi-glow-up/
- https://www.kali.org/docs/arm/raspberry-pi-4/

## Research Links

- https://github.com/vanhoefm/wifi-injection?tab=readme-ov-file
- https://www.radiotap.org/
- https://www.cybersecurity.blog.aisec.fraunhofer.de/en/so-you-want-to-play-with-wi-fi/
- https://github.com/seemoo-lab/nexmon
- https://linuxvox.com/blog/accessing-wireless-interface-802-11-at-mac-layer-linux/
- https://scapy.readthedocs.io/en/latest/introduction.html
- https://deepwiki.com/vanhoefm/wifi-injection/5.2-frame-construction
- https://deepwiki.com/open-sdr/openwifi/4.1-packet-injection-tool
- https://en.wikipedia.org/wiki/Aircrack-ng

