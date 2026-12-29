---
name: football-fixtures
description: Look up the upcoming fixtures for any professional football (soccer) team, across every competition (league, cups, Europe), show them and let the user choose which to add to their Google Calendar, without making duplicates and updating events whose kick-off changed. Use when asked things like "get the Liverpool fixtures", "when are St Pat's playing", "add the Celtic games to my calendar", "update the Arsenal fixtures", or "/football-fixtures Liverpool". Pass a team name; misspelled, shortened or a nickname is fine.
---

# Football fixtures

Arguments: whatever the user passed with the request (a team name, e.g. `Liverpool` or `St Patricks Athletic`. It may be misspelled, shortened or a nickname)

If no team was given, ask which team.

This needs a Google Calendar connection (an MCP server or connector) to add events. Without one, still find and show the fixtures, then say that adding them needs Google Calendar connected.

**Time zone**: show kick-offs and create events in the user's calendar time zone (the primary calendar's `timeZone`). If you can't read it, use the user's local time zone and say which one you used.

## 1. Find the team

Use ESPN's public API. It works with plain `curl`, needs no key, and covers most leagues worldwide. URL-encode the query:

```bash
curl -s "https://site.web.api.espn.com/apis/search/v2?limit=10&type=team&query=<team>"
```

The teams are in `results[]` where `type == "team"`, then `contents[]`. Each has `displayName`, `uid` (`s:600~t:<team_id>`; the number after `t:` is the team id), `defaultLeagueSlug` and `sport`. Keep only `sport == "soccer"`.

The search is literal and picky. `St Patricks Athletic` finds nothing, but `St Patrick's Athletic` does. When there are no results:

- try the `didYouMean` the response gives you
- fix the obvious spelling and punctuation: apostrophes (`St Patrick's`), `St.`, accents, `FC`/`AFC` dropped
- expand common nicknames: Spurs → Tottenham Hotspur, Man U/Utd → Manchester United, Villa → Aston Villa, Wolves → Wolverhampton Wanderers, Gers → Rangers, Barça → Barcelona, Pats or St Pat's → St Patrick's Athletic, Bohs → Bohemians
- search on the most distinctive single word (`Patrick`)

Then pick the team:

- **One obvious match**: use it, and say which team you went with.
- **Several plausible ones**: drop the women's (`eng.w.1`, `.w.` in the slug), youth and reserve sides unless the user asked for them, and prefer the senior men's team in a top-flight league (`eng.1`, `esp.1`, `irl.1`, ...) over friendlies-only clubs (`club.friendly`) and namesakes abroad (Liverpool in Uruguay). If it's still genuinely unclear, ask, listing each candidate with its league.
- **Nothing after the retries**: say what you tried and ask the user to spell it differently.

## 2. Get the fixtures

```bash
curl -s "https://site.api.espn.com/apis/site/v2/sports/soccer/all/teams/<team_id>/schedule?fixture=true"
```

Use `all`, not the league slug: it returns every competition (league, domestic cups, Europe) where the league slug only gives league games. Without `?fixture=true` you get results, not fixtures.

For each event in `events[]`, read:

- `id`: ESPN's event id, used to find the event again in the calendar
- `date`: kick-off in UTC (`2027-01-02T15:00Z`)
- `name`: `Away at Home` (e.g. "Coventry City at Liverpool"). Use `competitions[0].competitors[]` with `homeAway` for the home and away names rather than splitting the string
- `league.name`: the competition (Premier League, English FA Cup, Carabao Cup, ...), and `seasonType.name` for the round ("Third Round", "Semifinals")
- `competitions[0].venue.fullName` and `venue.address.city`
- `competitions[0].timeValid`, `status.type.name` (`STATUS_SCHEDULED`, `STATUS_POSTPONED`, ...) and `broadcasts[]` if there are any

Keep only games that haven't kicked off yet, and convert kick-offs to the user's time zone.

**Kick-offs far ahead are often provisional.** English and Scottish games are listed at the default Saturday 3pm until the TV picks move them, sometimes to the Sunday or Monday, and ESPN still says `timeValid: true`. Mark a Saturday 15:00 (UK time) game more than about six weeks away as "time may change". Treat `timeValid: false` or a midnight UTC kick-off as "time TBC".

### When ESPN has nothing

