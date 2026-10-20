# NFL and NBA notifications

Follow players and teams for big-play and game notifications. Examples use `,` as the prefix.

```text
,favplayer Josh Allen (BUF)
,favplayer nba LeBron James (LAL)
,favteam BUF
,favteam nba LAL
,nbaplayer LeBron James (LAL)
,nbateam LAL
```

`favplayer` and `favteam` default to NFL; specify `nfl` or `nba` explicitly when needed. With no arguments they list favorites across leagues. The NBA commands list NBA favorites when called without arguments. Limits are 10 players and 5 teams per league.

Remove favorites with `,favplayer [nfl|nba] remove <name>`, `,favteam [nfl|nba] remove <team>`, `,nbaplayer remove <name>`, or `,nbateam remove <team>`.

Aliases: `favp`/`nflplayer`, `favt`/`nflteam`, `nbap`, and `nbat`.

## Notification channel

`,sportsnotify` shows the current setting. With Manage Server, use `,sportsnotify #channel` to route notifications to a server text channel, or `,sportsnotify off` to return to DMs. Aliases: `nflchannel`, `sportschannel`. The bot needs View Channel, Send Messages, and Embed Links there. DMs depend on the recipient's Discord privacy settings.

NFL notifications cover player touchdowns/20+ yard plays and team scores, quarter recaps, and final scores. NBA notifications cover notable player milestones and game events such as clutch time, overtime, comebacks, and final scores. Availability and timing depend on the ESPN data source.
