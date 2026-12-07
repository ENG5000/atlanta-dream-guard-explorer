# Atlanta Dream Guard Explorer

An interactive shooting profile for every guard on the Atlanta Dream's 2026 roster.

**Open it:** https://eng5000.github.io/atlanta-dream-guard-explorer/

## How to use it

1. Type a guard's name (first name, last name or jersey number) and press **Show results**, or tap a name.
2. Each guard's page shows:
   - **Season stats** for the regular season and playoffs
   - **Scouting notes:** her best and weakest shooting zones compared with the league, and how she gets her shots
   - **Three-point shot chart** with 3P% in each zone vs. the league average, filterable by season and shot type
   - **Assisted vs. self-created threes:** catch-and-shoot vs. off-the-dribble shooting, and which teammates set her up
   - **What-if calculator:** her projected 3P% with 1–5 more three-point attempts per game

To send someone straight to one player, add her name to the link, for example
`https://eng5000.github.io/atlanta-dream-guard-explorer/#allisha-gray`.

## Guards included

Rhyne Howard, Jordin Canada, Allisha Gray, Isobel Borlase, Te-Hina Paopao, Jaylyn Sherrod,
Indya Nivar, Shatori Walker-Kimbrough, Aaliyah Nye.

## Method notes

- Season stats: 2026 regular season and playoffs.
- Shot charts: 2025 and 2026 regular seasons, including any time a player spent with another team.
- "Off the dribble" means pull-ups and step-backs. ESPN records assists only on made shots.
- The what-if projection blends each player's career three-point shooting with the league average
  (players with small samples lean more on the league average), then simulates the season 20,000 times.
  The range shown covers 80% of simulated seasons.
- Players with few attempts are flagged on their page; treat their percentages as rough.

## Data

Open WNBA data from the [SportsDataverse](https://github.com/sportsdataverse/sportsdataverse-data/releases)
project, built from ESPN box scores and play-by-play. Not affiliated with the Atlanta Dream or the WNBA.
