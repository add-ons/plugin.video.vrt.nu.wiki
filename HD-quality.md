# How to enable 720p HD quality
Unfortunately most content hosted by VRT NU is only provided in SD quality (max 540p).

One exception are the Live TV streams, they are available in HD quality (max 720p) but requires DRM support.

## Enable DRM support
Ensure that [[DRM]] is enabled:

> **Settings - VRT NU** » **Video** » **Use DRM for 720p HD-quality livestreams**

## Configure InputStream Adaptive
Ensure that InputStream Adaptive is ignoring your display's resolution:

> **Settings - InputStream Adaptive** » **General** » **Ignore Display Resolution**

*(Due to a bug in InputStream Adaptive, you may also need to set **Max. Resolution general decoder** to **1080p** or **Max**)*

## Disable any artificial bandwidth limitations
If you have [[bandwidth]] limitation enabled in Kodi, this will affect proper playback of HD quality streams.

> **Settings** » **System** » **Internet access** » **Internet connection bandwidth limitation**

720p HD quality requires about 3584 kbps bandwidth for streaming.