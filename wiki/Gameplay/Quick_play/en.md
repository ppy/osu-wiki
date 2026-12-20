---
tags:
  - quickplay
  - matchmaking
  - match making
  - multiplayer
  - MMR
  - rating
---

# Quick play

**Quick play** was a queue-based multiplayer mode introduced to [osu!(lazer)](/wiki/Client/Release_stream/Lazer) on October 29, 2025 ([release](https://osu.ppy.sh/home/changelog/lazer/2025.1029.1)). It was the first queue-based multiplayer system introduced to the game.

On April 18, 2026 ([release](https://osu.ppy.sh/home/changelog/lazer/2026.418.0)), this mode was replaced by ranked play<!-- TODO: Link when https://github.com/ppy/osu-wiki/pull/15366 is merged --> and is no longer available.

## Interface

Quick play was accessible at `play > multi > quick play` via the main menu. The traditional multiplayer lobby interface was accessible via the `lounge` option, and it uses the same method to this day.

![Main menu interface](img/quick-play-main-menu.png "Main menu interface")

To queue for a match, one first had to select a [mode](/wiki/Game_mode)[^mania], and then click the button to queue for a match.

![Mode selection](img/quick-play-queue-panel.png "Mode selection")

After entering the queue, players were brought to a waiting area. This screen showed who else was queueing simultaneously. Player avatars would appear as moving bubbles that group together as lobbies are formed.

This screen could be exited while continuing to queue for matches in the background by clicking the `Queue in background` button.

![Waiting area](img/quick-play-queue-screen.png "Waiting area")

When a lobby was formed and all players confirmed to join, the players landed on a beatmap selection screen where they could vote on the first beatmap to play from a [predetermined pool of maps](#beatmap-curation).

![Beatmap selection screen](img/quick-play-beatmap-selection-screen.png "Beatmap selection screen")

## Gameplay

Lobbies were formed of up to 8 players of similar skill level. The matches lasted for 5 rounds.

### Beatmap selection

During each round, players were presented a small set of beatmaps. Clicking on a beatmap would cast a vote for it, with multiple votes on a map increasing the likelihood of it being picked. After all players had cast their vote, one beatmap would be picked at random to be played for that round.

### Standings

Matchmaking rating ("MMR" or "rating") was a hidden variable assigned to each player, which fluctuated depending on how well they perform in quick play lobbies. MMR was used to group players of similar skill levels together when forming lobbies. Curated beatmaps were assigned fixed MMR values, which enabled the server to more accurately estimate whether a beatmap was too easy or difficult for a given lobby.

A beatmap's MMR was directly derived from its [star rating](/wiki/Beatmap/Star_rating) (SR). Beatmap curators had the ability to manually specify an override SR to better inform the server of a beatmap's true difficulty. For example, due to the reading requirement, [this beatmap](https://osu.ppy.sh/beatmapsets/1799413#osu/3688768)'s difficulty (as judged by the curators) was approximately 7.7 stars despite only being ~5.5 stars at the time.

### Scoring

A user's standing was dependent on the amount of points they earned throughout the match. A better score in each round would award more points following the table below:

| Placement | Points |
| :-- | --: |
| 1st | 15 |
| 2nd | 12 |
| 3rd | 10 |
| 4th | 8 |
| 5th | 6 |
| 6th | 4 |
| 7th | 2 |
| 8th | 1 |

## Beatmap curation

Beatmaps used in quick play were curated by a team of community volunteers. The full list of available beatmaps for all modes is publicly available via [this spreadsheet](https://docs.google.com/spreadsheets/d/1ZbvLvHlXH3IF1WgN4YkHqOttO7wG-1Duto-535tqKnQ/edit?gid=0#gid=0).

Each game mode had a mappool curated by community members who were familiar with beatmaps of the mode. All beatmaps featured were either Ranked, Approved or Loved.

[^mania]: osu!mania 4K and 7K were split into separate queues and functioned as completely separate modes in the context of quick play.
