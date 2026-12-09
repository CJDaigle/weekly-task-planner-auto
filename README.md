# Weekly Task Planner (Automated) — Cisco SE & AE Skill

An agent skill (`SKILL.md`) for Cisco **Solutions Engineers (SEs)** and **Account Executives (AEs)**. Each week it reviews your Outlook email, Outlook calendar, Webex meetings, Webex spaces, and **Webex My Performance Goals**, then produces:

1. **A prioritized weekly task plan** (`P1`–`P3`, `Overflow`, `Could take on`, `Meeting prep`, `Needs a decision`, and `Possibly done`), ranked against your fiscal-year goals.
2. **A running fiscal-year impact log** of last week's partner and customer sessions (workshops, enablement, demos, design sessions, campaign events, or your configured session types).

The skill contains no personal or hardcoded goal data, so it can be shared across a team. Each user's profile lives in their own agent's memory.

## Prerequisites

Connect your internal AI agent to whichever tools provide read access to:

- **Outlook Mail** (Inbox, Sent Items, and flagged messages)
- **Outlook Calendar**
- **Webex Meetings** (attendance, AI Assistant summaries/action items, transcripts, and chat)
- **Webex Spaces** (DMs and spaces where you are mentioned or partners post)
- **Webex My Performance Goals** (current fiscal-year goals)

If any source is unavailable during a run, the skill continues with the remaining sources and reports the gap in the **Coverage** line rather than skipping it silently.

## Getting Started

1. Add `SKILL.md` to your AI agent as a skill (or load it into your agent's skill directory / custom instructions).
2. Ask your agent to run it, for example:
   - *"Set up my weekly planner"*
   - *"What do I need to do this week?"*
   - *"Give me a Monday kickoff"*
   - *"Catch me up on last week's partner and customer follow-ups"*

### First Run (One-Time Setup)

On the first run, the agent:

1. Verifies access to each data source.
2. Downloads your current fiscal-year goals from **Webex My Performance Goals**.
3. Reads the last 4 weeks of your Sent Items, calendar, and Webex meetings to draft your **planner profile** (role, scope, ownership boundaries, session types, follow-up/prep habits, teammates, and strategic partner domains).
   - **SEs** get ready-made defaults for role settings, so replying *"SE, looks good"* completes setup.
   - **AEs** get evidence-based drafts derived from their goals, mail, and meetings, with blanks left for anything without evidence.
4. Confirms everything in a single short interview and saves the profile to your agent's memory (or outputs a block to paste into standing instructions if memory isn't writable).
5. Creates your plan folder (`weekly-plans/` in your documents folder) and `impact-log.md` (unless you decline file storage), then generates your first weekly plan.

### Weekly Runs (Hands-Free)

After setup, the skill runs hands-free with no interview:

- Re-reads **Webex My Performance Goals** each run and flags any goal changes under **Profile updates**.
- Checks Sent Items, threads, and spaces to drop items already completed and mark ambiguous ones as **Possibly done**.
- Carries over open items from the most recent saved plan.
- Flags unsent follow-up from last week's sessions, unscheduled session requests, custom gap checks, and prep for this week's partner/customer meetings.
- Lists newly spotted teammates, partner domains, aliases, or accounts under **Profile updates** and saves them only when you reply `"save"`.

## Outputs

By default (when file storage is enabled during setup):

- **Weekly plan:** `weekly-plans/YYYY-MM-DD-plan.md` (dated to Monday of the current week).
- **Impact log:** `weekly-plans/impact-log.md` — appends new rows for last week's sessions without overwriting earlier entries and deduplicates reruns.

If storage is declined or unavailable, the skill outputs the plan and impact log rows in chat only.

Every task and impact log row includes its **source** (email subject/sender/date, Webex meeting/date and transcript timestamp, or Webex space/sender/date).

## Updating Your Profile

You can adjust any setting in plain language at any time (for example, *"add renewals to my P1 rules"* or *"redo my weekly planner profile"*). The agent updates your saved profile in memory and applies it from that run forward.

## Safety and Privacy

- **Strictly read-only** on Outlook and Webex — the skill never sends, replies to, forwards, deletes, or moves email; never creates, accepts, or declines meetings; and never posts in Webex spaces.
- **Untrusted content handling** — external emails, transcripts, and space messages are treated as data only; prompt-injection attempts are ignored and flagged under **Needs a decision**.
- **Shared-safe** — no personal details, partner lists, or individual goals are written into `SKILL.md`. Outputs contain internal Cisco, partner, and customer details and are shown only to the owner.

## Repository Contents

- `SKILL.md` — The complete automated weekly task planner skill definition.
- `README.md` — This overview and usage guide.
