# Premier League Corners & Cards Odds — Pinnacle, Opening & Closing (2021–2026)

2,020 Premier League matches, 2021/2022 to 2026/2027 (up to November 30, 2026): Pinnacle's opening and closing odds on corners and bookings (cards), Asian handicap and Over/Under on the main line, each price with the time it was recorded (UTC), and the corners and bookings counts Pinnacle settled on. One row per match, 50 columns.

## At a glance

|  |  |
|---|---|
| Matches | 2,020 |
| Seasons | 2021/2022 to 2026/2027 (the last one up to November 30, 2026) |
| Bookmaker | Pinnacle |
| Markets | Corners and bookings: Asian handicap and Over/Under, main line |
| Prices | 32,240 |
| Results | Corners and bookings counts Pinnacle settled on, home and away |
| Columns | 50 |

## Files

| File | Content |
|---|---|
| PremierLeague_Corners_Cards_Odds_2021-2026.csv | 2,020 rows. Comma-separated, UTF-8 with BOM, "." decimals. |
| PremierLeague_Corners_Cards_Odds_2021-2026.xlsx | The same table, typed: numbers are numbers, text stays text, header frozen, filters on. |
| README.md | This file. |
| MANIFEST.csv | Rows, size and SHA-256 of each file. |

## Coverage by season

Share of the played matches with a closing price (Asian handicap / Over-Under) and with the settled count, rounded down.

| Season | Matches | Corners odds % | Corners count % | Bookings odds % | Bookings count % |
|---|---|---|---|---|---|
| 2021/2022 | 380 | 100 / 100 | 100 | 100 / 100 | 100 |
| 2022/2023 | 380 | 100 / 100 | 100 | 100 / 100 | 100 |
| 2023/2024 | 380 | 100 / 100 | 100 | 100 / 100 | 100 |
| 2024/2025 | 380 | 100 / 100 | 100 | 100 / 100 | 100 |
| 2025/2026 | 380 | 97 / 97 | 98 | 97 / 97 | 98 |
| 2026/2027 | 120 | 100 / 100 | 100 | 100 / 100 | 100 |

## How the prices are defined

- **Main line**: the most balanced line at the closing. With no closing price, the most balanced line at the opening.
- **Closing**: the last price Pinnacle published before kickoff. Its time is the last time it was recorded: never later than the scheduled kickoff, never more than 24 hours before it.
- **How old is the closing?** A price is recorded when it changes: an older time usually means a price that no longer moved. Corners total: median 6 minutes before kickoff, within an hour on 97 % of the matches. Bookings total: median 7 minutes before kickoff, within an hour on 91 % of the matches.
- **Opening**: the first price Pinnacle published on that same line, with the first time it was recorded.
- **Asian handicap line**: line of the HOME team (in corners or in bookings), as a decimal.
- **Bookings count**: the figure Pinnacle settled its bookings markets on, counted under Pinnacle's own rules: in practice a yellow card counts 1 and a red card 2. It is the figure the bets were paid on.
- **Kickoff**: the scheduled one. When a match started late, the closing is the last price before the scheduled time.
- **Times**: ISO 8601 UTC with the T and the Z.

## How the prices were checked

- Built from Pinnacle's full price history of every match, then recalculated by a second, separate program and compared cell by cell.
- A set of prices (the two sides of one market, opening or closing) is kept only when complete and plausible: no set had a price at 1.01 or less, or a margin outside -2 % to 15 %.
- No closing after kickoff, no opening after its closing, no duplicated match.
- **Re-settled counts**: Pinnacle settled 1 match (corners) and 19 matches (bookings) a second time. The file holds the last count.
- **Corners counts** compared with independent match statistics: identical on 2,011 of the 2,014 matches with both.
- Same match_id, teams, kickoff and scores as the 5-book opening & closing odds file of the same competition (Pinnacle, Bet365, 1xBet, Unibet, Betfair Exchange).

## Said plainly, before you pay

- **February 19 to 25, 2026**: no price was recorded from February 19, 13:32 UTC, to February 25, 15:19 UTC. The 10 matches played in that window have no closing price, only an opening. For the matches of the days after, the opening may be the first price recorded after the gap, not the first one Pinnacle published.
- **2026/2027** runs to November 30, 2026. The monthly updates add the next matches.
- Pinnacle only. The 1X2, totals and handicap of five bookmakers are a separate file.

## Column dictionary

| Column | Meaning |
|---|---|
| `match_id` | Unique id: competition - season - number of the match in the season, in kickoff order. |
| `competition / season` | Competition and season (2024/2025 form). |
| `round / stage` | Matchday number, or the round name in play-offs and cups, and the stage. Stage in this file: Regular season. |
| `kickoff_utc` | Scheduled kickoff, ISO 8601 UTC (2024-10-26T19:00Z). Excel keeps it as text: never converted into a local date. |
| `home_team / away_team` | Team names, short forms such as "Newcastle Utd" or "Nottingham". |
| `ft_home / ft_away` | Goals after 90 minutes plus added time. |
| `ht_home / ht_away` | Half-time score. |
| `aet_home / aet_away` | Score after extra time, cumulative. Empty when no extra time was played. |
| `pen_home / pen_away` | Penalty shoot-out score. Empty when there was no shoot-out. |
| `result` | Result after 90 minutes: H home win, D draw, A away win. |
| `status` | played. |
| `corners_ah_line_home` | Corners, Asian handicap: main line of the HOME team. |
| `corners_ah_{open|close}_{home|away}` | Corners, Asian handicap: decimal odds of the home side and the away side, on that line. |
| `corners_ou_line` | Corners, Over/Under: main line. |
| `corners_ou_{open|close}_{over|under}` | Corners, Over/Under: decimal odds of Over and Under, on that line. |
| `corners_{ah|ou}_{open|close}_time_utc` | Time the opening / closing price was recorded, ISO 8601 UTC. |
| `corners_home / corners_away` | Corners Pinnacle settled its markets on, per team. |
| `bookings_ah_line_home` | Bookings, Asian handicap: main line of the HOME team. |
| `bookings_ah_{open|close}_{home|away}` | Bookings, Asian handicap: decimal odds of the home side and the away side, on that line. |
| `bookings_ou_line` | Bookings, Over/Under: main line. |
| `bookings_ou_{open|close}_{over|under}` | Bookings, Over/Under: decimal odds of Over and Under, on that line. |
| `bookings_{ah|ou}_{open|close}_time_utc` | Time the opening / closing price was recorded, ISO 8601 UTC. |
| `bookings_home / bookings_away` | Bookings count Pinnacle settled its markets on, per team. |
| `empty cell` | No price for that market on that match. Nothing is imputed, interpolated or averaged. |

## Monthly updates

This file runs through November 30, 2026. The monthly updates subscription adds the new matches month by month, starting with December 2026: same 50 columns, ready to append (drop duplicate match_id).

## License

Single commercial user. Use the data as you wish, including the models, predictions and products you sell. Redistribution and resale of the files, or of the raw data in another format, are not permitted.

A question, an invoice or a custom extract: contact@oliviersportsdata.com

Olivier Sports Data — From Chicken Area 🐔
