# StreamDesk — your stream, your control

**A self-hosted, multi-user streaming control panel for MediaMTX.**  
Bring OBS and mobile streams, automatic source selection, multistreaming, fallback playlists, recordings and Twitch/YouTube chat into one workspace.

[Project website](https://streamdesk-mediamtx.terisc.chatgpt.site) · [Deutsch](README.de.md) · [Installation](INSTALL.md) · [Features](FEATURE.md) · [Roadmap](ROADMAP.md) · [Changelog](CHANGELOG.md)

![MIT License](https://img.shields.io/badge/license-MIT-8b5cf6)
![StreamDesk 2.0.2](https://img.shields.io/badge/StreamDesk-2.0.2-8b5cf6)
![Debian 12/13](https://img.shields.io/badge/Debian-12%20%2F%2013-a81d33)

![StreamDesk dashboard showing programme preview, streaming status and shared live chat, from version 2.0.0 RC4](screenshoots/dashboard-ton-2.0.0-rc4.png)

## Why StreamDesk?

Running multiple live inputs and streaming destinations often means juggling different services. StreamDesk acts as the control layer for [MediaMTX](https://github.com/bluenviron/mediamtx), which handles the actual media traffic.

- **For OBS and IRL streamers:** two prioritized standard inputs, automatic source selection and offline fallback.
- **For creators:** multistream to Twitch, YouTube and a custom provider; manage chat, recordings, overlays and playlists.
- **For operators:** separate user accounts, administrator-managed service availability and expert routing controls.

StreamDesk is an independent community project, not an official component of MediaMTX, Twitch or YouTube.

## How it works

```text
OBS (Source 1) ──┐
Mobile (Source 2) ├── StreamDesk + MediaMTX ── Twitch
Offline video ───┘                         ├─ YouTube
                                            └─ Custom provider
```

Source 1 takes priority over Source 2, then the offline video. Expert mode supports additional sources and accounts, with individual output routing and priorities.

## Features

| Feature | What you can do |
| --- | --- |
| Multistreaming | Manage Twitch, YouTube and custom outputs; expert mode allows up to ten sources and ten outputs in total. |
| Source selection & fallback | Switch between live inputs and offline video or playlist content. |
| Media & playlists | Upload multiple files, track processing progress, organize folders, resume fallback playlists and schedule recurring streams. |
| Recording & preview | Manually record programmes, download MP4 files, replay recordings and use private programme previews. |
| Chat & overlays | Combined Twitch/YouTube chat, renewable chat widget, positioned text and browser overlays. |
| FTPS | Per-user FTPS access and automatic media import, when configured by an administrator. |
| Multi-user operation | Personal sources, account connections, media, recordings and chat widgets; administrator-managed services. |
| Expert mode | WebRTC camera/preview, native segmented recordings, revocable public HLS viewer links and more detailed routing. |

<details>
<summary>Explore more screenshots</summary>

### Media and playlists

![Media library](screenshoots/medien-2.0.0-rc6.png)
![Playlist editor](screenshoots/playlists-2.0.0-rc4.png)

### Scheduling and broadcast planning

![Stream planner](screenshoots/planer-2.0.0-rc4.png)

### Expert routing

![Expert mode](screenshoots/experts.png)

</details>

## Get started

**Requirements:** Debian 12 or 13 with systemd, Python 3.11+, amd64 or arm64, root access and internet access. A dedicated Debian server or Proxmox LXC is recommended. Start in an isolated test environment.

StreamDesk requires MediaMTX. The native installer offers two installation modes.

### Install StreamDesk alongside MediaMTX

Download and extract the release ZIP, enter the extracted directory and adjust the example domains and paths:

```bash
sudo bash install.sh --mode attach \
  --public-url https://stream.example.com \
  --ingest-host ingest.example.com \
  --mediamtx-config /opt/mediamtx/mediamtx.yml \
  --mediamtx-binary /opt/mediamtx/mediamtx
```

The installer integrates an existing MediaMTX service without replacing the binary or service. It reserves a private namespace; read [INSTALL.md](INSTALL.md) for permissions, backup and restore before proceeding.

### Install both services from scratch

```bash
sudo bash install.sh --mode standalone \
  --public-url https://stream.example.com \
  --ingest-host ingest.example.com
```

Follow [the installation guide](INSTALL.md). The installer generates a unique administrator password, available on the server in `/var/lib/streamdesk/initial-login.txt`. Change it after first login and remove the initial login file.

[Docker Compose](compose.yml) is provided as an additional lab/cloud setup. The documented native installation is the main path.

## First stream

1. Open StreamDesk at your configured HTTPS address and log in.
2. Open **Sources** and configure your OBS/SRT encoder using your personal ingest details.
3. Configure your destination accounts or stream keys. Prepare a YouTube broadcast in YouTube Studio when needed.
4. Save the destination selection; newly connected accounts do not activate destinations automatically.
5. Start and stop outputs from the dashboard. Manually start recordings or replay separately.
6. Use expert mode for additional sources, routing, playback and other advanced features.

## Important limits

- MediaMTX is required. StreamDesk is not a video encoder replacement for OBS.
- Fallback behaviour does not guarantee uninterrupted third-party streaming sessions.
- Twitch/YouTube chat requires supported account authorization; StreamDesk does not automatically create, publish or end YouTube broadcasts.
- Multiple destinations increase upload bandwidth. Browser overlays add CPU/RAM requirements and their audio is not forwarded.
- WebRTC requires compatible codecs, reachable media ports and HTTPS for browser camera publishing.
- Remote MediaMTX and Docker operation are additional paths; read their limitations and setup requirements.
- Never expose stream keys, OAuth secrets or private playback/widget links.

## Documentation

[Full German README](README.de.md) · [Installation](INSTALL.md) · [Features](FEATURE.md) · [Expert mode](docs/EXPERT_MODE.md) · [SRT](docs/SRT.md) · [Proxy](docs/PROXY.md) · [OAuth](docs/OAUTH.md) · [Playlists](docs/PLAYLISTS.md) · [Studio 2.0](docs/STUDIO_2.md) · [Operations](docs/OPERATIONS.md) · [Compatibility](docs/MEDIAMTX_COMPATIBILITY.md)

## Help improve StreamDesk

Are you an OBS streamer, IRL streamer, homelab enthusiast or MediaMTX operator? We'd love practical feedback on installation, sources, fallback behavior, outputs, chat and recording.

- [Report an issue](https://github.com/teris/streamdesk/issues) with your StreamDesk/MediaMTX versions, operating system, reproducible steps and sanitized logs.
- Read [CONTRIBUTING.md](CONTRIBUTING.md) to contribute code, documentation or tests.
- Follow [SECURITY.md](SECURITY.md) for private vulnerability reporting.

Current release: **2.0.2**. For 2.0.2 installer backup behavior and the 2.0.1 fixes, see the [changelog](CHANGELOG.md) and [German README](README.de.md).

StreamDesk is licensed under the [MIT License](LICENSE). MediaMTX is a separate MIT-licensed project. Other licenses and notices: [THIRD_PARTY.md](THIRD_PARTY.md) · [NOTICE](NOTICE).
