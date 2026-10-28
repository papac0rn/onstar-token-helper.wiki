# Installation

## You need

- Windows 10 or 11
- [Python 3.10+](https://www.python.org/downloads/). The standard installer includes Tk, which the tool's window needs.
- One extra Python package:
  ```
  pip install websockets
  ```
- Home Assistant OS or Supervised, with the BigThunderSR OnStar2MQTT add-on installed and configured
- A Home Assistant **long-lived access token** from an admin user: HA → your profile (bottom left) → **Security** tab → **Long-lived access tokens** → **Create token**

## Get the tool

[Download the ZIP](https://github.com/papac0rn/onstar-token-helper/archive/refs/heads/main.zip) and unzip it anywhere, then double-click `onstar_token_helper.pyw`.

Optional: right-click the file → **Send to** → **Desktop (create shortcut)**.

## First run

The tool asks for:

1. **Your Home Assistant address**, e.g. `http://192.168.x.x` or `http://homeassistant.local:8123`
2. **The long-lived access token**

It then finds your OnStar add-on by itself. If you have more than one (Vehicle 1, Vehicle 2…), it asks which one.

Settings are saved in `%LOCALAPPDATA%\OnStarTokenHelper\settings.json`. The HA token is encrypted with Windows DPAPI, so only your Windows user can read it. To change them later, click **Settings**.

## Set up automatically the first time you click the button

| What | Why |
|---|---|
| Add-on `TOKEN_LOCATION` → `/share/vehicle1` | Home Assistant can save files into `/share`, but not into the add-on's default `/ssl`. Your other add-on settings are left untouched. |
| HA **Downloader** integration added, pointed at `/share` | This is how the token gets from your PC onto HA. |
| Windows firewall rule "OnStar Token Helper" | Lets **only** your HA box reach port 8766 on this PC. Windows asks you once ("Do you want to allow this app to make changes?"). Click **Yes**. |

Next: [[Walkthrough]]
