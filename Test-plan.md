Before release we want to be sure everything is working as expected.

## Test environments
- Kodi 17
- Kodi 18

## Manual testing
- Test without credentials
- Test after removing all tokens
- Test A-Z listing and playback
- Test Categories and playback
- Test Live streams

## Unit tests
Almost everything can be tested automatically. And Travis CI currently already tests a lot.

### With credentials
Some tests requires credentials. Two solutions:
- Copy over the add-on userdata directory content to test/userdata/
- Add a file test/credentials.json with your username and password