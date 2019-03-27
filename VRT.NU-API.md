# VRT.NU API documentation
*A lot of the information below was discovered by testing. The original discussion leading up to this is available in [PR #57](https://github.com/pietje666/plugin.video.vrt.nu/issues/57).*

The VRT is using some kind of ElasticSearch instance. This can be discovered from [inducing an error](https://search.vrt.be/search?facets[programUrl]=test&facets[programUrl]=test).

This public API seems limited, like shown here: https://www.vrt.be/etc/clientlibs/components/search.js

## Domains
The VRT.NU API is using the following domains:
- search.vrt.be
- vrtnu-api.vrt.be (Reverse proxy for search.vrt.be)

It is probably better to use the **vrtnu-api.vrt.be** for all requests.

## Search API
The Search API gives access to all program info, e.g. https://search.vrt.be/search?q=waes

### Category listing
- https://search.vrt.be/search?size=150&facets[categories]=docu

### Program listing
- List specific item by programName: https://search.vrt.be/search?size=150&facets[programName]=ademloos
- List specific item by programUrl: https://search.vrt.be/search?size=150&facets[programUrl]=//www.vrt.be/vrtnu/a-z/ademloos/

### Recent listing
- List 50 most recent episodes from ketnet: https://vrtnu-api.vrt.be/search?i=video&size=50&facets[transcodingStatus]=AVAILABLE&facets[brands]=ketnet

### Dotted notation
You can use dot notation in facets to navigate a level deeper in the JSON data:
- https://vrtnu-api.vrt.be/search?i=video&facets[programTags.title]=Kinderen

## Suggest API
The Suggest API gives access to short program info, e.g. https://search.vrt.be/suggest?q=waes

### A-Z listing
- Example A-Z listing: https://search.vrt.be/suggest?facets[transcodingStatus]=AVAILABLE
- Used A-Z listing: https://vrtnu-api.vrt.be/suggest?facets[transcodingStatus]=AVAILABLE

### Category listing
- List all items for **docu**: https://search.vrt.be/suggest?facets[categories]=docu
- Program list by category: https://vrtnu-api.vrt.be/suggest?facets[categories]=humor

### Episode listing
- Detect multiple seasons by facets/buckets in episode list: https://vrtnu-api.vrt.be/search?i=video&size=150&facets[programUrl]=//www.vrt.be/vrtnu/a-z/fc-de-kampioenen/
- List episodes by season: https://vrtnu-api.vrt.be/search?i=video&size=150&facets[programUrl]=//www.vrt.be/vrtnu/a-z/fc-de-kampioenen/&facets[seasonTitle]=2

## Screenshot API
- Channel screenshot: https://vrtnu-api.vrt.be/screenshots/een.jpg