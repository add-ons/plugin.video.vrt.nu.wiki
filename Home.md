This is the collaboration space for the VRT.NU Kodi Addon.

## Documentation
- Document how to automatically start VRT.NU addon when Kodi starts (see [#38](https://github.com/pietje666/plugin.video.vrt.nu/issues/38))
- Document how to troubleshoot issues (enabling debug logging etc.)
- Document how to get Widevine working for 720p live streams
- Document proxy caching for schools

## Refactor codebase
- Maybe we can add docstrings to everything first?
- Probably easiest if we sit together to discuss this first?
- Add more integration tests

## Interesting ideas
- Add logo/description for the main menu items (A-Z, Categories, Live TV, Most recent)
- Add category description (just repeat category name)
- Add a "Popular" menu item (like is visible on https://www.vrt.be/vrtnu/)
- Add a "Continue watching" or "Recommended" menu item (like is visible on https://www.vrt.be/vrtnu/)
- Can we have a search ?
- When Live TV channel is added to favourites, use text-logo (not screenshot)
- Add full proxy support (currently everything using Requests is not proxied)
- Add programs per channel/brand (so we have Eén, Canvas, Ketnet Junior, Ketnet, Sporza?)
- Add radio channels (wouldn't be a video plugin anymore, maybe have 2 plugins?)
- Move away completely from web scraping ?
- Content disappears regularly, maybe a menu item "Last chance to watch" could be useful?
- Could addon's be added to the list of startup window? (would be a nice feature)
- Would be useful to easily get to the current/last stream played (for debugging purposes)