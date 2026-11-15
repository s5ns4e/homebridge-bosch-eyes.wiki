Contents

[Overview](#overview) [Requirements](#requirements) [Installation](#installation) [Setup](#setup) [First-time auth](#first-auth) [Config options](#config-options) [Camera overrides](#camera-overrides) [How it works](#how-it-works) [Architecture](#architecture) [Auth flow](#auth-flow) [Session management](#session-mgmt) [Troubleshooting](#troubleshooting) [Cameras not found](#no-cameras) [Stream not working](#no-stream) [Re-authorizing](#re-auth) [FAQ](#faq)

# homebridge-bosch-eyes

Homebridge Plugin No SHC required 1st gen cameras

Integrate Bosch Smart Home Eyes cameras (indoor \& outdoor, 1st generation, standalone WiFi) into Apple Home via Homebridge — without a Bosch Smart Home Controller.

## Overview

This plugin connects your Bosch Eyes cameras to Apple HomeKit through Homebridge. It authenticates with the **Bosch Smart Home cloud API** using your Bosch / Single Key ID account and auto-discovers all cameras registered to that account.

Key capabilities:

* **Auto-discovery** — cameras appear automatically; no IP addresses or RTSP paths needed
* **Snapshots** — tile preview images, refreshed periodically by Apple Home
* **Live streaming** — H.264 video via ffmpeg + HomeKit Secure Video-compatible SRTP
* **Rotating credentials** — RTSP credentials are issued per session by the Bosch cloud and refreshed automatically
* **Zero production dependencies** — only Node.js built-ins and ffmpeg

### Requirements

|Component|Version / Notes|
|-|-|
|Homebridge|≥ 2.0 (also works on 1.6+)|
|Node.js|≥ 18|
|ffmpeg|Must be on PATH or set via `ffmpegPath`; needs `libx264`|
|Bosch account|Bosch Smart Home / [Single Key ID](https://singlekeyid.bosch.com) with ≥ 1 Eyes camera|
|Camera model|Bosch Smart Home Eyes Indoor / Outdoor, 1st generation (standalone WiFi, no SHC)|

## Installation

Install via the **Homebridge UI** plugin search — search for `homebridge-bosch-eyes` and click Install.

Or from the command line:

```
npm install -g homebridge-bosch-eyes
```

ℹ️

After installation, restart Homebridge before proceeding with the authorization step.

## First-time Setup

### Authorization

Bosch uses browser-based OAuth2 (no direct username/password API). The one-time setup takes about 2 minutes:

1. Open the plugin **settings** in the Homebridge UI.
2. Click the **"Click here to log in with your Bosch Single Key ID"** link at the top of the settings page. The Bosch login page opens in a new tab.
3. Log in with your Bosch Smart Home / Single Key ID account.
4. After login the browser redirects to `https://www.bosch.com/boschcam?code=…` — **copy the full URL** from the address bar.
5. Paste the URL into the **Authorization Callback URL** field in the plugin settings and save.
6. Restart Homebridge. Wait a few seconds for cameras to appear in Apple Home.
7. Once cameras are discovered, you can **remove** the callback URL from the config — it is no longer needed.

✅

Tokens are stored in `<homebridge-storage>/bosch-eyes-tokens.json` and refresh automatically. You only need to repeat this process if the refresh token expires (typically after \~1 year of inactivity).

### Configuration options

|Field|Type|Description|
|-|-|-|
|`name`|string|Platform name shown in Homebridge. Default: `Bosch Eyes`|
|`authCallbackUrl`|string|Paste the redirect URL here during setup only. Remove afterwards.|
|`cameras`|array|Optional per-camera overrides. See below.|
|`ffmpegPath`|string|Full path to ffmpeg binary. Leave empty to use system PATH.|
|`debugStreaming`|boolean|Log verbose ffmpeg output. Very noisy — only for troubleshooting.|

### Camera overrides

Cameras are auto-discovered with their Bosch account names. To rename a camera or tune stream quality, add an entry under **Camera Overrides**:

```
{
  "platform": "BoschEyesPlatform",
  "name": "Bosch Eyes",
  "cameras": \[
    {
      "apiId": "XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX",
      "name": "Garden",
      "maxStreams": 2,
      "maxWidth": 1280,
      "maxHeight": 720,
      "maxFPS": 15
    }
  ]
}
```

Find a camera's `apiId` in Homebridge logs after the first successful run:

```
\[Bosch Eyes] \[Garden] Camera accessory configured (Bosch ID: XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX)
```

## How It Works

### Architecture

Apple Home │ HomeKit Secure Video (SRTP / H.264) ▼ Homebridge + homebridge-bosch-eyes │ OAuth2 (Keycloak / Single Key ID) ▼ Bosch Smart Home Cloud API │ Returns rotating RTSP credentials + camera host IP ▼ TLS Proxy (127.0.0.1:random) ◄──── Camera on LAN (RTSPS / port 443) │ Plain RTSP (loopback only) ▼ ffmpeg → H.264 SRTP → Apple Home

The plugin never stores your camera's IP address or RTSP credentials permanently. All stream credentials are issued per-session by the Bosch cloud API and expire automatically.

### Authentication flow

The plugin uses the **OAuth2 Authorization Code + PKCE** flow against the Bosch Keycloak server (`smarthome.authz.bosch.com`). The OAuth client is `oss\_residential\_app` — the same public client used by ioBroker and Python-BSH-CLI.

* The auth URL is deterministic (fixed PKCE verifier), so it can be embedded as a clickable link in the config UI.
* After the first authorization, tokens are stored locally and refresh automatically using the long-lived refresh token.
* Username/password (ROPC) is not supported — Bosch explicitly disables it for this client.

### Session management

For each camera, the plugin:

1. Calls the Bosch API to open a local session, receiving rotating RTSP username/password and the camera's LAN IP.
2. Starts a local TLS proxy that bridges the camera's RTSPS stream (which uses a private Bosch CA) to plain RTSP on a loopback port.
3. Passes the loopback RTSP URL to ffmpeg for snapshots and live streaming.
4. Refreshes the session automatically 5 minutes before it expires (\~1 hour).

⚠️

The TLS proxy uses `rejectUnauthorized: false` because Bosch cameras use a private CA not in the system trust store. All connections are strictly loopback — the proxy never listens on a network interface.

## Troubleshooting

### Cameras not discovered

* Confirm tokens were saved: check for `bosch-eyes-tokens.json` in the Homebridge storage directory.
* Check Homebridge logs for `\[Bosch Eyes] Found N camera(s)` — if missing, authentication may have failed.
* If you see `Token refresh failed`, delete `bosch-eyes-tokens.json` and repeat the authorization steps.
* Cameras appear a few seconds after Homebridge restarts — wait 10–15 seconds before checking Apple Home.

### Stream not working / broken thumbnail

* Enable `debugStreaming: true` in config and restart. Check Homebridge logs for ffmpeg errors.
* Confirm ffmpeg is installed: `ffmpeg -version` should show `libx264` in the codecs list.
* On Raspberry Pi / ARM, install ffmpeg via `sudo apt install ffmpeg`.
* `TLS proxy client error: read ECONNRESET` during Homebridge restart is normal — the previous session was torn down.
* Thumbnail refresh interval is controlled by Apple Home, not the plugin (typically \~15 seconds).

### Re-authorizing

If the refresh token expires (after \~1 year of inactivity) or you change your Bosch account password:

1. Delete `<homebridge-storage>/bosch-eyes-tokens.json`.
2. Restart Homebridge.
3. Open the plugin settings and repeat the authorization steps.

### ffmpeg not found

```
# Debian / Ubuntu / Raspberry Pi OS
sudo apt install ffmpeg

# Docker Homebridge
docker exec homebridge apk add ffmpeg   # Alpine-based image
docker exec homebridge apt install -y ffmpeg  # Debian-based image
```

## FAQ

Does this work without a Bosch Smart Home Controller (SHC)?

Yes. The plugin connects directly to the Bosch Smart Home cloud API using your account credentials. No SHC is required.

Does my camera need to be on the same network as Homebridge?

Yes. The camera streams RTSPS on port 443 on the local network. Homebridge must be on the same LAN (or at least able to reach the camera's IP directly).

What happens if the internet goes down?

Camera sessions are established via the Bosch cloud. If the cloud is unreachable, new sessions cannot be opened and streams will fail. Existing sessions may continue until they expire.

Can I use this with 2nd generation Bosch Eyes cameras?

The plugin was developed and tested with 1st generation indoor and outdoor cameras. 2nd generation cameras may use a different API — untested.
Since Bosch Smart Camera App is easy to use the purpose of this plugin is *just to display the video in Apple home w/o the need of opening the Bosch app*.

Does motion detection work?

A motion sensor accessory is registered in HomeKit but always reports inactive. Real motion events would require a Bosch push/webhook integration, which is not currently implemented.

Is my password stored anywhere?

No. The plugin uses browser-based OAuth2 (PKCE). Your Bosch password is entered directly on the Bosch login page and never touches Homebridge or this plugin. Only OAuth tokens are stored locally.

The stream works but Apple Home shows "No Response"

Wait 10–15 seconds after Homebridge restart. If the issue persists, check that ffmpeg is reachable and that the camera's LAN IP is accessible from the Homebridge host.

