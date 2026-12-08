# EWRIX

![EWRIX brand](assets/branding/ewrix-wordmark.svg)

**Your cinema. Your cloud.**

The editable vector brand masters are in `assets/branding/`:
- `ewrix-wordmark.svg` — horizontal wordmark for documentation and in-app brand placements.
- `ewrix-app-icon.svg` — square app-icon master artwork. Native PNG icon exports are a separate release task.

EWRIX is a cross-platform media streaming client for connecting to a Jellyfin server and watching your personal movie and series library on iOS and Android. EWRIX is built on the Streamyfin open-source project.

## Product direction

- A cinematic, dark-first viewing experience
- Personal movie and series libraries powered by Jellyfin
- Mobile-first experience for iOS and Android
- Clear EWRIX branding across the app, store assets and documentation

## Current capabilities

The inherited application currently includes Jellyfin connectivity, media browsing and playback, subtitle support, downloads, intro/credit skipping, trickplay previews and selected integrations. Feature availability depends on the connected server, plugins and platform.

## Development

This repository uses Bun and Expo / React Native.

1. Use Node.js 20 or newer.
2. Install Bun.
3. Run `bun install`.
4. Install Xcode for iOS development and Android Studio for Android development.
5. Run `bun run prebuild`.
6. Start a development build with `bun run ios` or `bun run android`.

The project also contains TV-specific targets inherited from upstream; the initial EWRIX release target is iOS and Android.

## Upstream and license

EWRIX is derived from [Streamyfin](https://github.com/streamyfin/streamyfin), which is licensed under **MPL-2.0**. This repository retains the upstream license and notices. Changes to MPL-covered files are made available in this repository in accordance with the license.

EWRIX is an independent project and is not affiliated with or endorsed by the Streamyfin or Jellyfin teams. Jellyfin is a trademark of its respective owners.

## Project

- Repository: https://github.com/Dxdiagx/streamyfin
- Development branch: `dxdiagx/development`

