# Changelog

## Unreleased

- Updated the setup and troubleshooting guides to use GarminHomeAssistant's
  example menu instead of a local copy. Thanks to [Philip Abbey](https://github.com/philipabbey)
  for [PR #1](https://github.com/tjuuljensen/ha-garmin-menu/pull/1).
- Clarified installation steps and how to move a public menu to private storage.
- Added troubleshooting guidance for download errors and a
  [Connect IQ issue](https://github.com/house-of-abbey/GarminHomeAssistant/issues/428)
  that can prevent users from saving a replacement menu key.

## 0.2.0

First public release of Garmin Menu.

- Serve private JSON menus from `/config/data/garmin/`.
- Give each watch a separate key on the same endpoint. Share a file or select different files.
- Keep keys when switching files. Confirm key replacement separately.
- Show the most recent response time and count per watch in Reconfigure and diagnostics.
- Reject ambiguous credentials, file links, invalid filenames and oversized menus.
- Include English and Danish setup flows, example menu and local brand assets.
