# Configuration

The bot loads `.env` from its working directory. Run it from the project root, or use the included PM2 configuration, which sets the working directory automatically. `config.json` is not a substitute for the required runtime environment variables.

## Creating the `.env` file

```dotenv
# Required at runtime
TOKEN=your_discord_bot_token
PREFIX=,
NEON_DATABASE_URL=postgresql://your_connection_string

# Required for slash command deployment
DISCORD_CLIENT_ID=your_application_id
# Optional: target a test server unless --global is supplied
GUILD_ID=your_test_server_id

# Optional integrations
LASTFM_API_KEY=your_lastfm_key
LASTFM_API_SECRET=your_lastfm_secret
FNBR_API_KEY=your_fnbr_key
FORTNITE_API_KEY=your_fortnite_api_key
R6DATA_API_KEY=your_r6data_key

# Optional Spotify search, track and album support
SPOTIFY_CLIENT_ID=your_spotify_client_id
SPOTIFY_CLIENT_SECRET=your_spotify_client_secret
# Required for Spotify playlist access
SPOTIFY_REFRESH_TOKEN=your_spotify_refresh_token
SPOTIFY_REDIRECT_URI=http://127.0.0.1:8888/callback

# Optional executable overrides; defaults shown
YTDLP_PATH=yt-dlp
FFPROBE_PATH=ffprobe
```

Only include optional credentials you actually have. On Linux, restrict access with `chmod 600 .env`. Never commit `.env`, database credentials, tokens, or the contents of `data/`.

## Spotify playlist login

Configure your Spotify application's redirect URI to match `SPOTIFY_REDIRECT_URI` exactly. With the client ID and secret configured, run:

```sh
node spotify-auth.js
```

Open the printed authorization URL and approve playlist access with the Spotify account the bot should use. The helper prints a refresh token: store it privately as `SPOTIFY_REFRESH_TOKEN` in the server's `.env`, then restart the bot. It requests private and collaborative playlist read scopes. Private playlists must be accessible to that account.

The default callback is on the machine running the helper. If running it on a remote server, forward the callback port from your computer (`ssh -L 8888:127.0.0.1:8888 user@server`) before opening the authorization URL locally. Avoid sharing the terminal output containing the token. Refreshed tokens may be saved to `data/spotify_refresh_token.json`; back up this file privately.

## Applying changes

```sh
pm2 restart ecosystem.config.cjs --update-env
pm2 save
```

For a foreground session, stop and restart `node index.js`. Register changed slash definitions with `node deploy-commands.js --global`; omit `--global` to use `GUILD_ID` if set.

Sports, tickets, and TTS use `NEON_DATABASE_URL`; their tables initialize at startup. No separate sports or TTS API key is required by the current code.