An empty `events` list means the season hasn't started, the fixtures aren't out yet, or ESPN no longer covers the league well (it had no League of Ireland games after November 2025, for example). Leagues that run in the calendar year (League of Ireland, MLS, the Nordic leagues) release their fixtures in December or January. In that case:

1. Check the plain schedule (without `?fixture=true`) to see when the team last played, so you can say whether it's the off-season.
2. Fall back to FotMob. Its API (`/api/data/teams`) refuses `curl` with a Cloudflare challenge, but the team's fixtures page doesn't, and it embeds the data. Find the team id by searching the web for `fotmob <team>` (the URL is `fotmob.com/en-GB/teams/<id>/overview/<slug>`). Then fetch the page with a browser user agent; any slug works, since it redirects to the right one:

   ```bash
   curl -sL -A "Mozilla/5.0 (Macintosh; Intel Mac OS X 10_15_7) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/131 Safari/537.36" \
     "https://www.fotmob.com/en-GB/teams/<id>/fixtures/x" -o fotmob.html
   ```

   Parse the `<script id="__NEXT_DATA__" ...>` JSON (the tag has extra attributes, so match `<script id="__NEXT_DATA__"[^>]*>`) and walk it to the `allFixtures.fixtures` list. Each fixture has `id`, `home.name`, `away.name`, `tournament.name`, and `status.utcTime`, `status.started`, `status.cancelled`. Keep the ones with `notStarted: true`, since it lists the past season's results too. There's no venue, so use the home club's usual ground and say so. A midnight UTC kick-off means the date and time aren't set, so treat it as "time TBC".
3. If FotMob has nothing either, search the web for the fixtures on the club's own site or the league's. Some league sites load their lists with JavaScript and some fixture sites refuse automated fetches, so try more than one.
4. If there's still nothing, say there are no fixtures out yet and stop.

Say where the fixtures came from. Fixtures from FotMob have no ESPN id, so in step 4 use a `FotMob match <id>` line in place of `ESPN event <id>`, and match on that in the duplicate check.

## 3. Show the fixtures and let the user choose

Show a numbered list, soonest first: date and day, kick-off (user's time zone), home vs away, competition and round, venue. Flag provisional or TBC times. Then check the calendar (step 4's duplicate check) and mark the ones already there, so the user can see what's new. Also flag any fixture that clashes with something already in their calendar.

Make sure the user can read the whole list (if your agent only shows a summary of text written mid-task, use its tool for showing a message in full), then ask which to add, with these choices:

- **All the new ones** (say how many)
- **The next few**: the new games in the next 4 weeks (if there are none, the first few of the season)
- **Home games only**
- **Let me pick**: the user replies with the numbers

If the user already said what they wanted ("add the next 3 Liverpool games", "just the cup games"), do that without asking.

## 4. Add them to Google Calendar

Use the primary calendar.

**Don't make duplicates.** Each event's description carries an `ESPN event <id>` line (or `FotMob match <id>` for fixtures from FotMob). Before creating anything, search the calendar for the team name over the fixtures' date range, and match on that line. An event found that way is already done. An event the user made by hand without that line counts too: same two teams on the same day means don't add it, just say so.

For each chosen fixture that isn't in the calendar yet, create:

- **Title**: `⚽ <Home> vs <Away>`, with the names as the source shows them
- **Time**: the kick-off, for 2 hours, in the user's time zone. For a "time TBC" game, make it an all-day event and put "Kick-off TBC" at the top of the description
- **Location**: `<venue>, <city>`
- **Description**: the competition and round, TV channels if ESPN lists any, "Kick-off time may change (TV selection)" for provisional ones, and a last line `ESPN event <id>`

**Fixtures that moved**: when a fixture already in the calendar now has a different kick-off or date, update that event rather than making a new one, and say so. Do the same when a game has been postponed: put "POSTPONED" at the start of the title and leave it for the user to delete or keep. Never delete calendar events yourself.

## 5. Report back

Keep it short:

- which team you looked up, and if you had to guess from what the user typed, what you guessed
- events added, with their dates and times, and any marked provisional or TBC
- events updated because the kick-off moved or the game was postponed
- anything odd: ESPN having no fixtures, fixtures taken from another site, clashes, games that are in the calendar but no longer listed
