# Deckord Helper

The small Windows helper for the **Deckord** widget for iCUE (CORSAIR XENEON EDGE). It connects the widget to the Discord desktop app on this PC: voice controls, the voice channel, messages and the soundboard.

## Which version do I need?

The helper and the widget belong together. A widget you got from Requo since January 1, 2027 is 2.0.0. A widget from the Elgato Marketplace is 1.9.0 or older.

| Your Deckord widget | Download |
|---|---|
| **2.0.0** | **[Deckord Helper 1.8.0](https://github.com/QaemAlManasif/deckord-helper/releases/download/v1.8.0/DeckordHelper-1.8.0-x64.msi)** |
| **1.9.0 or older** (also the one on the Elgato Marketplace) | **[Deckord Helper 1.6.0](https://github.com/QaemAlManasif/deckord-helper/releases/download/v1.6.0/DeckordHelper-1.6.0-x64.msi)** |

With the wrong one, calls keep working, but sending messages doesn't. If you update the widget, update the helper first.

It replaces the Deckord Helper module of **Qaem Hub**, which is discontinued.

**[Setup guide](SETUP.md)**: step-by-step setup and troubleshooting. Also on the Requo website: https://requostore.com/guides/deckord-widget-setup

## Install

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. The installer refuses to run while Qaem Hub is installed.
2. Download the installer (.msi) that fits your widget from the table above. All versions are in [Releases](https://github.com/QaemAlManasif/deckord-helper/releases).
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart.

Windows may say "Windows protected your PC", because the installer isn't code-signed yet. Choose **More info > Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published here.

## What it does on your PC

- Installs into `%LOCALAPPDATA%\Deckord` (the same folder earlier versions used, so your settings are kept).
- Starts with Windows, and when the widget's **Start helper** button opens `deckord://`.
- Listens only on this PC: `127.0.0.1:57117` (widget), `127.0.0.1:57116` (Discord sign-in redirect). Nothing is reachable from the network.
- Downloads nothing and updates nothing by itself. New versions are published here as releases.

## Uninstall

Settings > Apps > Installed apps > **Deckord Helper** > Uninstall. Your settings and log stay in `%LOCALAPPDATA%\Deckord`; delete that folder to remove them as well.

## Support

- [Setup guide](SETUP.md)
- https://requostore.com/guides/deckord-widget-setup
- https://requostore.com/p/deckord

