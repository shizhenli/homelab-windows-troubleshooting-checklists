# Audio, Streaming & Retro PC Checklists

Routing, encoder, latency, and bootable USB verification steps for OBS Studio, Sunshine/Moonlight, Steam Deck EmuDeck, and Batocera x86 PCs.

```bash
# Inspect recorded audio track streams with ffprobe (confirm multi-track audio actually wrote to file)
ffprobe -v error -show_entries stream=index,codec_type,codec_name,channels,sample_rate -of default=noprint_wrappers=1 recording.mkv

# Verify Batocera USB partitions on Linux
lsblk -f
```

## Hub-by-Hub Reference Guides

### OBS Separate Audio Tracks Help ([Hub](https://obs-audio.handytasklab.com/))

- [OBS Only One Audio Track Recorded? Check Track Routing](https://obs-audio.handytasklab.com/guides/obs-separate-audio-tracks-help/)
- [OBS Audio Capture on Mac: Fix Missing Desktop Sound](https://obs-audio.handytasklab.com/guides/obs-separate-audio-tracks-help-audio-capture-mac-obs-1794659821-10/)
- [Audio Input Capture OBS: Fix Silent Mic Tracks](https://obs-audio.handytasklab.com/guides/obs-separate-audio-tracks-help-audio-input-capture-obs-1794659833-13/)
- [Audio Output Capture OBS: Fix Unrecorded System Audio](https://obs-audio.handytasklab.com/guides/obs-separate-audio-tracks-help-audio-output-capture-obs-1794659837-14/)
- [Audio Plugin for OBS: Route Virtual Audio to Files](https://obs-audio.handytasklab.com/guides/obs-separate-audio-tracks-help-audio-plugin-for-obs-1794659848-17/)

### Sunshine Moonlight Setup ([Hub](https://sunshine-moonlight.handytasklab.com/))

- [Moonlight Black Screen After Sleep: Wake, Display, Encoder Fixes](https://sunshine-moonlight.handytasklab.com/guides/sunshine-moonlight-setup/)
- [Moonlight Controller Not Working: Fix Stream Input Delivery](https://sunshine-moonlight.handytasklab.com/guides/sunshine-moonlight-setup-moonlight-controller-not-working-1794652271-3/)
- [Sunshine Host Not Found: Diagnose Moonlight Discovery First](https://sunshine-moonlight.handytasklab.com/guides/sunshine-moonlight-setup-sunshine-host-not-found-1794652275-4/)
- [Sunshine Moonlight Not Connecting? Fix Host Discovery First](https://sunshine-moonlight.handytasklab.com/guides/sunshine-moonlight-setup-sunshine-moonlight-not-connecting-1794652268-2/)

### Steam Deck EmuDeck Setup ([Hub](https://steam-deck-emudeck.handytasklab.com/))

- [Steam ROM Manager Not Showing Games: Shortcut Save Fix](https://steam-deck-emudeck.handytasklab.com/guides/steam-deck-emudeck-setup/)
- [EmuDeck BIOS Missing: Verify Firmware and Restore Files](https://steam-deck-emudeck.handytasklab.com/guides/steam-deck-emudeck-setup-emudeck-bios-missing-1794645853-3/)
- [EmuDeck Controller Not Working? Fix Emulator Detection Step](https://steam-deck-emudeck.handytasklab.com/guides/steam-deck-emudeck-setup-emudeck-controller-not-working-1794645849-2/)
- [EmuDeck Games Not Launching in Gaming Mode: Black Screen Fix](https://steam-deck-emudeck.handytasklab.com/guides/steam-deck-emudeck-setup-emudeck-games-not-launching-gaming-mod-1794645845-1/)
- [EmuDeck Migrate Saves Empty Slot: Fix Source Path and Permissions](https://steam-deck-emudeck.handytasklab.com/guides/steam-deck-emudeck-setup-emudeck-migrate-saves-1794652246-2/)

### Batocera PC Setup ([Hub](https://batocera.handytasklab.com/))

- [Batocera USB Not Booting: Image, Boot Mode, and Drive Fixes](https://batocera.handytasklab.com/guides/batocera-pc-setup/)
- [Batocera Black Screen After Boot: Diagnose Video Handoff](https://batocera.handytasklab.com/guides/batocera-pc-setup-batocera-black-screen-after-boot-1794659368-2/)
- [Batocera Controller Not Detected: Diagnose Input at the Menu](https://batocera.handytasklab.com/guides/batocera-pc-setup-batocera-controller-not-detected-1794645620-1/)

---
[Back to README](../README.md) &middot; [HandyTaskLab Full Directory](https://handytasklab.com/guides/)
