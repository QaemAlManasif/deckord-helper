# Set up Deckord

> This guide is also on the Requo website: **[requostore.com/guides/deckord-widget-setup](https://requostore.com/guides/deckord-widget-setup)**. The product page is [requostore.com/p/deckord](https://requostore.com/p/deckord).

Deckord comes in two halves: the Stream Deck plugin, and the widget for the CORSAIR XENEON EDGE. Both control the Discord desktop app, and both use the same Discord application, which you register once.

So do **Part 1** whatever you own, then **Part 2** for Stream Deck, **Part 3** for the EDGE, or both. If you already use one half, you have the credentials for the other.

Widgets you imported before the helper came out may still say **Qaem Hub** in their messages; they mean Deckord Helper.

## Before you start

> **What you need**
>
> - **The Discord desktop app, open and logged in.** Deckord controls the app running on your PC. Discord in a browser tab won't work.
> - **For Stream Deck:** the Deckord plugin, and Stream Deck software 7.1 or newer (plugin 1.9.0 and older: 6.9) on Windows 10 or later. Any Stream Deck works; a Stream Deck + also unlocks the dials and the touchstrip.
> - **For the XENEON EDGE:** the widget `deckord.icuewidget`, and **Deckord Helper**, a free Windows app: [version 1.8.0](https://github.com/QaemAlManasif/deckord-helper/releases/download/v1.8.0/DeckordHelper-1.8.0-x64.msi) for widget 2.0.0, or [version 1.6.0](https://github.com/QaemAlManasif/deckord-helper/releases/download/v1.6.0/DeckordHelper-1.6.0-x64.msi) for widget 1.9.0 and older.

Discord Nitro isn't required. Deckord shows as **Disconnected** until you finish Part 1.

## Part 1 · Create your Discord application

Discord requires every app that controls it to register itself once. The application is free, and it belongs to you.

### Create the application

Open the [Discord Developer Portal](https://discord.com/developers/applications) and sign in with the Discord account you normally use.

1. Click **New Application** in the top-right corner.
2. Name it `Deckord`, agree to the terms, then click **Create**.

Keep this tab open. You'll use it for the next two steps.

### Add the redirect URL

This is the redirect address you'll add:

```
http://localhost:57116
```

1. Click **OAuth2** in the left sidebar.
2. Under **Redirects**, click **Add Redirect** and paste the address above.
3. Scroll down and click the green **Save Changes** button.

> **It must match exactly**
>
> Copy and paste the address rather than typing it. `https` instead of `http`, a missing `:57116`, or a trailing slash all cause an **Invalid OAuth2 redirect_uri** error later.

### Copy your Client ID and Client Secret

1. Go back to **OAuth2** in the left sidebar.
2. Click **Copy** under **Client ID**.
3. Under **Client Secret**, click **Reset Secret** if none is shown, then click **Copy**.

> **Treat the secret like a password**
>
> Discord shows it only once, so copy it now. Never share it in a screenshot or message.

Both halves of Deckord take these same two values.

## Part 2 · Connect it on Stream Deck

Make sure Discord is running, then switch to the Stream Deck app.

1. Drag any Deckord action onto an empty key. **Mute** is a good first one.
2. In the settings panel below, expand **DISCORD CONNECTION**.
3. Paste your **Client ID** and **Client Secret** into the two fields.
4. Click **Authorize Discord**, then click **Authorize** in the Discord window that pops up.

Your Discord name and avatar replace **Disconnected** at the top of the panel. Every Deckord key and dial you add afterwards is already connected.

The Stream Deck plugin doesn't need Deckord Helper.

## Part 3 · Connect it on the XENEON EDGE

The widget needs **Deckord Helper**, a free Windows app, because Discord's desktop app only accepts a local connection that a widget can't open by itself. The helper talks to Discord and passes live voice state to the widget.

### Install Deckord Helper

1. **If Qaem Hub is installed, uninstall it first:** Settings > Apps > Installed apps > Qaem Hub > Uninstall. The installer refuses to run while Qaem Hub is installed.
2. Download the **Deckord Helper** installer (`.msi`) that fits your widget: [1.8.0](https://github.com/QaemAlManasif/deckord-helper/releases/download/v1.8.0/DeckordHelper-1.8.0-x64.msi) for widget 2.0.0, or [1.6.0](https://github.com/QaemAlManasif/deckord-helper/releases/download/v1.6.0/DeckordHelper-1.6.0-x64.msi) for widget 1.9.0 and older.
3. Open the downloaded file. It installs for your Windows account only: no administrator rights and no restart. It starts with Windows, runs in the background, and there's nothing to configure.

> **Expect a SmartScreen warning**
>
> The installer isn't code-signed yet, so Windows may say **Windows protected your PC**. Click **More info**, then **Run anyway**. Each release lists the file's SHA-256, so you can check you got the file published there.

> **Used Deckord with Qaem Hub before?**
>
> Deckord Helper uses the same port and the same folder, so your Discord connection is kept and nothing needs re-importing in iCUE.

### Import the widget in iCUE

In **iCUE → XENEON EDGE → Widgets**, import `deckord.icuewidget` and place it on a screen area. For the details, see [Install an iCUE widget](https://requostore.com/guides/install-icue-widget).

### Enter your Discord credentials

On first run, the widget shows a connect form. Paste the **Client ID** and **Client Secret** from Part 1, then tap **Connect Discord**.

### Approve in Discord

Approve the prompt in Discord if one appears. The widget asks for four permissions the plugin doesn't, for camera and screen share, so Discord shows one consent window for them the first time.

After that the widget reuses its saved access across restarts and renews it silently. The Discord prompt only returns if the access is revoked.

### What the widget is telling you

| The widget shows | What it means |
|---|---|
| Waiting for Deckord Helper… (Waiting for Qaem Hub… on some versions) | Deckord Helper isn't installed or isn't running. |
| The connect form | The helper has no credentials yet, or the last authorization failed. The reason is shown in red. |
| Discord isn't running — waiting… | The helper is running but can't find the Discord desktop app. |
| Authorizing… | Waiting on Discord's consent window or the token exchange. |
| The live voice view | Connected. |

## Good to know

- **Plugin and widget together.** Both can run at once. Each keeps its own connection to Discord, from the same application.
- **Audio devices, voice processing and the soundboard.** These need Deckord Helper. Discord only plays soundboard sounds while you're in a voice channel.
- **Updates.** Deckord Helper doesn't update itself. New versions are published in this repo's [Releases](https://github.com/QaemAlManasif/deckord-helper/releases); install the new `.msi` over the old one. Update the widget and the helper together.
- **Widget settings in iCUE.** Every preference except the two default-channel picks is also in iCUE's widget settings panel, next to **Size**. If you turn off the Preferences button in the header, long-press your avatar for about 0.6 seconds to get the dialog back.
- **Where credentials live.** Stream Deck keeps them in its own settings. The helper keeps them at `%LOCALAPPDATA%\Deckord\helper-config.json`, and **Change credentials…** in the widget's Preferences clears them. Its log is `%LOCALAPPDATA%\Deckord\helper.log`.

> **What Discord doesn't allow**
>
> Discord's local API doesn't support server-muting or server-deafening other users, so Deckord can't do those.
>
> Sending messages, watching a stream, sharing a window and marking chats as read (all Beta) work through Discord's own window instead, with widget 2.0.0 and helper 1.8.0. They may not work every time. Open the stream in Discord first, then tap **Watch** in the widget.

## Letting someone else use your application

This part is optional, and you don't need it for yourself: you created the application, so Discord already lets your own account authorize it.

It only matters if you hand your Client ID and Secret to someone else, such as a second PC signed in to a different Discord account, or a friend you're setting up. Discord won't show them the authorization window until you add them as a tester:

1. Open your application in the Developer Portal and click **App Testers** in the left sidebar.
2. Click **Add Tester**, type their Discord username, and confirm.
3. They open Discord and accept the invite. It must say **Accepted**, not **Pending**.

The simpler alternative is to have them follow Part 1 and create their own application. It takes the same few minutes, and nobody shares a Client Secret.

## Troubleshooting

Using Elgato's free Discord plugin rather than Deckord? See [Stream Deck Discord not working](https://qaemdev.com/guides/stream-deck-discord-not-working).

### The Authorize window never appeared

- The Discord desktop app isn't running. Open it, log in, and try again.
- You're using someone else's Client ID and Secret, and they haven't added you under **App Testers** (see above). If you made the application yourself, this can't be the cause.
- The window opened behind another window. Check your taskbar.
- Discord is running as administrator and Stream Deck isn't, or the other way round. Run both the same way.

### "Invalid OAuth2 redirect_uri"

The redirect saved in Discord doesn't match. It must be exactly `http://localhost:57116`: no `https`, no missing port, no trailing slash. Fix it, then click **Save Changes** at the bottom of the Discord page, which is easy to miss.

### It says the client is invalid

The Client ID or Secret was pasted wrong, or the secret was reset afterwards. Copy both again with the **Copy** buttons in the Developer Portal, check that no extra spaces came along, and paste them in again.

### Keys show "Disconnected" after restarting my PC

Discord probably started more slowly than Stream Deck. Wait for Discord to finish loading, then press any Deckord key to reconnect.

### Mute works, but channels and messages are empty

The authorization didn't cover everything Deckord needs, usually because it was granted on an older version and Discord reused it. Open **AUTHORIZED ACCOUNTS** in the settings panel, remove the account, and authorize again.

### The widget says it's waiting for Qaem Hub or the helper

Deckord Helper isn't installed or isn't running.

- Tap **Start Deckord Helper** (or **Start Qaem Hub** on older versions) on the widget. It starts the helper if it's installed.
- If it's not installed, install it as in Part 3. Qaem Hub isn't needed any more.
- If the helper keeps stopping, its log is `%LOCALAPPDATA%\Deckord\helper.log`.

## Privacy

Deckord talks to the Discord desktop app on your own PC. Your Client ID, Client Secret and access token stay on that PC, in your Stream Deck settings or the helper's config file. The only outbound request is the one-time token exchange with Discord's own servers during authorization. Deckord Helper listens only on `127.0.0.1`, and nothing is reachable from the network.

## Uninstall

The plugin uninstalls from the Stream Deck app. For the widget's helper, go to Settings > Apps > Installed apps > **Deckord Helper** > Uninstall. Your credentials and log stay in `%LOCALAPPDATA%\Deckord`; delete that folder to remove them as well.

---

More help: [setup guide](https://requostore.com/guides/deckord-widget-setup) · [Deckord](https://requostore.com/p/deckord) · [all guides](https://requostore.com/guides)
