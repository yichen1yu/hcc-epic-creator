# HCC Epic Creator — Cursor Skill

A Cursor IDE skill that automates creating standardized UXD Epic tickets in Jira for the HCC (Hybrid Cloud Console) team on the CPUX board.

## What It Does

When triggered, this skill walks you through a structured workflow to:

1. **Gather details** — epic name, target user, problem description, evidence, assignee
2. **Select the right problem statement label** — intelligently recommends `uxd-data-driven`, `data-driven`, `assumption`, or `undefined` based on your input
3. **Write the full epic description** — using the correct template (data-driven or assumption-based), with a tailored Definition of Done
4. **Set all required fields** — Activity Type, Story Points, Components (HCC, optionally Subscriptions), and labels
5. **Link to parent/related tickets** — Feature tickets as parent, or link to related epics/stories
6. **Generate child stories** — with names, types, story points, activity types, sprint assignment, and structured descriptions
7. **Create everything in Jira** — via the Atlassian MCP, after your review and approval

## Prerequisites

- [Cursor IDE](https://cursor.com/) with Agent mode
- Atlassian MCP connected to your `redhat.atlassian.net` instance
- Access to the **CPUX** Jira project

## Setup

### Option A: Copy into your existing project

Copy the `.cursor/skills/hcc-epic-creator/` directory into your project:

```bash
# From your project root
mkdir -p .cursor/skills
cp -r <path-to-this-repo>/.cursor/skills/hcc-epic-creator .cursor/skills/
```

### Option B: Clone this repo and symlink

```bash
git clone <this-repo-url> ~/hcc-epic-creator
ln -s ~/hcc-epic-creator/.cursor/skills/hcc-epic-creator <your-project>/.cursor/skills/hcc-epic-creator
```

### Option C: Copy to personal skills (available across all projects)

```bash
mkdir -p ~/.cursor/skills
cp -r <path-to-this-repo>/.cursor/skills/hcc-epic-creator ~/.cursor/skills/
```

## Usage

### Trigger with @mention (recommended)

In Cursor's chat, type `@` and select `hcc-epic-creator`, then describe what epic you need:

```
@hcc-epic-creator Create an epic for Subscription Usage page search improvement
```

### Trigger naturally

The skill also activates automatically when you ask things like:
- "Create a Jira epic for the dashboard redesign"
- "Write an epic ticket for notification improvements"
- "Plan sprint work and break it into stories for HCC"

## Skill Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main workflow — the 7-step process the agent follows |
| `problem-statements.md` | Problem statement templates, examples, and label selection guide |
| `story-points.md` | 1-2-3-5-8-13 story point scale with definitions and examples |
| `activity-types.md` | UXD phase definitions (Orient, Explore, Make, Monitor, Enable, Consult) |

## Jira Fields Configured

The skill automatically sets these fields on epics and stories:

- **Summary** — `[UXD EPIC] <name>` for epics
- **Problem Statement Label** — one of the four standardized labels
- **Components** — HCC (always), Subscriptions (auto-detected by topic)
- **Activity Type** — mapped to UXD phases
- **Story Points** — using the team's 1-13 scale
- **Sprint** — stories auto-assigned to the active HCC sprint
- **Parent/Links** — Feature tickets as parent, or issue links for related work

## Contributing

If you want to improve the skill:

1. Edit the files in `.cursor/skills/hcc-epic-creator/`
2. Test by triggering the skill in Cursor
3. Submit a PR with your changes
