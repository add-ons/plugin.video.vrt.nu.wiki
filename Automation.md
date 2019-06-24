## Jumping to the addon browser on startup
[We added a feature to Kodi](https://github.com/xbmc/xbmc/pull/16297) to allow to automatically start in Kodi's Add-on browser so that you can find the VRT NU addon immediately at your fingertips, or to start directly into the Favourites menu. When this functionality becomes available we cannot say.

## Starting the add-on automatically on startup
You can make Kodi perform actions on startup by creating an *autoexec.py* file in your Kodi userdata directory.

On a typical Linux system this path would be:
- *~/.kodi/userdata/autoexec.py*

On a typical Windows system this path would be:
- *C:\Users\your-user\AppData\Roaming\Kodi\userdata\autoexec.py*
- *%AppData%\Roaming\Kodi\userdata\autoexec.py*

Add the statements below to this *autoexec.py* file.
```python
import xbmc
xbmc.executebuiltin('XBMC.RunAddon(plugin.video.vrt.nu)')
```

## Starting within a menu
You can also go directly inside one of the menus, by specifying an action:
```python
import xbmc
xbmc.executebuiltin('XBMC.RunAddon(plugin.video.vrt.nu,action=listinglive)')
```

Possible actions include:

|**Interface**           |**Action**                                                         |
|:-----------------------|:------------------------------------------------------------------|
|MAIN MENU               |*&lt;no action&gt;*                                                |
|**My programs**         |`action=favorites`                                                 |
|My A-Z                  |`action=listingaztvshows&use_favorites=true`                       |
|My recently added       |`action=listingrecent&use_favorites=true`                          |
|My soon offline         |`action=listingoffline&use_favorites=true`                         |
|**A-Z**                 |`action=listingaztvshows`                                          |
|Episode listing         |`action=listingepisodes&video_url=<path>`                          |
|All episode listings    |`action=listingallepisodes&video_url=<path>`                       |
|**Categories**          |`action=listingcategories`                                         |
|Category tv-show listing|`action=listingcategorytvshows&category=<category>`                |
|**Channels**            |`action=listingchannels`                                           |
|Channel tv-show listing |`action=listingchannels&channel=<channel>`                         |
|**Live TV**             |`action=listinglive`                                               |
|**Recently added**      |`action=listingrecent`                                             |
|**Soon offline**        |`action=listingoffline`                                            |
|**TV guide**            |`action=listingtvguide`                                            |
|TV guide channel menu   |`action=listingtvguide&date=YYYY-MM-DD`                            |
|TV guide listing        |`action=listingtvguide&date=YYYY-MM-DD&channel=<channel>`          |
|Today's TV guide        |`action=listingtvguide&date=today`                                 |
|Tomorrow's TV guide     |`action=listingtvguide&date=tomorrow`                              |
|**Search**              |`action=search`                                                    |
|Search results          |`action=search&query=<keywords>`                                   |
|Play a video            |`action=play&video_url=<video>&video_id=<id>&publication_id=<id>`  |
|Play the latest episode |`action=playlatestepisode&tvshow=<tvshow>`                         |


## Playing the latest episode of a tv show
We implemented a function that plays the latest episode of a tv show or program.
You can call this function through the [Kodi JSON-RPC API](https://kodi.wiki/?title=JSON-RPC_API)

For instance with curl:
```
curl -X POST -H "content-type:application/json" http://localhost:8080/jsonrpc -d '{"jsonrpc": "2.0", "method": "Player.Open", "params":{"item": {"file" : "plugin://plugin.video.vrt.nu/?action=playlatestepisode&tvshow=het-journaal" }}, "id" : "1"}'
```

You can call this method with every tv show on VRT NU. You can find tv show names in the VRT NU URLs.
For instance:
- De Columbus: https://www.vrt.be/vrtnu/a-z/de-columbus/2/de-columbus-s2a6/

The tv show name is the part right after `/a-z/`, in this case `de-columbus`

## Related information
- [Autoexec.py on Kodi website](https://kodi.wiki/view/Autoexec.py)
- [The Kodi JSON-RPC API](https://kodi.wiki/?title=JSON-RPC_API)
- [Example using Home Automation](https://github.com/pietje666/plugin.video.vrt.nu/issues/293#issuecomment-500122864)