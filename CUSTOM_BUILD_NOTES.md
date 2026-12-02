# OpenStream Custom – development notes

This is an initial source customization based on OpenStream 2.3.

## Implemented in this increment
- Download quality cap choices now expose only 1080p, 1440p, and 2160p in the app settings and related controls.
- Existing default remains 1080p.

## Important quality behavior
The existing download resolver treats this value as a **maximum** rendition height, not a minimum. If a provider has no rendition at or below the selected cap, the existing resolver can fall back to a smaller rendition. Therefore this increment does not yet guarantee a hard 1080p minimum. A later change must add an explicit minimum-height policy and a clear “no 1080p+ source available” result instead of silently downloading a lower resolution.

## Not yet implemented
- Catppuccin theme presets and Liquid Glass styling.
- Configurable simultaneous download concurrency.
- Server health checks / automatic fallback across equivalent providers.
- Dedicated season/episode offline-library screen redesign.
- iOS/iPadOS client (the supplied project is Android-native).

## Build status
Not compiled in this environment. A successful Gradle build and device test are still required before installing an APK.
