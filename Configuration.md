# Configuring your instance of zekbot420
zekbot420 uses both a `.env` file and a `config.json` to set up the bot and allow it to communicate with third-party services, as well as Discord itself.
> [!WARNING]
> The `.env` file is the recommended place for configuration, and `config.json` will be deprecated in the future.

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

# Siege API credentials (Ubisoft Connect)
UBISOFT_EMAIL=UBISOFT_EMAIL_ADDRESS
UBISOFT_PASSWORD=UBISOFT_PASSWORD

# SoundCloud API credentials
SOUNDCLOUD_CLIENT_ID=YOUR_SOUNDCLOUD_CLIENT_ID
```
> [!CAUTION]
> Reminder to **NEVER** commit `.env` files to a public repo. Add it to your ``.gitignore`` as soon as you create the file.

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
zekbot420 uses CommonJS for it's commands. An example/template command is available under [commands/template.js](https://raw.githubusercontent.com/justadonisstar/zekbot420/refs/heads/main/commands/template.js). Good tools you can use to help yourself is:
- **Look at the code used for existing commands.** Tips if you’re not sure what a field does is to, 1) Search for the key name across the project and 2) Update it gradually and run the bot to verify your changes.
- **Check the [discord.js docs](https://discord.js.org/docs/packages/discord.js/14.26.2)**. Reading is your best friend.

## Deploying Slash Commands
If your instance of zekbot420 uses slash commands (especially if you want to use it in DMs), you’ll usually need to register them with Discord after changing or adding commands.

Run the deploy script:

```shell script
node deploy-commands.js
```

If this is an instance that's going to be used in multiple servers, you will need to add the `--global` parameter at the end for it to deploy to all servers and users that have your bot/app added.

Keep in mind:
- The `--global` paramter can take time to apply. Give it 5 minutes minimum.
- For faster deployment, configure a development server (set the server ID in `.env`/`config.json`) and register commands to that guild.
