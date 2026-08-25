# Configuring your instance of zekbot420
zekbot420 uses both a `.env` file and a `config.json` to set up the bot and allow it to communicate with third-party services, as well as Discord itself.
> [!WARNING]
> The `.env` file is the recommended place for configuration, and `config.json` will be deprecated in the future.

> [!CAUTION]
> Reminder to **NEVER** commit `.env` files to a public repo. Add it to your ``.gitignore`` as soon as you create the file.

## Creating the `.env` file

Add a `.env` file in the project root (or edit the existing one) with placeholders like:

```
TOKEN=YOUR_DISCORD_BOT_TOKEN
DISCORD_CLIENT_ID="BOTS_CLIENT_ID"
GUILD_ID="DEVELOPMENT_TESTING_SERVER_ID"
PREFIX="Use any prefix you like, default is ,"
NEON_DATABASE_URL="postgresql://[DATABASE URL]"

# Add other optional environment variables your setup requires, for example:

# Last.fm API credentials
LASTFM_API_KEY=YOUR_LASTFM_API_KEY

# SoundCloud API credentials
SOUNDCLOUD_CLIENT_ID=YOUR_SOUNDCLOUD_CLIENT_ID
```

> [!TIP]
> `NEON_DATABASE_URL` points to a [Neon](https://neon.tech) Postgres database — a free, serverless Postgres host that needs no local install. Sign up, create a project, and copy the connection string it gives you. If you'd rather run Postgres locally, any standard `postgresql://` connection string works here too.

## Creating the `config.json` file
> [!WARNING]
> This will be deprecated in the future.

Create a `config.json` in the project root and set the values for your bot/server. Example structure I use for the main zekbot420 instance:
```json
{
  "prefix": ",",
  "token": "YOUR_BOTS_TOKEN"
}
```

## Running zekbot420
Simply head to the project root, open your terminal and run
```shell script
node index.js
```
Or, if you prefer a package script (if present in `package.json`):
```shell script
npm run start
```

## Making a new command
zekbot420 uses CommonJS for its commands. An example/template command is available under [commands/template.js](https://raw.githubusercontent.com/justadonisstar/zekbot420/refs/heads/main/commands/template.js):

```js
module.exports = {
  name: 'yourcommandname', // what users type after the prefix
  aliases: ['ex'],         // optional shorter alternatives
  execute(message, args) {
    // args = anything typed after the command name, split by space

    message.reply("your message here");
  }
};
```

Drop a new file in `commands/`, fill in `name`/`aliases`/`execute`, and it'll be picked up automatically. If it's a moderation command, import the log function at the top of the file (`const { addthefunctionfirst } = require('../log');`) so the action gets recorded.

Other tools to help yourself:
- **Look at existing commands** in `commands/` for real examples of args parsing, permission checks, etc.
- **Search the codebase for a key name** if you're not sure what a field does, and update gradually, re-running the bot to verify each change.
- **Check the [discord.js docs](https://discord.js.org/docs/packages/discord.js/14.26.2)** — reading is your best friend.

## Deploying Slash Commands
If your instance of zekbot420 uses slash commands (especially if you want to use it in DMs), you'll usually need to register them with Discord after changing or adding commands.

Run the deploy script:
```shell script
node deploy-commands.js
```
If this is an instance that's going to be used in multiple servers, add the `--global` parameter at the end so it deploys to every server and user with your bot/app added.

Keep in mind:
- The `--global` parameter can take time to apply — give it 5 minutes minimum.
- For faster iteration, configure a development server (set the guild ID in `.env`/`config.json`) and register commands to that guild instead.