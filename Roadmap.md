## Documentation
- ~Document how to automatically start VRT.NU addon when Kodi starts (see [#38](https://github.com/pietje666/plugin.video.vrt.nu/issues/38))~
- Document how to troubleshoot issues (enabling debug logging etc.)
- ~Document how to get Widevine working for 720p live streams~
- ~Document proxy caching for schools~

## Refactor codebase
- Maybe we can add docstrings to everything first?
- Can we move our code out of *resources/lib* ?
- Probably easiest if we sit together to discuss refactoring codebase first?
- Add more unit tests
  - Test everything (that doesn't require credentials) automatically
  - Test with credentials (either from Kodi, or stored in a private file)

## Restructure tree (Phase 1)
- Move *plugin.video.vrt.nu/vrtnutests/* into *test/*
  - This moves the tests outside of the codebase (since we don't need to package those)
  - Also makes it easier to test our codebase (while excluding tests)
- Move *plugin.video.vrt.nu/lib/resources/** into *plugin.video.vrt.nu/*
  - This moves our own classes into a cleaner namespace, and is easier to develop IMO
- Rename *plugin.video.vrt.nu.packagemaker/* into *packagemaker/*
  - I find it confusing that it appears as a plugin, which it is not

This would bring us from:
```tree
.
|-- plugin.video.vrt.nu
|   |-- resources
|   |   |-- language
|   |   |   |-- resource.language.en_gb
|   |   |   `-- resource.language.nl_nl
|   |   |-- lib
|   |   |   |-- helperobjects
|   |   |   |-- kodiwrappers
|   |   |   `-- vrtplayer
|   |   `-- media
|   `-- vrtnutests
|       `-- examples
`-- plugin.video.vrt.nu.packagemaker
```
to:
```tree
.
|-- packagemaker
|-- plugin.video.vrt.nu
|   |-- lib
|   |   |-- helperobjects
|   |   |-- kodiwrappers
|   |   `-- vrtplayer
|   `-- resources
|       |-- language
|       |   |-- resource.language.en_gb
|       |   `-- resource.language.nl_nl
|       `-- media
`-- test
```