# Take-Home Project: Multi-Client Weekly Digest

**Time box: 4–6 hours.** Stop when you hit it — an honest "here's what I'd do
with more time" note beats a gold-plated submission. We are not looking for
volume of code; we're looking at how you think.

## The scenario

You work at an AI agency that runs marketing and sales automation for many
small-business clients. Every Monday, each client should receive a **weekly
digest email** summarizing what happened in their account last week: new leads,
calls booked, deals won, revenue.

You're given:

- `fixtures/clients/` — one YAML config file per client (two clients today,
  more coming every month)
- `fixtures/events.csv` — a raw export of last week's CRM events across all
  clients

Build the digest system.

## Requirements

### 1. Generate the digests

A command that reads the configs and the events file and produces one digest
per client (plain text, Markdown, or HTML — your call) into an output folder.

- Everything client-specific — name, branding, which sections appear, currency,
  the recipient — must come from the client's config file, **never** from code.
- The proof: we will add a third client by dropping in one new YAML file and
  running your command again. If that requires touching any code, the
  submission fails this requirement.

### 2. "Send" the digests — safely

Add a send step. Don't integrate a real email provider — "sending" means
writing the message to an `outbox/` folder (one file per send, with recipient,
subject, body, timestamp).

This is the part we care about most. Treat the outbox as if it were a real
email API charging real money and messaging real customers:

- **Dry-run by default.** Running the send command with no flags shows what
  *would* be sent and sends nothing. Actual sending requires an explicit flag.
- **Kill switch.** Some mechanism that stops all sending immediately without
  editing code or redeploying — and it must work even if the process is
  already running.
- **No double-sends.** If the send command runs twice for the same week (cron
  misfire, fat-fingered rerun, process restarted halfway), no client gets the
  same digest twice. This must survive a process restart — in-memory state
  doesn't count.
- **Rate limit.** No more than one digest per client per 24 hours, enforced
  across restarts too.
- **Loud failures.** If a digest can't be generated or sent for one client,
  the run must say so clearly and keep going for the other clients — never
  silently skip, never crash the whole run.

### 3. README

A short README covering:

- How to run it (exact commands, from a fresh clone).
- The decisions you made and why — especially anything you did differently
  than these instructions suggested.
- What you'd build next, and what you'd change before this ran for 100
  clients in production.
- **How you used AI tools**, if you did. We use them heavily and expect you
  to; this is not a trick question. What we care about is that you can tell
  us what the code does and why every line is there. Be specific: what you
  generated, what you rejected, what you fixed by hand.

## Ground rules

- Any mainstream language is fine. Python or TypeScript/Node preferred (it's
  what we run), but use what makes you fastest.
- Standard libraries and common open-source packages are fine. No paid
  services, no real email/SMS providers, no cloud account needed. It must run
  entirely locally.
- Use git from the start and commit as you go — we read the history.
- Tests where they earn their keep. We'd rather see three tests on the
  dedup/rate-limit logic than thirty on formatting.

## Deliverable

A git repo (zip or private repo link) containing the code, the README, and
your `.git` history. We'll run it on the fixtures, then add a third client
config and run it again, then try our best to make it double-send.

## What happens next

A 45–60 minute call where you walk us through it and we change requirements
live ("digests are now daily", "one client wants SMS instead") to see how the
design bends.
