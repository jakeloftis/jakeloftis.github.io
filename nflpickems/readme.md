# NFL Pick'em

A small pick'em site for you and your friends. It runs on GitHub Pages, with Supabase as the database.

- The schedule and scores sync from ESPN on their own every 10 minutes.
- Each person signs in with their name and their own PIN. They choose the PIN the first time they sign in.
- The database locks picks at kickoff, so nobody can sneak a late pick in through the site.
- Nobody can see anyone else's picks for a game until it starts.
- Tabs:
  - **Leaderboard** is the home screen. It shows the leader, standings (W–L, Pct, games back, this week's record, streak, live picks, weeks won), a race chart and the weekly winners. Tap a player to see their full stats.
  - **My picks** is where you make your picks.
  - **Everyone** shows who picked what once each game starts, with each player's record for the week.
- Standings recalculate every minute from the latest scores.
- League rule: near the top of `index.html`, `MISSED_PICK_IS_LOSS` sets whether a game someone forgot to pick counts as a loss. It's set to `true`, so missed picks count as losses.

## Setup (about 10 minutes)

### 1. Set up the database
1. In Supabase, open your project → **SQL Editor** → **New query**.
2. Paste in all of `setup.sql`.
3. Near the bottom, in **section 7**, replace `Jake`, `Player 2` and the other names with your group's real names. Add or remove lines as needed.
4. Click **Run**. The last result should say something like `Synced 80 games for 2026 season, weeks 13–18`.

If the extensions fail to enable, go to **Database → Extensions** and turn on `http`, `pg_cron` and `pgcrypto` there. Then run the script again.

### 2. Connect the site
1. In Supabase, click **Connect**, or go to **Project Settings → API Keys**.
2. Open `index.html` and fill in the two lines near the top of the script:
   ```js
   const SUPABASE_URL = 'https://xxxx.supabase.co';
   const SUPABASE_KEY = 'sb_publishable_...';
   ```
   Use the **publishable** key, which some screens call the anon key. Never use the secret or service_role key.

### 3. Publish on GitHub Pages
Pick one:
- **In your existing Pages repo:** make a folder such as `picks/` and put `index.html` in it. The site will be at `https://<you>.github.io/picks/`.
- **As a new repo:** create a repo such as `nfl-picks` and add `index.html`. Then go to **Settings → Pages → Deploy from a branch → main / root**. The site will be at `https://<you>.github.io/nfl-picks/`.

Send your friends the link.

## Admin tasks (in the SQL Editor)

| Task | SQL |
|---|---|
| Add a player | `insert into players (name) values ('Sam');` |
| Reset someone's forgotten PIN | `update players set pin_hash = null, failed_attempts = 0, locked_until = null where name = 'Sam';` |
| Remove a player and their picks | `delete from players where name = 'Sam';` |
| Force a schedule or score refresh | `select private.sync_nfl();` |
| See everyone's picks, including unstarted games | `select p.name, g.away_abbr, g.home_abbr, k.pick from picks k join players p on p.id = k.player_id join games g on g.id = k.game_id order by g.kickoff;` |

## Things to know
- **Claiming a name:** the first person to sign in under a name sets its PIN. Have everyone sign in soon after you share the link. If someone takes the wrong name, reset that PIN.
- **Wrong PINs:** after 5 wrong PINs in a row, that name is locked for 15 minutes.
- **Scoring:** a correct pick counts as a win and a wrong pick as a loss. Ties count as neither.
- **Data source:** the ESPN scoreboard feed is unofficial and undocumented. If it ever changes, the sync will stop updating, but existing games and picks stay safe.
- **Inactive projects:** Supabase's free tier pauses a project after about a week with no use. Daily use during the season keeps it awake. If it does pause, click **Restore** in the dashboard.
