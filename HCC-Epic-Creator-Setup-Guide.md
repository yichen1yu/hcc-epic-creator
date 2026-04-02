# HCC Epic Creator — Setup & Usage Guide

## What is this?

The HCC Epic Creator is a Cursor IDE skill that automates creating standardized UXD Epic tickets in Jira for the HCC team on the CPUX board. It generates fully structured epics with problem statements, Activity Type, Story Points, Definition of Done, labels, components, and child stories — all created directly in Jira.

---

## Prerequisites

Before you can use this skill, you need three things:

### 1. Cursor IDE

Download and install Cursor from [cursor.com](https://cursor.com). Cursor is an AI-powered code editor built on VS Code. The skill runs inside Cursor's Agent chat mode.

### 2. Atlassian MCP Plugin

The skill creates Jira tickets through Cursor's Atlassian MCP (Model Context Protocol) integration. You need to connect it to your Red Hat Atlassian account.

**To set up the Atlassian MCP in Cursor:**

1. Open Cursor Settings (Cmd + , on Mac)
2. Go to **MCP** in the sidebar
3. Click **+ Add new MCP server**
4. Search for and install the **Atlassian** MCP plugin
5. Follow the authentication flow to connect your Red Hat Atlassian account (`redhat.atlassian.net`)
6. Verify the connection by opening Agent chat and asking: "List my visible Jira projects"

### 3. Access to the CPUX Jira Project

You need to have access to the **Core Platforms UX (CPUX)** project on `redhat.atlassian.net`. If you don't have access, request it from your team lead.

---

## Installation

### Step 1: Get the skill files

Clone the repository:

```
git clone https://github.com/yichen1yu/hcc-epic-creator.git
```

### Step 2: Copy into your project or personal skills

**Option A — Per-project (recommended for team repos)**

Copy the skill folder into your project's `.cursor/skills/` directory:

```
mkdir -p <your-project>/.cursor/skills
cp -r hcc-epic-creator/.cursor/skills/hcc-epic-creator <your-project>/.cursor/skills/
```

This makes the skill available to anyone who clones the project.

**Option B — Personal (available across all your projects)**

Copy to your personal Cursor skills directory:

```
mkdir -p ~/.cursor/skills
cp -r hcc-epic-creator/.cursor/skills/hcc-epic-creator ~/.cursor/skills/
```

### Step 3: Verify

Open Cursor in your project. Open the Agent chat (Cmd + L). The skill should now be available.

---

## How to Use

### Trigger the skill

In Cursor's Agent chat, you can trigger the skill in two ways:

**Method 1: @ mention (most reliable)**

Type `@` in the chat, select `hcc-epic-creator` from the list, then describe your epic:

```
@hcc-epic-creator Create an epic for Subscription Usage page search improvement
```

**Method 2: Natural language**

Just ask the agent to create an epic. It will automatically detect that the skill applies:

```
Create a Jira epic for dashboard notification improvements
```

### What happens next

The skill walks you through a 7-step workflow:

1. **Gathers details** — Asks you about the epic name, target user, problem, evidence, and assignee
2. **Checks for parent tickets** — Asks if there's a Feature ticket or related epic to link to
3. **Selects the problem statement label** — Recommends one of: `problem-statement-uxd-data-driven`, `problem-statement-data-driven`, `problem-statement-assumption`, or `problem-statement-undefined`
4. **Writes the epic description** — Full markdown description with What, Problem Statement, and Definition of Done sections
5. **Sets all fields** — Activity Type, Story Points, Components (HCC, optionally Subscriptions), and labels
6. **Creates the epic in Jira** — After you review and approve
7. **Generates child stories** — Proposes a list of stories with names, types, points, activity types, and sprint assignment. You review and pick which ones to create.

**You stay in control at every step.** The agent always shows you the draft before creating anything in Jira.

---

## What Gets Created

### Epic ticket fields

| Field | How it's set |
|-------|-------------|
| Summary | `[UXD EPIC] <your epic name>` |
| Description | Structured with What, Problem Statement, and Definition of Done sections |
| Label | One of the four problem-statement labels |
| Components | HCC (always), Subscriptions (auto-detected by topic) |
| Activity Type | Mapped to UXD phases: Orient, Explore, Make, Monitor, Enable, Consult |
| Story Points | 1, 2, 3, 5, 8, or 13 based on complexity |
| Assignee | Looked up by name or email |
| Parent | Set if a Feature ticket exists |
| Links | Created if related epics/stories exist |

### Child story fields

| Field | How it's set |
|-------|-------------|
| Summary | Descriptive story name |
| Description | Structured with What and Definition of Done sections |
| Components | Same as parent epic |
| Activity Type | Inherited from epic or set individually |
| Story Points | Estimated per story |
| Sprint | Auto-assigned to the active HCC sprint |
| Parent | Linked to the epic |

---

## Problem Statement Labels — Quick Reference

| Label | When to use |
|-------|-------------|
| `problem-statement-uxd-data-driven` | Evidence from UX research: usability testing, surveys, user interviews |
| `problem-statement-data-driven` | Evidence from non-UX sources: support tickets, PM analytics, competitive analysis |
| `problem-statement-assumption` | No validated data; based on anecdotal feedback or team observations |
| `problem-statement-undefined` | No problem statement needed (rare edge case) |

---

## Activity Types — Quick Reference

| Phase | Use when... |
|-------|-------------|
| Orient | Early-stage opportunity identification, problem discovery, strategic planning |
| Explore | Generating ideas, ideation, journey maps, user research, concept work |
| Make | Finalizing design, prototyping, testing, iterating, detailed specs |
| Monitor | Measuring outcomes, analytics review, post-launch evaluation |
| Enable | Internal UXD team improvements, process changes, documentation |
| Consult | Reactive work prompted by an external team, quick reviews |

---

## Story Points — Quick Reference

| Points | Definition | Examples |
|--------|-----------|----------|
| 1 | Extremely straightforward, no risk | Update spacing, fix a typo |
| 2 | Straightforward, little risk | Tweak wireframes, simple user flow |
| 3 | Fairly straightforward, some minor risks | Draft a new screen, prepare for review |
| 5 | Requires investigation and collaboration | New UX flow, conduct interviews |
| 8 | Big task, challenging, high risk | Full pattern definition, multi-feature research |
| 13 | Too big — split it up | Break down before pointing |

---

## Troubleshooting

**"The skill isn't showing up when I type @"**
- Make sure the files are in `.cursor/skills/hcc-epic-creator/` (either in your project or `~/.cursor/skills/`)
- Restart Cursor after copying the files

**"Atlassian MCP isn't connecting"**
- Check that the Atlassian MCP plugin is installed in Cursor Settings > MCP
- Re-authenticate if your session expired
- Make sure you're connecting to `redhat.atlassian.net`

**"I get permission errors when creating tickets"**
- Verify you have access to the CPUX project
- Check that your Atlassian account has create permissions

**"Activity Type or Story Points aren't showing up on tickets"**
- These use custom fields (`customfield_10464` and `customfield_10028`). If you're on a different Jira project, the field IDs may differ.

---

## Contributing

To improve the skill:

1. Edit the files in `.cursor/skills/hcc-epic-creator/`
2. Test by triggering the skill in Cursor
3. Submit a PR to [github.com/yichen1yu/hcc-epic-creator](https://github.com/yichen1yu/hcc-epic-creator)

---

## File Reference

| File | Purpose |
|------|---------|
| `SKILL.md` | Main workflow instructions (the 7-step process) |
| `problem-statements.md` | Problem statement templates and real HCC examples |
| `story-points.md` | Story point scale with definitions |
| `activity-types.md` | UXD phase definitions and selection guide |

---

*Last updated: April 2026*
*Maintained by the HCC UXD team*
