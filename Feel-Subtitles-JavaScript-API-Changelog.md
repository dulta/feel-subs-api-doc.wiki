# Feel Subtitles JavaScript API Changelog

## Version 1.0

Initial release

- Adding/removing/modifying subtitles
- Playing subtitles via Kiiroo desktop app

### Library location

- http://feel-subs.dulta.net/static/public/js/feel-subtitles.js
- http://feel-subs.dulta.net/static/public/js/feel-subtitles.min.js

## Version 1.1

- Playing subtitles via App of Things
- API separated into `$feelsubs.manager` (adding/removing/modifying subtitles),
  `$feelsubs.player` (playing subtitles) and `$feelsubs.devices` (Kiiroo
  device information) objects.

### Library location

- http://feel-subs.dulta.net/static/public/js/1.1/feelsubs.js
- http://feel-subs.dulta.net/static/public/js/1.1/feelsubs.min.js

## Version 1.2

- Per-video access apptokens
- Warning when invalid JSON is passed as subtitle text
- HTTPS communication with the desktop Kiiroo app
- Playing subtitles in invalid JSON format with keys without quotes (like ``{8.12:4}``)
- Reporting error if trying to play subtitles before library initialization
- Sending 0 to device when playing is stopped
- Library is split into 2 parts:
  1. manager part (``feelsubs.manager.js``/``feelsubs.manager.min.js``), contains
     ``$feelsubs.manager`` object
  2. player/devices part (``feelsubs.player.js``/``feelsubs.player.min.js``), contains
     ``$feelsubs.player`` and ``$feelsubs.devices`` objects

### Library location

Manager:

- http://feel-subs.dulta.net/static/public/js/1.1/feelsubs.manager.js
- http://feel-subs.dulta.net/static/public/js/1.1/feelsubs.manager.min.js

Player/Devices:

- http://feel-subs.dulta.net/static/public/js/1.1/feelsubs.player.js
- http://feel-subs.dulta.net/static/public/js/1.1/feelsubs.player.min.js
