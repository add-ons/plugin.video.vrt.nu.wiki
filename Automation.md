# How to enable autostart for the VRT.NU addon

## Starting the addon automatically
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
- For the **A-Z** listing, use `action=listingaztvshows`
- For the **Categories** listing, use: `action=listingcategories`
- For the **Live TV** listing, use: `action=listinglive`
- For the **Recently added** listing, use `action=listingepisode&video_url=recent`
- For a specific TV show listing, use: `action=listingcategorytvshows&video_url=<video>`
- For a specific Episode listing, use: `action=listingepisode&video_url=<video>`
- To play a video, use: `action=play&video_url=<video>&video_id=<id>&publication_id=<id>`

## Related information
- [Autoexec.py on Kodi website](https://kodi.wiki/view/Autoexec.py)

# Automating Kodi

## Playing the latest episode of a tvshow
We implemented a function that plays the latest episode of a tvshow or program.
You can call this function through the [Kodi JSON-RPC API](https://kodi.wiki/?title=JSON-RPC_API)

For instance with curl:
```
curl -X POST -H "content-type:application/json" http://localhost:8080/jsonrpc -d '{"jsonrpc": "2.0", "method": "Player.Open", "params":{"item": {"file" : "plugin://plugin.video.vrt.nu/?action=playlatestepisode&tvshow=het-journaal" }}, "id" : "1"}'
```

You can call this method with every tvshow on VRT NU. You can find tvshow names in the VRT NU URLs.
For instance:
- De Columbus: https://www.vrt.be/vrtnu/a-z/de-columbus/2/de-columbus-s2a6/

The tv show name is the part right after `/a-z/`, in this case `de-columbus`

## Related information
- [The Kodi JSON-RPC API](https://kodi.wiki/?title=JSON-RPC_API)
- [Example using Home Automation](https://github.com/pietje666/plugin.video.vrt.nu/issues/293#issuecomment-500122864)