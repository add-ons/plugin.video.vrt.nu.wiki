## Visual improvements
- ~Add logo/description for the main menu items (A-Z, Categories, Live TV, Most recent)~
  [#73](https://github.com/pietje666/plugin.video.vrt.nu/pull/73)
- ~Keep static order in main menu (not sorted alphabetically)~
  [#80](https://github.com/pietje666/plugin.video.vrt.nu/pull/80)
- ~Set correct Menu listing/Directory content type (so context menu fits content)~
  [#81](https://github.com/pietje666/plugin.video.vrt.nu/pull/81)
- Add overlay directory icons for main menu and live menu
- ~Show Menu listing/Directory fanart~
  [#82](https://github.com/pietje666/plugin.video.vrt.nu/pull/82)
  - Use TV show fanart for season/episode listing
  - Use TV show group fanart as fanart (background) for episode listing
  - ~Use Category fanart for program listing~ *Confusing*
- ~Indicate in plot geo-blocked content~
  [#86](https://github.com/pietje666/plugin.video.vrt.nu/pull/82)
- ~Indicate in plot when content is disappearing the next 3 months~
  [#86](https://github.com/pietje666/plugin.video.vrt.nu/pull/82)
- Add support for NOT_AVAILABLE_YET episodes (greyed out)
- ~When Live TV channel is added to favourites, use text-logo (instead of screenshot)~
  [#84](https://github.com/pietje666/plugin.video.vrt.nu/pull/84)
- ~Go back to using VRT channel logos for live streams~
  [#106](https://github.com/pietje666/plugin.video.vrt.nu/issues/106)
## New menu items
- Add a **Channels** menu item (with channels/brands: Eén, Canvas, Ketnet Junior, Ketnet, Radio 1, Studio Brussel, MNM)
- Add a **Search** menu item
- Add a **Popular content** menu item (like is visible on https://www.vrt.be/vrtnu/)
- Add a **Recommended for you** menu item (like is visible on https://www.vrt.be/vrtnu/)
- Add a **Last chance watching** menu item for content that is disappearing soon
## Live channels
- See [live channels](https://services.vrt.be/videoplayer/r/live.json)
  - What is the purpose of the *geo* streams? Redundancy or geo-blocking ? (live-aka.vrtcdn.be vs live-b.lwc.vrtcdn.be)
  - Should we have a toggle for this or fallback mechanism ? 
- Add [Nieuws stream](https://live-aka.vrtcdn.be/groupa/live/3fb07b82-f3a3-4c93-8c26-6ac0d4588c2e/live.isml/.m3u8)
- Add [Journaal stream](https://live-aka.vrtcdn.be/groupa/live/5c84cb7c-c801-487d-bccc-b8d84d5538c1/live.isml/.m3u8)
- Add [Sporza live stream](https://live-vrt.akamaized.net/groupa/live/7d5f0e4a-3429-4861-91d4-aa3229d7ad7b/live_aes.isml/.m3u8)
- Add Ketnet Junior live stream
- Add [MNM live stream](https://live-aka.vrtcdn.be/groupa/live/bac277a1-306d-44a0-8e2e-e5b9c07fa270/live.isml/.m3u8)
- Add [Studio Brussel live stream](https://live-aka.vrtcdn.be/groupb/live/0f394a26-c87d-475e-8590-e9c6e79b28d9/live.isml/.m3u8)
## Features
- **Move away completely from web scraping!**
- ~Add full proxy support (currently everything using Requests is not proxied)~
  [#87](https://github.com/pietje666/plugin.video.vrt.nu/pull/87)
- Multi-page in **Recent** listing
- Add official VRT Youtube channels for VRT, VRTNWS, Ketnet, etc. (like the SRF.ch addon)
- Add addon-specific proxy support or disable global proxy settings
- Add radio channels (wouldn't be a video plugin anymore, maybe have 2 plugins?)
- Could addons be added to the settings list of startup window?