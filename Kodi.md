# Kodi development
Our vision on improving this project is that we want to fix/improve upstream to create a better add-on.
In this light we have contributed to other projects, like **inputstreamhelper**, **inputstream.adaptive**, **kodi-six**, **routing** and **skin.estuary**.

But we are also bound to limitations in Kodi or Kodi's add-on interface that we would like to see improved.

## Kodi Plugin API shortcomings
### General
- Would be nice if e.g. Live TV or Radio streams could be added/registered in the TV/Radio Kodi menus
  (e.g. directly into a Live TV stream, today's TV guide or recently added videos)
  See [#209](https://github.com/pietje666/plugin.video.vrt.nu/issues/209)
- We would like to register add-on calls to the autostart selection menu so users can boot into add-on functionality
  (See [this comment](https://github.com/pietje666/plugin.video.vrt.nu/issues/38#issuecomment-439734827) and [[Automation]])
- Support for non-blocking spaces (&amp;nbsp;) in Kodi formatted text (to avoid splitting multi-word strings)
- Current add-on design is old/broken, restarting the script for every menu-call is not very efficient
  - uselanguageinvoker is mostly a hack
- Various metadata-options are missing for TV (video) or Radio (music) channels, and custom metadata would be nice
  - So we can e.g. add a permalink to the Information pane, or provide additional information (Genres, Brands, etc.)
- Kodi does not have a solution for localized day-of-the-week or month strings
  - JEOS (Just Enough OS) solutions, like LibreELEC, do not offer full localization so this needs to come from Kodi
    [#224](https://github.com/pietje666/plugin.video.vrt.nu/pull/224)
- Emoji support would be nice for e.g. having a lock sign for Geo-blocked content
- Changing a view back to *Sort by Default* doesn't take effect
    [#382](https://github.com/pietje666/plugin.video.vrt.nu/issues/382)
    [xbmc#16370](https://github.com/xbmc/xbmc/issues/16370)

### Add-on API
- Impossible to set the menu list sort order default (ascending/descending)
  - There is a JSONRPC call to influence this, but we would like to change the default and leave it up to the user
- Not possible to set the cursor to a specific menu item by default (e.g. to "Today" in TV guide)
- Fanart does not work on ".." (Parent directory) while visually that looks better
  - Would be nice if it would be possible to set a default fanart, thumbnail or icon for the container which is inherited
- The `setContent` interface is confusing and inadequate
- There is no way to enforce bandwidth-limitation from an add-on (e.g. Setting network.bandwidth on a ListItem)
  - This only works for InputStream Adaptive (inputstream.adaptive.max_bandwidth)
- It would be nice if translation would work using **msgid** (string) instead of **msgctxt** (number)
  - Doing it like that would make our source code more readable as it would not be littered with numbers
- Make help-entries work in add-on Settings pages, like how it works for Kodi Settings page
  - This already works when using the XML-based settings (included in Leia and newer)
    (See https://github.com/xbmc/xbmc/blob/master/system/settings/linux.xml)
- When ordering TV shows by Name or by Episode it should be showing season+episode, like in local listings
  [#xbmc/16371](https://github.com/xbmc/xbmc/issues/16371)
  - It should also include the duration in this listing

### Documentation
- A lot of the documentation is incomplete
  - e.g. xbmcaddon getSettings() does not specify what happens if a setting is nonexisting (hint: it returns an empty string)
- The documentation ought to be hosted in a repository so it's easy to fix and update