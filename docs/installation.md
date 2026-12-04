# Installation

## Marketplace (recommended)

[![Open your Home Assistant instance and open a repository inside the Home Assistant Marketplace.](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=firstof9&repository=ha-gasbuddy)

1. Open **Marketplace** (formerly HACS) in Home Assistant and add a custom repository ([instructions](https://hacs.xyz/docs/faq/custom_repositories/)).
2. Use the custom repo link: `https://github.com/firstof9/ha-gasbuddy`.
3. Select the category type `integration`.
4. Once it's added in Marketplace, click the **INSTALL** button.
5. Restart Home Assistant.
6. Once restarted, in the Home Assistant UI go to **Settings** -> **Devices & Services**, click **+ Add Integration**, and search for `GasBuddy`.

## Manual (non-Marketplace)

??? warning "Manual installation instructions"
    You probably do not want to do this! Use the Marketplace method above unless you know what you are doing and have a good reason to install manually.

    1. Open the directory (folder) for your Home Assistant configuration (where `configuration.yaml` is located).
    2. If you do not have a `custom_components` directory there, create it.
    3. Inside `custom_components`, create a new folder called `gasbuddy`.
    4. Download *all* files from the `custom_components/gasbuddy/` directory in [the repository](https://github.com/firstof9/ha-gasbuddy/tree/main/custom_components/gasbuddy).
    5. Place the downloaded files into `custom_components/gasbuddy/`.
    6. Restart Home Assistant.
    7. In the Home Assistant UI go to **Settings** -> **Devices & Services**, click **+ Add Integration**, and search for `GasBuddy`.

## Remedying Connection / Timeout Issues with FlareSolverr (Optional)

Since May 2025, GasBuddy implemented Cloudflare which may lead to blocking of requests to GasBuddy, causing timeouts and log errors.

To circumvent this, FlareSolverr can be used to bypass Cloudflare protection. FlareSolverr can be installed via [FlareSolverr standalone installation](https://github.com/FlareSolverr/FlareSolverr) or as a [FlareSolverr Home Assistant add-on](https://github.com/alexbelgium/hassio-addons/tree/master/flaresolverr). Once your FlareSolverr instance is up and running, configure your FlareSolverr URL and timeout globally on the **GasBuddy Virtual Hub** by clicking **Configure** on the integration card.

<img width="673" height="498" alt="FlareSolverr configuration" src="https://github.com/user-attachments/assets/dbb7f99f-9f4d-4b2b-83c9-8419ba106a97" />

Future changes to your FlareSolverr instance can be edited the same way.
