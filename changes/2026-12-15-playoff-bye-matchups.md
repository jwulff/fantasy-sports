# Read a playoff bye as a matchup with one side

`matchups --week 15` exited 9 `SCHEMA_DRIFT` for a league whose bracket gives
first-round byes. ESPN had not changed: a bye is a `schedule[]` entry with a
`home` side and no `away` key. `espn-api` builds its `Matchup` without an
`away_team` attribute for such a row, and `_matchup` read it unguarded.
`_box_score` did not raise, because the library leaves the absent side as
`None` there, and printed it as team `"0"`.

Both normalized rows gain `is_bye` and `playoff_tier`, always present. On a
bye `team_b_provider_id` is `null`, `team_b_score` is `0.0`, and a box score's
`team_b_lineup` is empty. `playoff_tier` is ESPN's `playoffTierType` verbatim
and `null` when it is `NONE` or absent; the vocabulary is not normalized
(ADR-0002). The schema stays `fantasy-sports/v1`; ADR-0004 records why. The
`matchups` table shows the pairing columns only, so the two new ones are not
squeezed out of a hundred columns.

A failure raised in the adapter's own code, with no `espn-api` frame in the
traceback, is still `SCHEMA_DRIFT` but no longer says the provider's response
shape changed. It carries `details.raised_in: "adapter"`.

Offline regressions cover a bye, a played playoff row, a consolation row, and
a regular-season row for both commands, through the recorded transport with a
hand-written schedule.

Closes #195.
