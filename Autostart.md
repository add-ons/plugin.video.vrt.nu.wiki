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

Add the statements below to this *autoexec.py* file.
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

## More information
- [Autoexec.py on Kodi website](https://kodi.wiki/view/Autoexec.py)