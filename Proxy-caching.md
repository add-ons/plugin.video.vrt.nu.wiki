# How to configure a Proxy cache
Some organizations (e.g. schools) may want to cache specific streams to save on bandwidth.

Just configure your proxy server to proxy only specific domains.
Streaming data for VRT.NU uses the following domains:
- images.vrt.be
- live-cf-vrt.akamaized.net
- ondemand-cf-vrt.akamaized.net

Other domains used:
- api.vuplay.co.uk *(?)*
- media-services-public.vrt.be
- remix-cf-vrt.akamaized.net
- vrtnu-api.vrt.be

## Using a SOCKS proxy
If your organization is using a SOCKS proxy, you need to install the **script.module.pysocks** Kodi library.
On Windows you also need the **script.module.win_inet_pton** Kodi library.