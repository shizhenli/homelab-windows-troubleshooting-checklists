# Home Server, NAS & Networking Checklists

Fast CLI verification commands for Plex, Nginx Proxy Manager, Pi-hole, Nextcloud, Paperless-ngx, Synology, TrueNAS Immich, and Zigbee2MQTT.

```bash
# Port 53 conflicts & Pi-hole DNS check
sudo ss -lntup | grep :53
sudo pihole-FTL dnsmasq-test

# Docker container health & recent crash logs (Immich / Paperless / NPM / Zigbee2MQTT)
docker ps --format "table {{.Names}}\t{{.Status}}\t{{.Ports}}"
docker logs --tail 60 <container_name>

# Tailscale routing & MagicDNS verification
tailscale status
tailscale ping <synology-node>
```

## Hub-by-Hub Reference Guides

### Plex Remote Access Help ([Hub](https://plex.handytasklab.com/))

- [Plex Remote Access Not Working: Trace the Path First](https://plex.handytasklab.com/guides/plex-remote-access-help/)
- [Jellyfin Remote Access Behind CGNAT: Diagnose the Blocked Port](https://plex.handytasklab.com/guides/plex-remote-access-help-jellyfin-remote-access-behind-cgnat-1794660189-5/)
- [Jellyfin Remote Access Without Port Forwarding: CGNAT Fix](https://plex.handytasklab.com/guides/plex-remote-access-help-jellyfin-remote-access-without-port-fo-1794660185-4/)
- [Jellyfin Remote Streaming Buffering: Fix Relay Stalls](https://plex.handytasklab.com/guides/plex-remote-access-help-jellyfin-remote-streaming-buffering-1794660193-6/)
- [Plex Port Forwarding Not Working: CGNAT Check and Recovery Steps](https://plex.handytasklab.com/guides/plex-remote-access-help-plex-port-forwarding-not-working-1794652215-3/)

### Nginx Proxy Manager SSL Help ([Hub](https://nginx-proxy-manager.handytasklab.com/))

- [Nginx Proxy Manager 502: Upstream and WebSocket Checks](https://nginx-proxy-manager.handytasklab.com/guides/nginx-proxy-manager-ssl-help/)
- [Nginx Proxy Manager 502 After Restart: Resolve the Upstream Host](https://nginx-proxy-manager.handytasklab.com/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-502-after-restart-1794659688-2/)
- [502 Bad Gateway After Proxy Host Edit: Fix Port Mismatch](https://nginx-proxy-manager.handytasklab.com/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-502-bad-gateway-1794652146-3/)
- [Certbot Renewal Failed in Nginx Proxy Manager: Log-First Fix](https://nginx-proxy-manager.handytasklab.com/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-certbot-renewal-fa-1794659702-6/)
- [NPM Cloudflare DNS API TXT Validation Failure: Field Fix](https://nginx-proxy-manager.handytasklab.com/guides/nginx-proxy-manager-ssl-help-nginx-proxy-manager-cloudflare-dns-api-1794659712-9/)

### Pi-hole Setup Help ([Hub](https://pi-hole.handytasklab.com/))

- [Pi-hole Breaks Internet: Single-Device Test and DNS Rollback](https://pi-hole.handytasklab.com/guides/pi-hole-setup-help/)
- [Pi-hole Blocklist Not Loading: Rebuild Gravity and Verify Lists](https://pi-hole.handytasklab.com/guides/pi-hole-setup-help-pi-hole-blocklist-not-loading-1794660087-5/)
- [Pi-hole Breaks Internet After Install: Restore LAN DNS Fast](https://pi-hole.handytasklab.com/guides/pi-hole-setup-help-pi-hole-breaks-internet-after-install-1794652204-6/)
- [Fix Pi-hole Conditional Forwarding Loop and Missing Local DNS](https://pi-hole.handytasklab.com/guides/pi-hole-setup-help-pi-hole-conditional-forwarding-loop-1794660098-8/)
- [Pi-hole Device Not Using DNS: Find and Fix the Bypassing Client](https://pi-hole.handytasklab.com/guides/pi-hole-setup-help-pi-hole-device-not-using-dns-1794652189-2/)

### Nextcloud File Sync Help ([Hub](https://nextcloud-sync.handytasklab.com/))

- [Nextcloud Not Syncing? Diagnose Status, Permissions, Conflicts](https://nextcloud-sync.handytasklab.com/guides/nextcloud-file-sync-help/)
- [Nextcloud Client Offline on Windows: Triage, Logs, Safe Repair](https://nextcloud-sync.handytasklab.com/guides/nextcloud-file-sync-help-nextcloud-client-offline-windows-1794659617-10/)
- [Nextcloud Client Waiting for Sync: Read the Local Queue Logs](https://nextcloud-sync.handytasklab.com/guides/nextcloud-file-sync-help-nextcloud-client-waiting-for-sync-1794659593-5/)
- [Nextcloud Conflict Files: Diagnose and Merge Duplicate Copies](https://nextcloud-sync.handytasklab.com/guides/nextcloud-file-sync-help-nextcloud-conflict-files-1794652102-2/)
- [Nextcloud Desktop Client Reset on Windows: Safe Repair Steps](https://nextcloud-sync.handytasklab.com/guides/nextcloud-file-sync-help-nextcloud-desktop-client-reset-1794659637-15/)

### Paperless-ngx Setup Help ([Hub](https://paperless.handytasklab.com/))

- [Paperless-ngx OCR Not Working: Trace Consume Path and Task Log](https://paperless.handytasklab.com/guides/paperless-ngx-setup/)
- [Paperless-ngx Consumer Restart: Clear a Stuck Consume Queue](https://paperless.handytasklab.com/guides/paperless-ngx-setup-paperless-ngx-consumer-service-restart-1794659961-2/)
- [Paperless-ngx Docker Volume Permission: Fix Denied Uploads](https://paperless.handytasklab.com/guides/paperless-ngx-setup-paperless-ngx-docker-volume-permission-1794659973-5/)
- [Paperless-ngx Document Stuck in Consume: Diagnose the Worker](https://paperless.handytasklab.com/guides/paperless-ngx-setup-paperless-ngx-document-stuck-in-consum-1794645801-6/)
- [Paperless-ngx Duplicate Documents: Re-import Dedup Fix](https://paperless.handytasklab.com/guides/paperless-ngx-setup-paperless-ngx-duplicate-documents-1794645793-4/)

### Synology Offsite Backup Restore ([Hub](https://synology-backup.handytasklab.com/))

- [Synology Offsite Backup Restore: Sample Restore Verification](https://synology-backup.handytasklab.com/guides/synology-offsite-backup-restore/)
- [Synology Backup Destination Full: Diagnose Before Deleting](https://synology-backup.handytasklab.com/guides/synology-offsite-backup-restore-synology-backup-destination-full-1794660515-3/)
- [Synology Backup Integrity Check Failed: Index Fix](https://synology-backup.handytasklab.com/guides/synology-offsite-backup-restore-synology-backup-integrity-check-1794645885-2/)
- [Synology Backup Task Stopped: Diagnose a Full Destination](https://synology-backup.handytasklab.com/guides/synology-offsite-backup-restore-synology-backup-task-stopped-1794652317-4/)
- [Hyper Backup Cannot Connect: Remote Vault Connection Fix](https://synology-backup.handytasklab.com/guides/synology-offsite-backup-restore-synology-hyper-backup-cannot-connect-1794645881-1/)

### Synology Tailscale Remote Access ([Hub](https://synology-tailscale.handytasklab.com/))

- [Synology Tailscale Not Working on Cellular: Path Diagnosis](https://synology-tailscale.handytasklab.com/guides/synology-tailscale-remote-access/)
- [Synology Firewall Blocking Tailscale: Diagnose and Restore Access](https://synology-tailscale.handytasklab.com/guides/synology-tailscale-remote-access-synology-firewall-tailscale-1794652338-4/)
- [Synology Remote Access Cellular: Tailscale Up, Share Unreachable](https://synology-tailscale.handytasklab.com/guides/synology-tailscale-remote-access-synology-remote-access-cellular-1794645904-0/)
- [Synology Tailscale ACL Blocked: Firewall Drops Remote Access](https://synology-tailscale.handytasklab.com/guides/synology-tailscale-remote-access-synology-tailscale-acl-blocked-1794652345-6/)
- [Synology Tailscale Mobile Data: Fix Exit Node and Cellular Path](https://synology-tailscale.handytasklab.com/guides/synology-tailscale-remote-access-synology-tailscale-mobile-data-1794652674-1/)

### TrueNAS Immich Photo Backup ([Hub](https://truenas-immich.handytasklab.com/))

- [Immich Not Backing Up Photos: Phone, Permission, or Server Fault](https://truenas-immich.handytasklab.com/guides/truenas-immich-photo-backup/)
- [Immich App Container Restart Loop on TrueNAS: Diagnose Checklist](https://truenas-immich.handytasklab.com/guides/truenas-immich-photo-backup-immich-app-container-restart-1794660737-3/)
- [Immich Backup Job Failed: Clear a Stuck Thumbnail Queue](https://truenas-immich.handytasklab.com/guides/truenas-immich-photo-backup-immich-backup-job-failed-1794652372-6/)
- [Immich Database Migration Failed on TrueNAS: Fix the Loop](https://truenas-immich.handytasklab.com/guides/truenas-immich-photo-backup-immich-database-migration-failed-1794660740-4/)
- [Immich External Library Not Scanning on TrueNAS: Mount Checks](https://truenas-immich.handytasklab.com/guides/truenas-immich-photo-backup-immich-external-library-not-scanning-1794652365-4/)

### Zigbee2MQTT Pairing Help ([Hub](https://zigbee2mqtt.handytasklab.com/))

- [Zigbee2MQTT Pairing Failed: Coordinator & Log Triage](https://zigbee2mqtt.handytasklab.com/guides/zigbee2mqtt-pairing-help/)
- [Zigbee2MQTT Coordinator Not Found: USB Startup Diagnosis](https://zigbee2mqtt.handytasklab.com/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-coordinator-not-found-1794646048-3/)
- [Zigbee2MQTT Device Not Responding: Fix a Silent Paired Device](https://zigbee2mqtt.handytasklab.com/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-not-responding-1794646044-2/)
- [Zigbee2MQTT Device Offline: Why It Drops After Pairing](https://zigbee2mqtt.handytasklab.com/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-offline-1794646056-5/)
- [Zigbee2MQTT Device Unavailable After Restart: Stale Pairing Fix](https://zigbee2mqtt.handytasklab.com/guides/zigbee2mqtt-pairing-help-zigbee2mqtt-device-unavailable-after-r-1794661275-5/)

---
[Back to README](../README.md) &middot; [HandyTaskLab Full Directory](https://handytasklab.com/guides/)
