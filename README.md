# CS2 Veto Predictor

**Live app: https://hyprcs.github.io/cs2-veto/**

Predicts the map veto for any professional Counter-Strike 2 matchup — each
team's expected bans and picks, the most likely full veto sequence, and the
probability that each map gets played.

## How it works

Pro teams are creatures of habit: two thirds of them ban the same map first
in at least 8 of their last 10 vetos. This app models the veto as a sequence
of choices — at every step, a model scores each remaining map from both
teams' recent veto tendencies (recency-weighted ban/pick rates, map form,
and what the *opponent* is likely to want) and then walks every possible
veto path to produce exact probabilities.

Everything runs **in your browser**. The model weights and team profiles
(nearly 700 teams, built from public veto records) are baked into a single HTML
file. No backend, no accounts, no tracking, no cookies.

The **Upcoming** tab shows forecasts logged each day by a larger model, so its
numbers can differ slightly from the matchup explorer's.

## Track record (graded live)

The page carries its own scoreboard. Every day the pipeline logs predictions
for upcoming pro matches *before they start* (append-only log), then grades
them against the veto that actually happened once results land. The
**Track record** tab on the page shows the live hit rates and the latest
graded matches — what we predicted, what actually happened, and exactly what
changed when we missed. Predictions logged after a match started are voided,
never scored.

## Accuracy

The live column covers the 2,713 best-of-3 forecasts graded up to 30 December
2026, all logged before the match started. The backtest column is the first
version of the model on 2,194 held-out pro matches (Apr–Jul 2026) it had never
seen. The model was retrained on 29 July 2026, and most of the live forecasts
come from that version.

| What | Live | Backtest |
|---|---|---|
| A team's first ban | 81% | 81% |
| A team's first map pick | 55% | 55% |
| At least 2 of the 3 maps in a BO3 | 84% | 86% |
| All 3 maps exactly | 28% | 32% |

Random guessing gets a first ban right 14% of the time. The page always has
the current numbers.

## Deployment

The site is a single static `index.html` with no build step, served from this
repo's root by GitHub Pages. `.nojekyll` keeps Jekyll out of the way.

## Notes

- Not affiliated with Valve, Counter-Strike, or HLTV.
- Predictions are for entertainment — pros occasionally surprise everyone,
  which is why they're pros.
- Team profiles reflect the data snapshot shown at the top of the page and are
  refreshed most days.
