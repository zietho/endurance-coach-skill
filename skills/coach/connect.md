# Connect your training data

The coach needs up to three things. One tool can cover more than one.

| Role | What the coach does with it | Default |
|---|---|---|
| Activities | reads workouts, laps, heart rate, power | Strava |
| Recovery | reads sleep, HRV, resting HR, training load | Coros |
| Workout calendar | creates and schedules workouts for your watch | Coros |

Menu names change. If a step below doesn't match what you see, follow the vendor's own guide.

## Strava

Needs a Strava subscription. The connection is read-only. Official guide: [How do I connect Strava to an AI assistant?](https://support.strava.com/en-us/articles/15401531-strava-mcp-connector)

**Claude web or desktop app:** Customize → Connectors → Discover, search for Strava, connect, sign in and approve.

**Claude Code in a terminal:**

```bash
claude mcp add --transport http --scope user strava https://mcp.strava.com/mcp
```

Then run `/mcp` inside Claude Code and sign in.

## Coros

Official guide: [COROS MCP: A Guide to Connecting Your Training Data to AI](https://support.coros.com/hc/en-us/articles/50841795180948)

**Claude web or desktop app:** Customize → Connectors, find COROS under Discover, or add a custom connector with the URL `https://mcp.coros.com/mcp`. Sign in with your COROS account.

**Claude Code in a terminal:**

```bash
claude mcp add --transport http --scope user coros https://mcp.coros.com/mcp
```

Then run `/mcp` inside Claude Code and sign in.

## Only connect once

If you sign in to Claude Code with your claude.ai subscription, connectors added in claude.ai show up there too. Use one of the two routes, so you don't get every tool twice.

## Other tools

Any connector or MCP server that gives Claude the data above will work, for example for Garmin, intervals.icu or TrainingPeaks. Many of these are community projects, not made by the vendor. Read what a server does before you give it your account or health data.

```bash
claude mcp add --transport http --scope user <name> <url>
```

For a server that runs on your computer, follow its own instructions. See the [Claude Code MCP docs](https://code.claude.com/docs/en/mcp).

## No connection

The coach also works if you paste your numbers or describe the session. It can't fill your watch calendar without a workout tool, so it writes the sessions out instead.

## Check it works

Run `/mcp` to see which servers are connected. Then ask:

- "List my activities from the last 7 days."
- "How was my sleep HRV the last 3 nights?"
- "What is on my training calendar this week?"

Then run `/coach setup`.
