# Deckord Helper

The small Windows helper for the **Deckord** widget for iCUE (CORSAIR XENEON EDGE). It connects the widget to the Discord desktop app on this PC: voice controls, the voice channel, messages and the soundboard.

It replaces the Deckord Helper module of **Qaem Hub**, which is discontinued. It uses the same port and protocol, so the widget you already have keeps working: there's nothing to update in iCUE.

**[Setup guide](SETUP.md)**: step-by-step setup and troubleshooting. Also on the QaemDev website: https://qaemdev.com/guides/deckord-setup

## Install

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. The installer refuses to run while Qaem Hub is installed.
2. Download **[the latest Deckord Helper installer (.msi)](https://github.com/QaemAlManasif/deckord-helper/releases/latest)** from Releases.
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
- QaemDev website: https://qaemdev.com/guides/deckord-setup
- https://qaemdev.com/products/deckord

