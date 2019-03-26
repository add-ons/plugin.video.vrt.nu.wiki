## Visual improvements
- ~Add logo/description for the main menu items (A-Z, Categories, Live TV, Most recent)~
  [#73](https://github.com/pietje666/plugin.video.vrt.nu/pull/73)
- ~Keep static order in main menu (not sorted alphabetically)~
  [#80](https://github.com/pietje666/plugin.video.vrt.nu/pull/80)
- ~Set correct Menu listing/Directory content type (so context menu fits content)~
  [#81](https://github.com/pietje666/plugin.video.vrt.nu/pull/81)
- Add directory icons for main menu and live menu
- ~Show Menu listing/Directory fanart~
  [#82](https://github.com/pietje666/plugin.video.vrt.nu/pull/82)
  - Use TV show fanart for season/episode listing
  - Use Category fanart for program listing
- ~Indicate in plot geo-blocked content~
  [#86](https://github.com/pietje666/plugin.video.vrt.nu/pull/82)
- ~Indicate in plot when content is disappearing the next 3 months~
  [#86](https://github.com/pietje666/plugin.video.vrt.nu/pull/82)
- Add support for NOT_AVAILABLE_YET episodes (greyed out)
- ~When Live TV channel is added to favourites, use text-logo (instead of screenshot)~
  [#84](https://github.com/pietje666/plugin.video.vrt.nu/pull/84)
- Go back to using VRT channel logos for live streams
## New menu items
- Add a **Channels** menu item (with channels/brands: Eén, Canvas, Ketnet Junior, Ketnet, MNM, Studio Brussel)
- Add a **Search** menu item
- Add a **Popular content** menu item (like is visible on https://www.vrt.be/vrtnu/)
- Add a **Recommended for you** menu item (like is visible on https://www.vrt.be/vrtnu/)
- Add a **Last chance watching** menu item for content that is disappearing soon
## Live channels
- Add Sporza live stream
- Add Ketnet live stream
- Add MNM live stream
- Add Studio Brussel live stream
## Features
- **Move away completely from web scraping!**
- ~Add full proxy support (currently everything using Requests is not proxied)~
  [#87](https://github.com/pietje666/plugin.video.vrt.nu/pull/87)
- Add addon-specific proxy support or disable global proxy settings
- Use [script.module.routing](https://github.com/tamland/kodi-plugin-routing) to make code easier to navigate (see: https://github.com/jelly/plugin.video.fosdem/blob/master/addon.py#L56)
- Improve logging messages
  - Currently some log messages as NOTICE don't make any sense to end-users (should be using INFO or DEBUG)
  - Make an overview of what needs to be logged as ERROR, NOTICE, INFO or DEBUG
    - Specific valuable information to end-users as NOTICE (e.g. all accessed URLs and their usage!)
    - INFO should be everything that could be useful but would be too much information (e.g. Proxy info, DRM, ?)
    - DEBUG is everything requires an understanding of the code (e.g. token cache, etc.)
- Would be useful to easily get to the current/last stream played (for debugging purposes)
- Add radio channels (wouldn't be a video plugin anymore, maybe have 2 plugins?)
- Could addons be added to the settings list of startup window?