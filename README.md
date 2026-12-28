# UltimaOka

I built UltimaOka to give Discord communities a way to manage moderation, member profiles and a role shop from within Discord. Members could earn virtual currency through jobs, spend it on roles and manage their purchases through interactive menus.

> **Project status — retired.** The original bot is offline and no longer available to invite. I keep this repository as a record of the project. The source depends on a local configuration module (`SI.py`) that is absent from the repository, so a fresh clone will not run as-is.

## What the bot could do

The Python source defines **44 commands and subcommands**. Most command descriptions and responses are in Russian.

| Feature | Example commands |
| --- | --- |
| Earn currency and check a balance | `/work`, `/bonus`, `/balance` |
| Browse the role shop and view purchases | `/roleshop view`, `/roleshop inventory` |
| Record warnings and apply timeouts | `/warn`, `/warnings`, `/timeout` |
| Configure automatic moderation and word filters | `/automod settings`, `/automod word_add` |
| Edit a profile and opt into event notifications | `/profile edit`, `/profile events` |
| Enable AI chat in a channel and clear its history | `/aichat enable`, `/aichat clear_history` |

## Inside the role shop

A member picks a role from a Discord dropdown. The bot looks up the listing again in case it changed while the menu was open. It checks the server, role hierarchy, ownership and balance before asking Discord to grant the role.

After Discord grants the role, the bot updates the buyer’s balance and inventory. For a member listing, it also credits the seller and removes the listing.

The [Discord interactions](commands.py) and [SQLite shop operations](role_shop.py) show both sides of that flow.

## Explore the source

| Component | Implementation |
| --- | --- |
| [Bot entry point](main.py) | Python and discord.py handle startup, event registration and slash command sync. |
| [AutoMod](automod.py) | SQLite stores moderation settings and filtered words for each server. |
| [AI chat](ai_chat.py) | A separate in-memory queue keeps up to 12 messages for each server and channel pair. |
| [Dashboard API](dashboard_api.py) | An aiohttp service exposes bot status, latency, server counts and command counts through `/api/stats`. |
| [Web dashboard](DashBoard/html/main.html) | A [JavaScript client](DashBoard/html/dashboard.js) fetches statistics and displays them in an HTML and CSS interface. |

## License

[MIT](LICENSE) © 2026 mrSashaman
