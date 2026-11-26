# endurance-coach-skill

A [Claude Code](https://claude.com/claude-code) skill that acts as an endurance coach for running, cycling, swimming and triathlon. It reads your training data from Strava, Coros or other tools you connect, keeps its memory in a few Markdown files, and answers with short, concrete advice.

## What it does

| Command | What it does | When |
|---|---|---|
| `/coach setup` | Asks about your races, time and history, and creates your training files | Once |
| `/coach` | Picks for you: readiness check, workout check, or the next sessions | Any time |
| `/coach ready` | Checks sleep and HRV: go, Zone 2 instead, or skip | Morning of a key session |
| `/coach check today` | Looks at one workout: pace, heart rate, power, laps, against the plan | After a key session |
| `/coach week` | Writes the weekly log, compares planned and done, proposes next week | Sunday or Monday |
| `/coach workouts next week` | Puts the week's workouts in your watch calendar (Coros by default) | After the weekly review |
| `/coach plan: <what changed>` | Updates the season plan after a test, illness or a missed week | When something changes |

## See an example

[Alex's season](example/README.md) shows the training files filled in for a made-up athlete.

## Setup

You need Claude Code, in a terminal or in the Code tab of the Claude desktop app.

### 1. Install the skill

Pick a folder for your training notes. From a clone of this repository:

```bash
mkdir -p ~/training-notes/.claude/skills
```

```bash
cp -R skills/coach ~/training-notes/.claude/skills/
```

### 2. Connect your data

In the Claude app, add the connectors under Customize → Connectors. In a terminal:

```bash
claude mcp add --transport http --scope user strava https://mcp.strava.com/mcp
```

```bash
claude mcp add --transport http --scope user coros https://mcp.coros.com/mcp
```

Run `/mcp` in Claude Code to sign in. Strava needs a subscription and is read-only. Use whichever tools you like: [connect.md](skills/coach/connect.md) covers both routes, other tools and working without any connection.

### 3. Meet your coach

Start Claude Code in your training folder and run:

```
/coach setup
```

## How it remembers

Everything lives in `training/` as plain Markdown, so you can read and edit it (it also works as an Obsidian vault).

| File | Holds |
|---|---|
| `state.md` | One page: thresholds, zones, this week. Read first every time |
| `plan.md` | Season plan and the ground rules |
| `learnings.md` | What works for you and what didn't |
| `principles.md` | The general coaching rules, with sources |
| `history.md` | The gist of past training |
| `log/` | One short note per week |
| `workout-library.md`, `strength.md`, `swim-drills.md` | Sessions and drills |

## Tips

- Tell it what the data can't show: how a session felt, sleep, niggles, plans.
- Start a new session for each check-in. The files carry the memory, and long chats cost more.
- A smaller model is fine for `check`, `week` and `workouts`. Use a bigger one for `plan`.

## Privacy

Your training files hold health data. If you put them in a git repository, keep it private.

## Disclaimer

This is not medical or professional coaching advice. See a doctor about pain, illness or health worries. The sources in `principles.md` are summaries, so check them before relying on them. Not affiliated with Strava, Coros or Anthropic.

## License

[MIT](LICENSE)
