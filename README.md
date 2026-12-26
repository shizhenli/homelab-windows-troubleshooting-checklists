# Homelab, NAS & Windows Troubleshooting Checklists

A concise, command-first diagnostic reference for isolating real-world faults across **self-hosted home servers, Synology/TrueNAS, Windows 11 peripherals, macOS/iPhone transfers, OBS audio, and local game streaming**.

Every section focuses on **read-only verification commands first** so you confirm the failing layer before reinstalling drivers, wiping containers, or resetting routers.

- **Full Web Directory & 202 Step-by-Step Repair Guides:** [HandyTaskLab Troubleshooting Hub](https://handytasklab.com/) &middot; [Complete 202-Guide Index](https://handytasklab.com/guides/)

## Quick Navigation

| Domain | Cheat Sheet | Primary Topics Covered |
| :--- | :--- | :--- |
| **Home Server, NAS & Networking** | [checklists/homelab-nas-networking.md](checklists/homelab-nas-networking.md) | Plex CGNAT/Relay, Nginx Proxy Manager SSL/502, Pi-hole FTL/DNS, Nextcloud Sync, Paperless-ngx, Synology Tailscale & Hyper Backup, TrueNAS Immich, Zigbee2MQTT |
| **Windows, Mac & Data Recovery** | [checklists/windows-mac-peripherals.md](checklists/windows-mac-peripherals.md) | Windows 11 Wireless Printers (WSD vs Port 9100/SNMP), Bluetooth Headsets, SMB Network Shares, PC Transfer Missing Files, Outlook PST, iPhone Photo Export, UTM Windows 11 ARM |
| **Audio, Streaming & Retro PC** | [checklists/streaming-gaming-audio.md](checklists/streaming-gaming-audio.md) | OBS Multi-Track Audio (Crackling/Echo/Silent Tracks), Sunshine & Moonlight, Steam Deck EmuDeck, Batocera x86 PC Bootable USB |

## Fast 60-Second Triage Commands

### 1. Prove Network Reachability vs. Service State
```powershell
# Windows: check host ping + raw TCP port (e.g. HP Printer port 9100 or SMB 445)
ping 192.168.1.50
Test-NetConnection -ComputerName 192.168.1.50 -Port 9100
Get-Printer | Select-Object Name, PortName, PrinterStatus, DriverName
```

```bash
# Linux / Homelab: check listening sockets, DNS syntax, and reverse-proxy TLS handshake
sudo ss -lntup | grep -E ':53|:80|:443|:32400'
sudo pihole-FTL dnsmasq-test
openssl s_client -connect example.yourdomain.com:443 -servername example.yourdomain.com </dev/null | head -n 25
```

### 2. Detect ISP CGNAT vs. Double NAT Before Port Forwarding
```bash
# Compare your router WAN IP against your public egress IP:
curl -s https://ifconfig.me
# WAN IP in 100.64.0.0/10  -> ISP CGNAT (port forwarding will not work; use Tailscale or tunnel)
# WAN IP in 192.168.x.x / 10.x.x.x -> Double NAT (bridge upstream ISP gateway)
```

## Most-Referenced Deep Walkthroughs

- **Plex CGNAT / Port Forwarding:** [Plex Port Forwarding Blocked by CGNAT: Recovery Guide](https://plex.handytasklab.com/guides/plex-remote-access-help-plex-remote-access-port-forwarding-1794660215-10/)
- **Nginx Proxy Manager TLS:** [Nginx Proxy Manager SSL Handshake Failed: SNI & TLS Fix](https://nginx-proxy-manager.handytasklab.com/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-ssl-handshake-fail-1794659709-8/)
- **Synology Tailscale Exit Node:** [Tailscale Exit Node on Synology: Fix Routing Failures](https://synology-tailscale.handytasklab.com/guides/synology-tailscale-remote-access-tailscale-exit-node-synology-1794652341-5/)
- **Zigbee2MQTT Coordinator Triage:** [Zigbee2MQTT Pairing Failed: Coordinator & Log Triage](https://zigbee2mqtt.handytasklab.com/guides/zigbee2mqtt-pairing-help/)
- **Windows 11 HP Printer Offline:** [HP Printer False Offline Flag: SNMP & Port 9100 Fix](https://windows-printer.handytasklab.com/guides/windows-wireless-printer-help-hp-printer-offline-but-connected-to-wi-1794661211-10/) &middot; [Printer Driver Unavailable on Windows: Clean Reinstall](https://windows-printer.handytasklab.com/guides/windows-wireless-printer-help-printer-driver-unavailable-windows-1794661247-18/)
- **OBS Multi-Track Audio:** [OBS Audio Crackling: Fix Buffer and Sample Rate Glitches](https://obs-audio.handytasklab.com/guides/obs-separate-audio-tracks-help-obs-audio-crackling-1794659778-2/) &middot; [OBS Audio Echo: Stop Doubled Mic and Monitor Loops](https://obs-audio.handytasklab.com/guides/obs-separate-audio-tracks-help-obs-audio-echo-1794652177-3/)

## License

MIT License — free to fork, adapt, and reuse in your own homelab runbooks.
