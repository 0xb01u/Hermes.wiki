## Table of contents
 1. [Leaderboards](#leaderboards)
   1.1. [Updating the leaderboards' contents](#refresh)
 2. [Notifications on leaderboard position changes](#notifications)

Admins can create visualizations for Tablón leaderboards hosted on the web, in a dedicated channel (specified as the environment variable `LB_CHANNEL`). These visualizations will show the positions, teams, and the desired fields (one or more) of the leaderboard columns, in 3 columns: one column for the positions, one column for the team names and IDs, and one column for all the desired fields, due to Discord limitations. The syntax to create leaderboard visualizations is:
```
!leaderboard [url] [name] [desiredFields] <description ...>
```
where
 * `[url]` is the URL of the webpage hosting the leaderboard.
 * `[name]` is the name of the leaderboard in the webpage.
 * `[desiredFields]` is the name of the fields to show in the third column, separated by '`,`', '`;`', '`/`' or '`-`'. Underscores '`_`' will be replaced with spaces, and that's the intended way to specify a field that has a space in its name.
 * `<description ...>` is an optional multiple word description. So, all the words written after `[desiredFields]`, will count as description.

As said before, these visualizations are only compatible with leaderboards from webpages using Tablón. Both the URL and the name are needed to locate the desired leaderboard.

Examples of valid commands are:
```
!leaderboard http://frontendv.infor.uva.es:8080/leaderboards cudalb Time Leaderboard CUDA para la Simulacion de la Evolución.
!leaderboard http://frontendv.infor.uva.es:8080/leaderboards mpilb_score Total Leaderboard MPI para la Simulacion de la Evolución, con clasificación por puntos.
!leaderboard http://tablon-aoc.infor.uva.es:8080/leaderboards lb_mars IC,Cod,Score Check the program with a set of unknown reference inputs, to rank the program.
```

Leaderboard are displaeyed via [message embeds](https://discordjs.guide/popular-topics/embeds.html). Due to Discord limitations, various embeds will probably be needed to represent one leaderboard (as embeds can only contain up to 25 fields, approximately 8 rows of data), so a visualization will probably need to be split among various messages. Other Discord limitations include: limiting the number of "real columns" to 3, having to have so much space between rows, and having to show the leaderboard's description in all embeds, so their width is the same. (Well, at least is better than nothing.)

### Updating the leaderboards' contents <a name=refresh></a>

Leaderboard visualizations are not updated ("refreshed") automatically. All Discord users (students and admins) can **refresh leaderboard visualizations by reacting** or de-reacting to any of the messages composing them with :arrows_counterclockwise:. The bot will re-fetch the leaderboard, re-create the embeds, and edit the corresponding messages with updated values. While updating a leaderboard, the bot will appear to be writing on the chat until the information is up to date; so trying to refresh while the bot appears to be writing on the chat is useless and discouraged. Also, the leaderboards will constantly show the date of the last time the information was updated, up to the minutes, in the bottom of each embed composing them. To avoid high network load and the bot malfunctioning, refreshes will only be processed as frequently as once every 10 seconds.

## Notifications on leaderboard position changes <a name=notifications></a>

The bot can notify all members of the teams whenever their position on a certain leaderboard changes, if the environment variable `"NOTIFY_LEADERS"` is set to true (in `env.json`). The amount of teams considered to be notified can be set with the environment variable `"LEADERS`". "Positive" changes (that is, teams improving their position) would be notified publicly in a server's dedicated channel (set in the environment variable `"BOT_NEWS"`), and "negative" changes (that is, having any other team surpassing their position) would be notified privately via DM. Public notifications are turned on by setting the environment variable `"NOTIFY_LEADERS"` to true.
