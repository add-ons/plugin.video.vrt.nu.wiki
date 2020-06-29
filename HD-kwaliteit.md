*The English translation is available at [[HD quality]].*

# Activeren van 720p HD kwaliteit
Spijtig genoeg zijn de meeste videos van VRT NU enkel in SD kwaliteit (max 540p).
Uitzondering zijn de live tv streams, deze zijn beschikbaar in HD kwaliteit (max 720p).


## Hardware ondersteuning
De 720p HD kwaliteit streaming vraagt meer van je hardware, zowel van je CPU als van je netwerkbandbreedte.
Als het afspelen hapert of er beelden overgeslagen worden, probeer dan een lagere bitstream (zie [[Bandbreedte]]).

Live streams kunnen ook langer duren alvorens ze beginnen te spelen door buffering, en dat beïnvloedt de gebruikservaring.

*Verschillende mensen rapporteerden verschillende gebruikservaringen met een Raspberry Pi, afhankelijk van het model, Kodi versie en netwerkverbinding (vaste kabel of draadloos). Bovendien zelf-reguleert een Raspberry Pi zijn snelheid op bases van stroomverbruik en temperatuur, daarom is het belangrijk om een goede voedingsadapter en voldoende koeling te voorzien. Als aan alle voorwaarden voldaan zijn, algemeen gesproken, zou 720p HD kwaliteit afspelen van VRT NU moeten werken zonder problemen op een Raspberry Pi.*


## InputStream Adaptive instellen
Controleer dat InpustStream Adaptive je bandbreedte of stream kwaliteit niet beperkt:

> **Instellingen - InputStream Adaptive** » **Algemeen** » **Maximum bandbreedte (Bit/s)**

> **Instellingen - InputStream Adaptive** » **Algemeen** » **Maximum resolutie algemene decoder**

> **Instellingen - InputStream Adaptive** » **Algemeen** » **Maximum resolutie beveiligde decoder**

Controleer ook dat je schermresolutie niet genegeerd wordt als ze lager is:

> **Instellingen - InputStream Adaptive** » **Algemeen** » **Negeer schermresolutie**


## Desactiveren van artificiële bandbreedtebeperkingen
Als je enige [[bandbreedtebeperkingen|Bandbreedte]] hebt ingesteld in Kodi, dan kan dit het correct afspelen van HD kwaliteit streams beïnvloeden.

> **Instellingen** » **Systeem** » **Internettoegang** » **Bandbreedte internetverbinding beperken**

> **Instellingen - VRT NU** » **Afspelen** » **Maximum bandbreedte (in kbps)**

*720p HD kwaliteit vereist ongeveer 3584 kbps bandbreedte voor streaming.*


## Activeer DRM ondersteuning
Controleer dat [[DRM]] ingesteld staat als de stream DRM ondersteuning vereist.

> **Instellingen - VRT NU** » **Afspelen** » **Gebruik Widevine DRM _(vereist voor beschermde videos)_**

*Vanaf v1.10.0 is DRM niet langer vereist voor 720p HD kwaliteit met live streams, maar het is mogelijk dat in de toekomst DRM toch opnieuw tijdelijk of definitief nodig zal zijn.*