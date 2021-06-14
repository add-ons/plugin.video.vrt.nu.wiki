*The English translation is available at [[DRM]].*

# Afspelen met DRM activeren in de VRT NU add-on
*Beschikbaar vanaf v1.5.0*

**Dit werkt normaal vanzelf op Kodi v17 (Krypton) en Kodi v18 (Leia).**

Sommige streams op VRT NU zijn DRM-beschermd, inclusief de 720p live tv streams. VRT NU maakt gebruik van een multi-DRM-oplossing van het bedrijf Vualto om DRM-beschermde inhoud op verschillende toestellen te kunnen aanbieden.

## Mechanisme
De VRT NU add-on gebruikt de **script.module.inputstreamhelper** plugin voor het afspelen van DRM-beschermde streams. Deze plugin wordt automatisch geïnstalleerd bij het installeren van de VRT NU add-on. Van zodra een DRM-beschermde stream wordt afgespeeld, zal er gevraagd worden om de noodzakelijke Widevine CDM library af te halen, uit te pakken en te installeren. Van zodra dit is gebeurd, zal de stream automatisch beginnen afspelen.

Af en toe zal deze plugin ook controleren of je de laatste versie hebt, en vragen om de versie bij te werken indien nodig.

## Activeren van 720p of 1080p HD kwaliteit live tv streams
Zie [[HD kwaliteit]] voor instructies om 720p of 1080p HD kwaliteit te activeren.

## Bijkomende informatie
- [VUALTO DRM documentatie](https://docs.vualto.com/projects/vudrm/en/latest/) [(download in PDF-formaat)](https://readthedocs.com/projects/vualto-vudrm-public-docs/downloads/pdf/latest/)
- [The script.module.inputstreamhelper project](https://github.com/emilsvennesson/script.module.inputstreamhelper)