# AI running coach with a Garmin dashboard

A 12-week 10K training plan built with Claude from Garmin Connect data, scheduled on the watch as structured workouts, plus a dashboard that tracks runs against the plan.

**Live demo: https://adamjohnjones.github.io/garmin-running-coach/**

**All data in this repo is sample data.** The real Garmin data stays local in `athlete-data/`, which is git-ignored.

## What is here
- `training-plan.md`: the 12-week block, weekly pattern, zones and rules.
- `index.html`: the dashboard. Weekly distance against plan targets, pace per run with the easy zone shaded, VO2 max trend, the block table and recent runs.
- `sample-data/`: made-up runs, VO2 max readings, plan weeks and scheduled sessions in CSV.

## Run the dashboard
The page loads CSV files, so serve the folder rather than opening the file directly:

```
python -m http.server
```

Then open http://localhost:8000. On GitHub Pages it works as is.

To use your own data, copy `sample-data/` to `athlete-data/` (git-ignored), replace the CSVs and change `DATA_DIR` in `index.html`.

## How it was built
1. Claude connected to Garmin Connect through an MCP server (a hosted connector from missingmcp.com, a third-party tool: read its privacy policy before signing in).
2. Claude read recent runs, VO2 max and heart rate, set training zones, and built the plan.
3. Each week's sessions are created as Garmin workouts named `RC W[week] [Day] [Type]` and scheduled on the calendar.
4. A scheduled task reviews each Monday, adjusts the next week and refreshes the data.

## Findings that shaped the plan
Most runs were steady to hard effort, so the plan keeps the two club runs as the quality sessions and makes every other run properly easy.

## Notes
- This is general training guidance, not medical advice.
- Not affiliated with Garmin or Anthropic.
