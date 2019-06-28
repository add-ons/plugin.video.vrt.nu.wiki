# Development philosophy

Over time we learned a thing or two when working on this project.

Most of the following are common sense, however for Kodi plugin projects this is less common than expected.

1. **Unit testing brings reliability**
   - *And we want to offer a reliable VRT NU experience to our end-users*

2. **Drop as many external libraries as possible**
   - *On slower platforms, importing fancy new libraries like urllib3 or requests takes too long*

3. **Import only what is needed, when it is needed**
   - *Global blanket imports do not help in offering a fast end-user experience*

4. **Work with upstream to improve our offering**
   - *Some issues/improvements really need to go upstream, even if it takes more time to end up at users*

5. **Code readability over cleverness**
   - *Transparency is key if we want outsiders to help improve this project*