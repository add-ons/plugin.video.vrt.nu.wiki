# VRT.NU API documentation
*A lot of the information below was discovered by testing. The original discussion leading up to this is available in [PR #57](https://github.com/pietje666/plugin.video.vrt.nu/issues/57).*

## Post 1
I did a little research.

I found out VRT uses some kind of Elasticsearch. I succeeded to get an error message that shows some info about the backend
https://search.vrt.be/search?facets[programUrl]=test&facets[programUrl]=test

I'm not sure which Elasticsearch version or variant VRT uses. I looked at the Elasticsearch Uri Search documentation and found out that some parameters work but others don't.

There are two endpoints, a suggest api to get short program info:
https://search.vrt.be/suggest?q=waes
and a search api to get all program info
https://search.vrt.be/search?q=waes

I rewrote the show_videos function using this api as an example:
https://github.com/mediaminister/plugin.video.vrt.nu/blob/c4ff617335ddb2322fcc9c1c7f1d57171166153a/plugin.video.vrt.nu/resources/lib/vrtplayer/vrtplayer.py#L95

The possibilities with this api seem endless, but I have to examine this further.

## Post 2
I get 241 items with the following request:
https://search.vrt.be/suggest?facets[transcodingStatus]=AVAILABLE

I think this corresponds to the a-z list.

I have not yet found a good query for the categories list.


## Post 3
for the categories tis seems to be working, i guess the categories are hardcoded => https://search.vrt.be/search?size=150&facets[categories]=docu needs to be mixed with the available facet though. And then we need to select Program and distinct. Any elastic search experts here? 

## Post 4
Other solution:
https://search.vrt.be/suggest?&facets[categories]=docu
And then:
https://search.vrt.be/search?size=150&facets[programName]=ademloos
or https://search.vrt.be/search?size=150&facets[programUrl]=//www.vrt.be/vrtnu/a-z/ademloos/

I just don't know yet how to get the initial categories list.

## Post 5
I tried a lot of different things but did not find a method to get a list of categories. I think this public api is limited. Take a look at this document: https://www.vrt.be/etc/clientlibs/components/search.js

I publish my experiments with this api on: https://github.com/mediaminister/plugin.video.vrt.nu/tree/api

## Post 6
Summary of my api experiment (https://github.com/mediaminister/plugin.video.vrt.nu/tree/api):

I rewrote the following functions using the api
- az list: [https://vrtnu-api.vrt.be/suggest?facets[transcodingStatus]=AVAILABLE](https://vrtnu-api.vrt.be/suggest?facets[transcodingStatus]=AVAILABLE)
- program list by category: [https://vrtnu-api.vrt.be/suggest?facets[categories]=humor](https://vrtnu-api.vrt.be/suggest?facets[categories]=humor)
- detect multiple seasons by facets/buckets in episode list: [https://vrtnu-api.vrt.be/search?i=video&size=150&facets[programUrl]=//www.vrt.be/vrtnu/a-z/fc-de-kampioenen/](https://vrtnu-api.vrt.be/search?i=video&size=150&facets[programUrl]=//www.vrt.be/vrtnu/a-z/fc-de-kampioenen/)
- list episodes from season: [https://vrtnu-api.vrt.be/search?i=video&size=150&facets[programUrl]=//www.vrt.be/vrtnu/a-z/fc-de-kampioenen/&facets[seasonTitle]=2](https://vrtnu-api.vrt.be/search?i=video&size=150&facets[programUrl]=//www.vrt.be/vrtnu/a-z/fc-de-kampioenen/&facets[seasonTitle]=2)

I also extended the metadatacreator class to provide more info in videoplayer view: episode number, season number, tvshowtitle, etc...

I also used the screenshot api ([https://vrtnu-api.vrt.be/screenshots/een.jpg](https://vrtnu-api.vrt.be/screenshots/een.jpg)) to provide a picture with the livestreams, but the picture doesn't refresh, so this is useless for now.

Besides the categories list and urltostream class, everything works now through the api. I have currently no more spare time to refactor my code using vrtapihelper class. Maybe in the next weeks, but feel free to rewrite my code. Most of the work has already been done.

I noticed `publicationId` and `videoId` is also present in this api, so we don't need web scraping anymore in the urltostream class. Maybe we can finalize this issue by the end of this month.

## Post 7
This is possible, for instance: 50 most recent episodes from ketnet: https://vrtnu-api.vrt.be/search?i=video&size=50&facets[transcodingStatus]=AVAILABLE&facets[brands]=ketnet

I just have to find out how I can dynamically get all vrt brand names with one http request. I didn't find an efficient way of getting these brand names from the api. So, I might have to scrape them from the vrt nu website.