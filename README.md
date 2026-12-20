# WOS Kingdom Bot

A gift code and community bot for **Whiteout Survival** Discord servers. Every time a new gift code appears, the bot redeems it for every registered player automatically. It fits one alliance, a group of friends or a whole state, and it is not tied to any state or website.

![Gift code, event, SvS and level-up cards](docs/cards.webp)

## Features

| Area | What you get |
| --- | --- |
| Gift codes | Automatic redemption for every registered ID, a live code card in your channel, `/codes` and `/mycodes` for players, and an optional DM when a code is redeemed |
| Setup | A four-step setup wizard the first time an admin types `/wos`, and one Features page to turn anything on or off, see what is missing and let the bot make its channels, plus a Bot page with status, the console log and a restart button |
| Alliances | Import a whole alliance in a few clicks, daily member sync, and alerts when players change alliance |
| Players | `/myids` for alt accounts and a main account |
| Events | Bear Trap, Crazy Joe, Foundry, Canyon Clash, SvS and more as picture cards, with Going and Can't go buttons and a Remind me button for DMs |
| Player tools | Player cards, `/compare` for two players side by side, `/names` for past names, shield reminders, the SvS points calculator, Fire Crystal costs and a translate menu |
| Posts | Weekly digest, weekly top players, Bear Trap results, monthly top attendance, anniversary cards, and furnace level-up cards |
| Members | Alliance roles, furnace roles and nicknames like `[ABC] Name`, kept in step with the game |
| Admin | `/status`, a weekly list of inactive members, `/eventvote` for event times, `/faq` for common questions, seven colour themes, separate channels and colours for each server, failure alerts with reasons, new version alerts, and daily backups |

All messages are in English.

## Download

Get the latest `wos-kingdom-bot-x.y.z-public.zip` from [Releases](../../releases/latest). The zip includes the full setup guide as a PDF: creating the Discord application, hosting, uploading, the first setup and every feature.

## Requirements

- Python 3.11 or newer (3.12 or 3.13 recommended)
- About 512 MB of RAM and 1 GB of disk
- A Discord bot token with the Server Members and Message Content intents on
- Optional: a free WhiteoutStats API key from [api.whiteoutstats.com](https://api.whiteoutstats.com) for the alliance import, player cards, rankings and level-up cards

## Quick start

1. Unzip the package on your host.
2. Put your bot token in `bot_token.txt`, or in the `BOT_TOKEN` variable of your panel.
3. Start the bot with `python wos_start.py`.
4. In Discord, type `/settings` to become the Global Admin, then `/wos` to open the setup wizard.

## Updating

When a new version is released here, the bot sends its Global Admins a DM with the download link. Download the new zip and send it to the bot with `/wosupdate`. Your database, token and settings stay as they are. See [CHANGELOG.md](CHANGELOG.md) for what changed in each version.

## Support

The bot is free. If it helps your alliance, you can [buy me a coffee](https://www.paypal.com/donate/?hosted_button_id=KLLH6H89SU872). It helps keep the bot updated.

## Credits

Made by MooDeeY. Built on the open source [whiteout-project/bot](https://github.com/whiteout-project/bot) by Reloisback and the whiteout-project contributors, used under its license. See `LICENSE` and `MODIFICATIONS.txt` in the package.

Whiteout Survival is a game by Century Games. This is a fan project and is not made by Century Games.
