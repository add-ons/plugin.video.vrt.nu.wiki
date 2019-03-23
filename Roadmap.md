## Documentation
- ~Document how to automatically start VRT.NU addon when Kodi starts (see [#38](https://github.com/pietje666/plugin.video.vrt.nu/issues/38))~
- Document how to troubleshoot issues (enabling debug logging etc.)
- ~Document how to get Widevine working for 720p live streams~
- ~Document proxy caching for schools~

## Refactor codebase
- Maybe we can add docstrings to everything first?
- ~Can we move our code out of *resources/lib* ?~
- Probably easiest if we sit together to discuss refactoring codebase first?
- Add more unit tests
  - Test everything (that doesn't require credentials) automatically
  - Test with credentials (either from Kodi, or stored in a private file)