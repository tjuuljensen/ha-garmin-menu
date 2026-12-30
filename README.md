<picture>
  <source media="(prefers-color-scheme: dark)" srcset="custom_components/garmin_menu/brand/dark_logo.png">
  <img alt="Garmin Menu" src="custom_components/garmin_menu/brand/logo.png" width="370">
</picture>

# Private menus for GarminHomeAssistant

Keep the JSON menu for [GarminHomeAssistant](https://github.com/house-of-abbey/GarminHomeAssistant)
outside Home Assistant's public `www` folder. Each watch downloads its menu
over HTTPS using a separate read-only key. Two watches can use the same file
or different menus. Edit a file and refresh the watch to see the changes.

This independent community integration works with the GarminHomeAssistant
**application** and its custom HTTP headers. The key grants access to one
menu. The app still needs its usual Home Assistant API URL and access token
to read states and run actions.

## Install

If your menu URL contains `/local/`, [copy your menu to private storage](#upgrade-from-an-unauthenticated-configuration)
before you install Garmin Menu.

You need Home Assistant 2025.1.4 or newer, a trusted HTTPS address reachable
from the watch or paired phone, and a free custom header in Connect IQ.

- **HACS** (Home Assistant before 2026.11). Open **HACS**, search for
  **Garmin Menu**, open the result and select **Download**. Restart Home Assistant.
- **Marketplace** (Home Assistant 2026.11 and newer). Open **Settings >
  Marketplace**, search for **Garmin Menu**, open the result and select
  **Install**. Restart Home Assistant if prompted.
- **Manual**. Copy the complete `custom_components/garmin_menu` folder from
  the [release](https://github.com/tjuuljensen/ha-garmin-menu/releases) into
  `/config/custom_components/` and restart Home Assistant.

## Set up your first watch

1. Create `/config/data/garmin/`. Save your menu there as
   `garmin_iq_menu.json`. If you need a starting point, copy the
   [GarminHomeAssistant example menu][example-menu] into that file.
   It uses the sun and weather entities available in most default
   Home Assistant installations.
2. Go to **Settings > Devices & services > Add integration > Garmin Menu**.
   Give the watch a distinct name. Enter just the filename and select **Submit**.
3. Save the displayed key privately, then submit to finish setup. Home Assistant
   retains a digest and cannot show the key again.

<img src="docs/assets/setup.png" width="480" alt="Home Assistant setup with the watch name and menu filename">

### Connect IQ settings

In the **Connect IQ Store** app on your phone, open **Device > My Device Apps >
HomeAssistant > Settings**. Keep the existing API URL and token. Under
[User supplied HTTP headers](https://github.com/house-of-abbey/GarminHomeAssistant/blob/main/HTTP_Headers.md),
use either free pair of name and value fields.

| Setting | Enter |
| --- | --- |
| URL for menu configuration (JSON) | `https://your-ha-host/api/garmin_menu` using your own HA host |
| User supplied HTTP-Header 1: Name | `X-Garmin-Menu-Key` |
| User supplied HTTP-Header 1: Value | The key alone, without quotes or a Bearer prefix |

Enable **Clear the existing cache next time**. Save the settings, sync your
watch and reopen the watch app. If you used the example menu, check that
**Sun** shows whether the sun is above or below the horizon.

Once the menu appears on your watch, use the
[GarminHomeAssistant menu guide](https://github.com/house-of-abbey/GarminHomeAssistant#dashboard-definition)
to customize it.

**Keep the key private.** Connect IQ displays the value and can send custom
headers with other requests. Use only trusted HTTPS destinations for both
URLs. Avoid redirects and exclude this header from proxy logs. Never put
the key in a URL, a menu file or an issue. See [security guidance](SECURITY.md).

## Manage watches

For another watch, open **Garmin Menu > Add service**. Use a new name and
its own key. The URL stays the same. The key selects the menu.

Open the watch entry's **⋮ > Reconfigure** to see when HA last served that
menu and how many successful responses it prepared since the entry loaded.
A dash means no successful responses yet. These figures reset on reload or
restart and do not prove the watch rendered the menu. Download diagnostics
for a machine-readable copy.

<img src="docs/assets/manage.png" width="480" alt="Reconfigure showing the last successful response, menu filename and optional key rotation">

- To switch files, change the filename and leave **Replace this watch’s key**
  unchecked. Menu edits need no restart.
- To replace a lost key, select the checkbox, save the new key and confirm.
  Update Connect IQ. Cancel before confirming to keep the old key.
- To revoke access immediately, disable or delete the watch entry. The JSON
  stays on disk and other watches keep working.

## Upgrade from an unauthenticated configuration

If your watch downloads its menu from a URL like
`https://your-ha-host/local/garmin/garmin_iq_menu.json`, anyone who can
reach that address can read the menu. You can keep your menu layout and
actions while making the file private.

1. **Copy your menu.** Back up Home Assistant. Create `/config/data/garmin/`
   and copy your existing menu there as `garmin_iq_menu.json`. Leave the
   original in `/config/www/` until you've tested the private copy.
2. **Connect your watch.** [Install Garmin Menu](#install) and complete
   steps 2 and 3 of [Set up your first watch](#set-up-your-first-watch).
   Follow the [Connect IQ settings](#connect-iq-settings) to change the menu
   URL and add the key. Keep your Home Assistant API URL and access token.
3. **Check the download.** After clearing the cache and syncing, reopen
   the watch app and check that your menu appears. In Home Assistant, open
   **Garmin Menu**, then **⋮ > Reconfigure** next to your watch. Check that
   the last response time matches your test.
4. **Remove the public copy.** Once every watch using the old URL has
   switched over, delete the original file from `/config/www/`. Open the
   old URL in a private browser window. You should see "Not Found" (404).

## Help with setup and downloads

**The watch says "URL not found" (404).** Check both addresses in
[Connect IQ settings](#connect-iq-settings). The Home Assistant API URL
should end in `/api` and the menu URL in `/api/garmin_menu`. Neither should
have a final slash. Save, sync and reopen the watch app.

**The watch still shows the old menu.** In Connect IQ, enable **Clear the
existing cache next time**, save and sync. Close and reopen the watch app.

**You see error 401 on your watch.** Check that `X-Garmin-Menu-Key`
and the key for this watch are in the same pair of name and value fields.
If you see this message in a browser, that's expected. Your browser
doesn't send the watch's key.

**Changes to the HTTP header are not saved.** A known issue in Garmin
Connect IQ can prevent changes to previously saved HTTP headers. This may
affect you when replacing your watch’s menu key. See
[GarminHomeAssistant issue #428](https://github.com/house-of-abbey/GarminHomeAssistant/issues/428)
for details and updates.

**Home Assistant can't read the menu (503).** Check that the filename in
**Reconfigure** matches the file in `/config/data/garmin/` exactly. If you
recently edited the menu, compare it with the [example menu][example-menu].

**Setup says "Invalid flow specified".** Close the setup window, refresh
Home Assistant and start setup again. Save the new key before finishing.

[Changelog](CHANGELOG.md) · [MIT license](LICENSE) · [Report a bug](https://github.com/tjuuljensen/ha-garmin-menu/issues)

Garmin Menu is independent of Garmin, Home Assistant and the GarminHomeAssistant project.

[example-menu]: https://github.com/house-of-abbey/GarminHomeAssistant/blob/main/config.small.json
