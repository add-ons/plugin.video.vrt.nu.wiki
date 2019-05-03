## Documentation
- ~Document how to automatically start VRT NU addon when Kodi starts
  (see [#38](https://github.com/pietje666/plugin.video.vrt.nu/issues/38))~
- Document how to troubleshoot issues (enabling debug logging etc.)
- ~Document how to get Widevine working for 720p live streams~
- ~Document proxy caching for schools~

## Refactor codebase
Look at [the v2.0.0 milestone](https://github.com/pietje666/plugin.video.vrt.nu/milestone/1) for more information.
- Maybe we can add docstrings to everything first?
- ~Can we move our code out of *resources/lib* ?~ *(unwanted)*
- ~Restructure source tree to be used as an addon~
  [#102](https://github.com/pietje666/plugin.video.vrt.nu/issues/102)
- Probably easiest if we sit together to discuss refactoring codebase first?
- Add more unit tests
  - Test everything (that doesn't require credentials) automatically
  - Test with credentials (either from Kodi, or stored in a private file)
- Use [script.module.routing](https://github.com/tamland/kodi-plugin-routing) to make code easier to navigate (see: https://github.com/jelly/plugin.video.fosdem/blob/master/addon.py#L56)
- Improve logging messages
  - Currently some log messages as NOTICE don't make any sense to end-users (should be using INFO or DEBUG)
  - Make an overview of what needs to be logged as ERROR, NOTICE, INFO or DEBUG
    - Specific valuable information to end-users as NOTICE (e.g. all accessed URLs and their usage!)
    - INFO should be everything that could be useful but would be too much information (e.g. Proxy info, DRM, ?)
    - DEBUG is everything requires an understanding of the code (e.g. token cache, etc.)
- Would be useful to easily get to the current/last stream played (for debugging purposes)

## Routing support
Currently I foresee the following entry points:
- /category
- /category/&lt;category&gt;
- /channels
- /channels/&lt;channel&gt;
- /play/&lt;url&gt;
- /program *(a-z listing)*
- /program/&lt;program&gt; *(episode listing)*
- /tvguide
- /tvguide/&lt;date&gt;
- /tvguide/&lt;date&gt;/&lt;channel&gt