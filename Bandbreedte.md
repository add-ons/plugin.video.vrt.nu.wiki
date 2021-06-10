*The English translation is available at [[Bandwidth]].*

# Bandbreedtebeperking
*Beschikbaar in v1.10.0*

Ongewijzigd beperkt de VRT NU add-on de bandbreedte (het Internet gebruik) niet en selecteert de stream met de beste kwaliteit. Doch in sommige situaties is het beperken van de bandbreedte nuttig of noodzakelijk om een lagere kwaliteit te krijgen.


## Instellen van een lagere bandbreedte in Kodi
Je kan je bandbreedte beperken in Kodi globaal, dit kan via de volgende Kodi instelling:

> **Instellingen** » **Systeem** » **Internettoegang** » **Bandbreedte internetverbinding beperken**

***OPGELET**: Niet alle add-ons houden zich aan de globale Kodi instellingen, maar de VRT NU add-on doet dit wél.*


## Instellen van een lagere bandbreedte in de VRT NU add-on
Als je enkel de bandbreedte wil beperken voor VRT NU streams, dan kan je de volgende add-on instelling gebruiken:

> **Instellingen - VRT NU** » **Afspelen** » **Maximale bandbreedte (in kbps)**


## Bandbreedte vs stream kwaliteit
Wanneer je de bandbreedte beperkt heeft dit invloed op de kwaliteit van de streams.
Op welke manier dit wordt beïnvloed hangt af van het gebruikte streamformaat (codec en encoding opties).

De volgende lijst is gemaakt door te kijken naar een stream manifest, je situatie kan anders zijn.

|**Bandbreedtebeperking**|**Formaat**|**Kwaliteit**|**Opmerking**                                     |
|:----------------------:|----------:|:------------|:-------------------------------------------------|
|256 kbps                |234p       |416x234      |                                                  |
|512 kbps                |270p       |480x270      |                                                  |
|1024 kbps               |360p       |640x360      |                                                  |
|1536 kbps               |432p       |768x432      |                                                  |
|2048 kbps               |540p       |960x540      |*Maximum voor de meeste VRT NU streams*           |
|3072 kbps               |720p       |1280x720     |*Enkel voor live tv streams, zie [[HD kwaliteit]]*|
|5120 kbps               |1080p      |1920x1080    |*VRT NU biedt (nog) geen 1080p HD streams aan*    |