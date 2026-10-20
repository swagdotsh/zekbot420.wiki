# Getting Started

To use the hosted bot, [invite zekbot420](https://zekbot420.swagrelated.com/) and browse the [commands](https://zekbot420.swagrelated.com/commands/). These instructions are for hosting your own instance.

## Requirements

- Node.js 22.12.0 or later and npm
- A Discord application and bot token
- A PostgreSQL database connection string; [Neon](https://neon.tech) is supported
- yt-dlp for online music extraction; FFmpeg and ffprobe for audio/metadata (dependencies include a static FFmpeg binary)

## Install

```sh
git clone https://github.com/swagdotsh/zekbot420.git
cd zekbot420
npm ci
```

Create the project-root `.env` as described in [Configuration](Configuration). Enable the Message Content and Server Members privileged intents in the Discord Developer Portal, matching `index.js`. Invite your application with the `bot` and `applications.commands` scopes, and grant the permissions needed for the features you use.

## Start and register commands

```sh
node deploy-commands.js --global
node index.js
```

Check for `Logged in as ...` and any initialization errors. For development, set `GUILD_ID` and run `node deploy-commands.js` without `--global` to register to that server. Global command changes may take time to appear in Discord.

For a server that should survive terminal disconnects, crashes, and reboots, follow [Deployment](Deployment).
