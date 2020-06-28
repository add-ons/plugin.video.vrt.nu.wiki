*The English translation is available at [[Proxy usage]].*

# Proxy ondersteuning
*Beschikbaar vanaf v1.7.0*

## Je proxy instellen
De VRT NU Kodi add-on ondersteunt de globale proxy configuratie instellingen van Kodi. Je kan je proxy configureren in Kodi via:

> **Instellingen** » **Systeem** » **Internet toegang** » **Gebruik een proxy server**

Voor de meeste gebruikers van de VRT NU add-on is een proxy server nutteloos, maar in sommige organisaties kan je enkel op het Internet door het gebruik van een proxy server.


### Het gebruik van een SOCKS proxy
Als je organisatie het gebruik van een SOCKS proxy verplicht, dan moet je de **script.module.pysocks** Kodi library installeren.

Op Windows heb je ook de **script.module.win_inet_pton** Kodi library nodig om dit te gebruiken.


## Een eigen proxy cache configureren
Sommige organisaties (bijvoorbeeld scholen) willen mogelijk een proxy cache gebruiken om bandbreedte te besparen. Omdat (bijna) alle HTTP access gebruik maakt van SSL, heb je speciale infrastructuur nodig (en PKI) om dit te doen werken. Een gewone proxy gebruiken zal niet werken.

De volgende domeinen worden gebruik door het VRT nu platform.
- images.vrt.be
- live-cf-vrt.akamaized.net
- ondemand-cf-vrt.akamaized.net

Andere domeinen die gebruikt worden:
- api.vuplay.co.uk *(?)*
- media-services-public.vrt.be
- remix-cf-vrt.akamaized.net
- token.vrt.be
- video-user-data.vrt.be
- vrtnu-api.vrt.be