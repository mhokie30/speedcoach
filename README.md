# SpeedCoach

SpeedCoach is a free Windows app that reads your Rocket League replay files and turns each game into a match report, grades and coaching. It compares you with RLCS pros and the ranked ladder, shows you the moments that mattered in a 2D or 3D replay, and tracks whether you are getting better.

Version 0.2.0. Windows 10/11, 64-bit.

![Home](screens/01-home.webp)

## What it does

**Home.** Your last game (result, Game Score, goals, assists, saves, xG), your form over the last 10 games with your grades, the things that keep coming up in your games, your goals, the newest pro events and what's new in this version.

**Library.** Choose whether SpeedCoach watches your replay folder. With watching on, SpeedCoach imports new saves and catches up on launch. You can drag in replay files or import a folder at any time. Open Failed to review an error and retry one file or the full list.

**Match report.** One page per game, with these tabs:
- **Coaching:** a written summary of your game, then findings such as double commits, slow rotations back, last-man overcommits and being far from where a pro would stand before an opponent's shot, each with links to the moment in the replay.
- **Match flow:** win chance over the game with the five touches that swung it most, pressure by third, a shot map sized by expected goals (xG) and every player's boost.
- **Stats:** the full scoreboard (core, boost, contact, positioning, possession, defense, kickoffs, rotation, movement). Every column name links to its stat index entry.
- **Compare:** you against your teammates, the lobby, RLCS pros or a rank.
- **Heatmaps:** where each player spent the game.
- **Share:** image cards (Game Score breakdown, win chance, shot map, heatmap and rotation, playstyle, head-to-head) in Story, Feed or Video sizes. Save as PNG or copy to the clipboard.

![Match coaching](screens/02-match-coaching.webp)
![Match flow](screens/03-match-flow-win-chance.webp)

**Replay viewer.** Watch any game in 2D or 3D with trails, names and the flagged moments listed beside it. The 3D view has broadcast, car, ball, free (fly with WASD) and top-down cameras. **Pro ghost** (3v3 games): pick a player and see where RLCS pros (2024 onward) stood in the same situation, with a line showing how far off they were. **Clip studio:** mark In and Out, pick a camera, add a slow-motion part and a title, and export a 60 fps MP4 in 1080p or vertical 1080×1920.

![3D replay](screens/04-replay-3d.webp)

**Grades and "plays like".** Click a player's name for their Game Score, form and five skill grades. Eligible performances come from complete 3v3 lineups with at least two minutes of play. The profile shows how many games qualify and how confident the estimate is. The shared RLCS Bible scale anchors the median pro at A. "Plays like" estimates where the performance fits on that ladder. SpeedCoach has no ranked ladder for 2v2 or 1v1 yet.

![Player card with grades](screens/05-player-card-grades.webp)

**Improve.** Your top three things to work on, picked from your own numbers: the stats where you sit furthest below RLCS pros and findings that keep coming back. Each has its trend over 10, 25 and 50 games, a practice plan and links to examples in your replays. Pin a goal (for example, double commits under a target over 10 games); it shows on Home and ticks itself off when you hit it. Your last session gets a short review.

![Improve](screens/06-improve.webp)

**Pro tab.** RLCS games grouped by season, event and series. Point SpeedCoach at a folder of RLCS replays, or fetch the latest games from ballchasing.com with your own ballchasing API key. Pro games stay out of your Library. Without any pro games, percentiles and strengths use a built-in reference of 2024–26 RLCS pro stats.

**Ratings and pick'em.** Player ratings built from 2024+ RLCS games, current rosters, a "who wins?" predictor for one game or a series, and a pick'em list that keeps score of your picks against the app's. Pick'em is for fun only; there is no betting or odds.

**Stat index.** Every number in the app explained: what it is, how it's worked out, why it matters and whether higher or lower is better.

**Share cards.** The same card gallery is on a match's Share tab, your Profile and any player's card.

![Share gallery](screens/07-share-gallery.webp)

**Ctrl+K.** Search for a player, one of your games (by opponent, map, date or a score like 3-2), a pro event, a stat, a screen or a setting. Press `?` for all keyboard shortcuts.

![Command palette](screens/08-command-palette.webp)

The screenshots use real games from the developer's library. Other players' names have been replaced.

## Install

1. Download `SpeedCoach_0.2.0_x64-setup.exe` from the [latest release](https://github.com/mhokie30/speedcoach/releases/latest) (Windows 10/11, 64-bit).
2. The installer is unsigned, so Windows SmartScreen may warn you. Click **More info → Run anyway**. It installs for your user only. You can check the file against the SHA-256 hash in the release notes.
3. On first launch, pick your replay folder (SpeedCoach finds the Rocket League Demos folder for you), choose whether to watch for new replays, and select your accounts. Pro replay imports are optional, and you can skip setup and come back to it in Settings.

Rocket League only saves a replay when you click Save Replay at the end of a match, or when automatic replay saving is turned on in the game's settings.

Automatic updates are off in this version. Check this page for new releases.

## Where your data lives

- `%APPDATA%\com.speedcoach.app\`: settings, the database (`speedcoach.db`) and the per-game frame files SpeedCoach makes from your replays (about 3.5 MB per game).
- `%LOCALAPPDATA%\com.speedcoach.app\logs\`: log files.
- `Pictures\SpeedCoach` and `Videos\SpeedCoach`: cards and clips you export.

Settings › Storage shows how much room this takes and lets you delete matches or whole pro seasons. Your `.replay` files are never changed or deleted. Settings › About has buttons that open these folders.

## Privacy

SpeedCoach runs on your PC. Your replays, library and stats stay in the data folder and are not uploaded anywhere. It has no accounts, ads or tracking. It only goes online when you ask it to:

- **ballchasing.com:** fetching pro games uses your own ballchasing API key.
- **Claude rewrite (optional, off by default):** match summaries are always written by SpeedCoach from its own numbers. If you turn on "Have Claude rewrite match summaries" and save your own Anthropic API key, that one summary's facts are sent to Anthropic to be reworded.

Both keys are kept in Windows Credential Manager, never in a file.

SpeedCoach only reads replay files. It never reads game memory, changes the game or sends input to it.

## Not affiliated

SpeedCoach is an unofficial fan-made tool. It is not affiliated with, endorsed or sponsored by Psyonix or Epic Games. Rocket League is a trademark of Psyonix LLC. RLCS and team names belong to their owners.

## Licence

Copyright © 2026 Miller. All rights reserved. The open-source libraries SpeedCoach uses, and their licences, are listed in Settings › About.
