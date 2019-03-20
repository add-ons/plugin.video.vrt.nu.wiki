Before release we want to be sure everything is working as expected.

## Test scraping
- Test using one play item (e.g. a movie)
- Test using multiple videos (e.g. het journaal)
- Test using multiple seasons (e.g. thuis)
- Test A-Z listing and playback
- Test Categories and playback
- Test Live streams

## Unit tests
Almost everything can be tested automatically.

### Without credentials
These tests can be run automatically by Travis CI.

### With credentials
These tests can only be run from a private system.
It requires your credentials to be stored somewhere and then used by unit tests.

### Test when removing existing tokens
To ensure tokens are recreated correctly, tests should be performed with and without tokens.