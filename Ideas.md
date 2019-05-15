We welcome others to contribute or help out with any of the below ideas.
If you have more ideas, feel free to add them here, or discuss them in a [GitHub issue](https://github.com/pietje666/plugin.video.vrt.nu/issues/new?template=propose_feature.md).

## Visual improvements
- ~Add logo/description for the main menu items (A-Z, Categories, Live TV, Most recent)~
  [#73](https://github.com/pietje666/plugin.video.vrt.nu/pull/73)
- ~Keep static order in main menu (not sorted alphabetically)~
  [#80](https://github.com/pietje666/plugin.video.vrt.nu/pull/80)
- ~Set correct Menu listing/Directory content type (so context menu fits content)~
  [#81](https://github.com/pietje666/plugin.video.vrt.nu/pull/81)
- ~Show Menu listing/Directory fanart~
  [#82](https://github.com/pietje666/plugin.video.vrt.nu/pull/82)
  - ~Use TV show group thumbnail as background and fanart for season listing~
    [#115](https://github.com/pietje666/plugin.video.vrt.nu/pull/115)
  - ~Show a different thumbnail (background) and fanart for episodes~
    [#115](https://github.com/pietje666/plugin.video.vrt.nu/pull/115)
  - ~Use Category fanart for program listing~ *(confusing)*
- ~Indicate in plot geo-blocked content~
  [#86](https://github.com/pietje666/plugin.video.vrt.nu/pull/82)
- ~Indicate in plot when content is disappearing the next 3 months~
  [#86](https://github.com/pietje666/plugin.video.vrt.nu/pull/82)
- ~When Live TV channel is added to favourites, use text-logo (instead of screenshot)~
  [#84](https://github.com/pietje666/plugin.video.vrt.nu/pull/84)
- ~Go back to using VRT channel logos for live streams~
  [#106](https://github.com/pietje666/plugin.video.vrt.nu/issues/106)
- ~Add plugin screenshots~
  [#108](https://github.com/pietje666/plugin.video.vrt.nu/issues/108)
- ~Reload TV guide page after watching episode from TV guide (so it updates with newer episodes)~
- ~Include [Kodi White Studio Icons](https://kodi.tv/addon/image-collections/studio-icons-white) as dependency~
  [#171](https://github.com/pietje666/plugin.video.vrt.nu/issues/171)
- ~Multi-page in **Recent** listing~
  [#177](https://github.com/pietje666/plugin.video.vrt.nu/pull/177)
- Include **TV-Gids** information into the Live stream listing
  - EPG data available from: https://www.vrt.be/bin/epg/schedule.2019-04-17.json
  - It would be nice if the description of the live stream could show:
    - What show was running before (what you missed) *(greyed out)*
    - What show is running now *(bold)*
    - What show is running next
    - What show(s) are running next *(greyed out)*
- Add *Now on live TV* to the **Most recent** listing if the program is being broadcasted
- Add Live TV channels directly to TV menu using an IPTV PVR addon
  [#209](https://github.com/pietje666/plugin.video.vrt.nu/issues/209)
  - https://tutorial-iptv-xbmc.blogspot.com/2015/07/how-to-add-ij0rd8n-iptv-list-for-kodi.html
- Create permanent links for 'yesterday', 'today' and 'tomorrow' in the tvguide listing
  - This makes it possible to save it to favourites
  - And will ensure the cursor stays on Today even if the TV guide is updated

## New menu items
- ~Add a **TV-Gids** menu item (like on [VRT NU website](https://www.vrt.be/vrtnu/tv-gids/))~
  [#142](https://github.com/pietje666/plugin.video.vrt.nu/issues/142)
- ~Add a **Channels** menu item (with all channels/brands, incl Sporza, Ketnet Junior, etc.)~
  [#178](https://github.com/pietje666/plugin.video.vrt.nu/issues/178)
- ~Add a **Search** menu item~
  [#206](https://github.com/pietje666/plugin.video.vrt.nu/issues/206)
  - Show TV show listing, and if you click through, show the programs that matched the search query
  - Sort by score
  - Store previous search queries
  - ~Highlight keywords (see &highlight=true) and support &lt;em&gt;~
    [#229](https://github.com/pietje666/plugin.video.vrt.nu/issues/229)
- ~Add a **My programs** menu item~
  [#181](https://github.com/pietje666/plugin.video.vrt.nu/issues/181)
  [#213](https://github.com/pietje666/plugin.video.vrt.nu/issues/213)
  - ~Allow the user to follow and unfollow programs using a context-menu~
  - ~Synchronize the VRT NU follow list with our own cached copy~
  - Add ~**A-Z**, **Recent**,~ **Last chance** and **TV guide** submenu item
  - Highlight followed programs in normal A-Z and Recent listings
- Add a **Last chance watching**/**Soon to disappear** menu item
- Add a **Popular content** menu item (like on [VRT NU website](https://www.vrt.be/vrtnu/))
- Add a **Recommended for you** menu item (like on [VRT NU website](https://www.vrt.be/vrtnu/))

## Settings
- ~Add a **Video** setting to influence the stream bandwidth (inputstream.adaptive) for this plugin~
  [#172](https://github.com/pietje666/plugin.video.vrt.nu/issues/172)
- ~Add a **Debug** option to install or go to the **inputstream.adaptive** settings~
  [#190](https://github.com/pietje666/plugin.video.vrt.nu/issues/190)
- ~Add a **Debug** option to clear tokens~
  [#190](https://github.com/pietje666/plugin.video.vrt.nu/issues/190)
- ~Add a **Debug** log level option~
  [#199](https://github.com/pietje666/plugin.video.vrt.nu/issues/199)
- Add a **Debug** option to install Widevine
- Add a **Radio** option to install or go to **plugin.audio.vrt.radio**
- Add option to configure cache TTL (Favorites, AZ-listing, Categories)
- Add brand/channel selection for Recent items (currently Ketnet and Ketnet Junior are filtered out)

## Features
- ~Do not rely on web scraping only~
  [#57](https://github.com/pietje666/plugin.video.vrt.nu/issues/57)
  - ~For categories listings we implemented a hard-coded list as a fallback~
    [#161](https://github.com/pietje666/plugin.video.vrt.nu/issues/161)
  - ~For live stream support we implemented a hard-coded fallback mechanism~
    [#168](https://github.com/pietje666/plugin.video.vrt.nu/issues/168)
- ~Add full proxy support~
  [#87](https://github.com/pietje666/plugin.video.vrt.nu/pull/87)
- ~Add radio channels~
  [#162](https://github.com/pietje666/plugin.video.vrt.nu/pull/162)
  - See **[plugin.audio.vrt.radio](https://github.com/dagwieers/plugin.audio.vrt.radio)**
- ~Add Studio Brussel and MNM live stream~
  [#166](https://github.com/pietje666/plugin.video.vrt.nu/issues/166)
- ~Add Sporza live stream *(No longer works, maybe only when sport events like WK, EK or Olympics?)*~
  [#170](https://github.com/pietje666/plugin.video.vrt.nu/issues/170)
  - See [this comment](https://github.com/pietje666/plugin.video.vrt.nu/issues/21#issuecomment-397886222)
- ~Add support for bandwidth-based stream selection (inputstream.adaptive)~
  [#172](https://github.com/pietje666/plugin.video.vrt.nu/issues/172)
- ~Add Ketnet Junior live stream~
  [#208](https://github.com/pietje666/plugin.video.vrt.nu/issues/208)
- Cache AZ-listing and Category-listing intelligently (like Favorites)
- Create automated repositories for our plugins
  [#183](https://github.com/pietje666/plugin.video.vrt.nu/issues/183)
- Add official VRT Youtube channels for VRT, VRTNWS, Ketnet, etc. (like the [SRF.ch addon](https://github.com/goggle/plugin.video.srfplaytv))
- Add additional content from VRT website
  [#127](https://github.com/pietje666/plugin.video.vrt.nu/issues/127)
- Integrate with IMDB or TVDB data to augment existing metadata

## Wishlist
- Skip to (or select) first item in the menu (not the parent folder item *..*)
  - Documented in [[Kodi settings]], parent folder items cannot have fanart at this time

## Kodi Plugin API shortcomings
- Emoji support would be nice for e.g. having a lock sign for Geo-blocked content
- Impossible to set the menu list sort order default (ascending/descending)
- Not possible to set the cursor to a specific menu item by default (e.g. to "Today" in TV guide)
- Fanart does not work on ".." (Parent directory) while visually that looks better
- Add overlay directory icons for main menu and live menu *(don't work)*
- The `setContent` interface is confusing and inadequate
- Would be nice if e.g. Live TV or Radio streams could be added/registered in the TV/Radio Kodi menus
  (e.g. directly into a Live TV stream, today's TV guide or recently added videos)
- Current design is old/broken, restarting the script for every menu-call is not very efficient
- We would like to register addon-calls to the autostart selection menu so users can boot into addon-functionality
  (See [this comment](https://github.com/pietje666/plugin.video.vrt.nu/issues/38#issuecomment-439734827))
- Support for non-blocking spaces (&amp;nbsp;) in Kodi formatted text (to avoid splitting strings)
- There is no way to enforce bandwidth-limitation from an addon (Setting network.bandwidth on a ListItem)
  - This only works for InputStream Adaptive (inputstream.adaptive.max_bandwidth)
- Various metadata-options are missing for TV (video) or Radio (music) channels, and custom metadata would be nice
  - So we can e.g. add a permalink to the Information pane, or provide additional information (Genres, Brands, etc.)
- Kodi does not have a solution for localized day-of-the-week or month strings
  - JEOS (Just Enough OS) solutions, like LibreELEC, do not offer full localization so this needs to come from Kodi
    [#224](https://github.com/pietje666/plugin.video.vrt.nu/pull/224)
- It would be nice if translation would work using **msgid** instead of **msgctxt**
  - Doing it like that would make our source code more readable as it would not be littered with numbers