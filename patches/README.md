# Video quality patches for v1.9.9

These patches target `scripts/steamos/launch-service.sh` inside the release
bundle (`resources/app/`). They apply to every Chrome-launched service, not
only Tubi.

## Root cause

The launcher starts Flatpak Chrome with
`--user-data-dir=~/.local/share/streamhub-deck/profiles/<service>`, but the
`com.google.Chrome` Flatpak cannot see `~/.local/share`. Inside the sandbox the
path does not exist, so Chrome writes the profile into the sandbox's
throwaway home. On the host, every profile folder stays empty.

Because of that, each launch starts with a fresh profile:

- no saved login, so services treat you as a new anonymous client
- no `WidevineCdm` component in the profile, so Chrome has to download it
  again on every launch, and playback that starts before it arrives gets no
  Widevine support

Players then fall back to clear (unencrypted) or low-tier renditions. Tubi's
fallback is around 480p to 576p.

## Patches

| Patch | Change |
| --- | --- |
| `0001-flatpak-profile-access.patch` | Run Flatpak browsers with `--filesystem=<profile dir>` so profiles and the Widevine component persist. This is the main fix. |
| `0002-drop-stale-user-agent.patch` | Stop forcing a hardcoded `Chrome/149` user agent. Installed Chrome is newer, and the forced string disagrees with the browser's client hints. `STREAMHUB_CHROME_UA` still overrides it. |
| `0003-native-wayland-rendering.patch` | Add `--ozone-platform-hint=auto` so Chrome renders natively on Wayland at the real display scale instead of upscaling through XWayland. Under gamescope it falls back to X11. |

## Apply

```bash
cd ~/Downloads/StreamHub-Deck-v1.9.9-x64/resources/app
patch -p1 < ~/work/StreamHub-Deck/patches/0001-flatpak-profile-access.patch
patch -p1 < ~/work/StreamHub-Deck/patches/0002-drop-stale-user-agent.patch
patch -p1 < ~/work/StreamHub-Deck/patches/0003-native-wayland-rendering.patch
```

After applying, sign in to each service once. The profile now persists.

## Limits

Chrome on Linux only has Widevine L3 (software). DRM services cap L3
clients: Netflix and Disney+ around 720p, Prime Video often SD, and none
serve 4K to a Linux browser. 4K needs hardware DRM (L1 or PlayReady SL3000)
and HDCP 2.2, which no Linux browser has. Unencrypted services such as
YouTube can reach 4K once patch 0003 is applied.
