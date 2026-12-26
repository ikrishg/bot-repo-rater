<div align="center">
<img height="150" width="150" src="https://github.com/EddieHubCommunity/RepoRater/raw/ee5f3e61ec1bd7676f02af93d4f3d0e3e3122c57/public/reporater-logo.png" alt="RepoRater logo" />
<h1>RepoRater Discord Bot</h1>
<p>A Discord bot that showed data from the EddieHub RepoRater API.</p>
</div>

> **Status: archived, does not work.** [RepoRater](https://github.com/EddieHubCommunity/RepoRater) was shut down and its upstream repository is archived. The API host this bot called (`repo-rater.eddiehub.io`) did not resolve when last checked (December 2026), so every command that fetches data would fail. Nothing here is hosted or maintained.

## What it was

A [Sapphire](https://www.sapphirejs.dev/) / discord.js bot for the EddieHub Discord. It used the [`repo-rater.js`](https://github.com/ikrishg/repo-rater.js) client. Slash commands and `!` prefix commands:

| Command | What it did |
| --- | --- |
| `/popular` | Top repositories by votes, paginated |
| `/leaderboard voters` | Top voters, paginated (aliases `lb`, `top`) |
| `/ping` | Bot latency |

`/leaderboard projects`, `/project` and `/vote` were listed as "coming soon" in older READMEs. They were never implemented.

## What it depended on that is gone

- The hosted RepoRater API (see above). There is no replacement.
- A Discord bot application and token (`DISCORD_TOKEN`). Those were never in this repo; you would need your own.
- The old README mentioned Railway hosting. I could not verify whether that deployment still exists.

## Running it anyway

Only `/ping` can work without a RepoRater backend. In the Discord Developer Portal, turn on **Message Content Intent** on your application's Bot page first; the bot always asks for it, and Discord refuses the connection without it.

```sh
yarn install --frozen-lockfile
cp .env.example .env     # set DISCORD_TOKEN to your own bot token
yarn build && yarn start
```

Notes:

- `repo-rater.js` is pinned to `1.2.0`. The version published as `1.2.1` on npm is missing its compiled files and breaks the build.
- `yarn lint` does not run: ESLint 9 needs a flat config and this repo still has `.eslintrc.json`. CI only builds.
- The Dockerfile uses `node:22-alpine3.18` (Alpine 3.18 is end-of-life).

## License

GPL-3.0-only. See [LICENSE](LICENSE).
