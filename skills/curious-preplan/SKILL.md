---
name: curious-preplan
version: 0.3.1
description: |
  Ticket-first planning gate. Load a Jira ticket (CUR-XXXX), score it for planning
  readiness, push back if it's not ready, investigate the relevant codebase areas,
  then output a standard preplan packet to feed into /plan or a specialized planner
  skill. Planner skills should prefer this packet format when present, but may also
  accept freeform planning input.
  Use when asked to "/curios-preplan CUR-5123" or "preplan CUR-5123" or "plan ticket 
  CUR-5".
allowed-tools:
  - Bash
  - Read
  - Glob
  - Grep
  - AskUserQuestion
  - mcp__jira__getJiraIssue
---

## Step 1: Extract the ticket ID

Extract the Jira ticket ID from the invocation (pattern: `CUR-\d+`).

If no ticket ID is found, use AskUserQuestion to ask: "Which Jira ticket are you
planning? (e.g., CUR-5123)"

Check for flags in the invocation:
- `--force` → skip quality threshold, still show score
- `--save` → write plan to `TASK.md` in addition to showing inline

## Step 2: Load the ticket

Call `mcp__jira__getJiraIssue` with the ticket ID.

**Stop immediately if:**
- MCP unavailable → "Jira MCP not configured. Add it to your Claude Code MCP settings."
- Ticket not found / permission denied → "CUR-XXXX not found. Check the ID and your Jira permissions."
- Network failure → Retry once. If it fails again: "Could not reach Jira. Check your connection."

**Extract:** title, description, acceptance criteria (or AC section in description/comments),
status, attachments, linked issues (especially "is documented by"), epic link field, assignee.

**If status is Done / Closed / Archived / Cancelled:**
Use AskUserQuestion: "CUR-XXXX is marked [status]. Planning a closed ticket?"
- A) Continue anyway
- B) Stop — I'll pick the right ticket

## Step 3: Score the rubric

Evaluate all 5 items. Show score and a one-line rationale for each.

```
## Ticket Quality: CUR-XXXX — [title]

1. Acceptance criteria   [PASS/FAIL] — [rationale]
2. Bounded scope         [PASS/FAIL] — [rationale]
3. Dependencies named    [PASS/N/A]  — [rationale]
4. Design doc / assets   [PASS/FAIL/N/A] — [rationale]
5. Status is open        [PASS/FAIL] — [rationale]

Score: X/5
```

**Scoring rules:**

**1. Acceptance criteria**
PASS: description or AC section contains at least one verifiable outcome.
Verifiable = someone could check a checkbox when it's done.
Examples that PASS: "User sees 429 after 5 failed logins", "Admin can filter by date range",
"API returns empty array (not null) when no results".
Examples that FAIL: "Improve the login flow", "Fix the bug", "Look into performance".

**2. Bounded scope**
PASS: clear definition of done, or task is atomic enough that "done" is obvious.
FAIL: title or description uses open-ended language — "improve", "investigate",
"look into", "refactor broadly", "clean up", "enhance".
Exception: a spike ticket explicitly time-boxed ("2h investigation") scores PASS.

**3. Dependencies named**
PASS: no blocking dependencies mentioned, OR any mentioned dependency has a named owner
or linked ticket.
N/A: ticket makes no mention of dependencies (scores as PASS).
FAIL: description says "waiting on X team" or "need Y" without a named person or ticket.

**4. Design doc / assets**
Determine ticket type from title + description, then check:
- UI change detected → PASS if Figma link or screenshot present in description/attachments.
- Schema / DB change detected → PASS if migration script, schema diff, or ERD is linked.
- New API contract detected → PASS if payload example or OpenAPI/contract doc is linked.
- None of the above → N/A (counts as PASS).
Check: (1) Jira "is documented by" links, (2) URLs in description, (3) attachments list.

**5. Status is open**
PASS: Open, In Progress, To Do, Backlog, Ready, or similar active state.
FAIL: Done, Closed, Archived, Cancelled, Won't Do, Duplicate.

## Step 4: Branch on score

### Score ≥ 3 (or --force used) → Skip to Step 6

If `--force` was set, add to plan output: `⚠️ Quality check bypassed (--force). Score: X/5.`

### Score < 3 → Clarification loop

Address failing items one at a time via AskUserQuestion. Priority order:
**AC (1) → Scope (2) → Dependencies (3) → Design doc (4)**

Ask one question per round. Use plain language:

- **AC failing:** "The ticket doesn't have a verifiable acceptance criterion.
  What's the specific outcome that tells you this feature is done? (e.g., 'User
  sees X when Y happens')"

- **Scope failing:** "The scope feels open-ended — 'improve' or 'investigate'
  doesn't tell me where to stop. What's the smallest version of this that counts
  as shipped?"

- **Dependencies failing:** "There's a dependency mentioned without an owner.
  Who owns [X] and when will it be available? (Name or ticket link)"

- **Design doc failing:** "This looks like it involves [UI/schema/API] changes.
  Is there a Figma file, migration script, or API contract? Paste the link, or
  describe what's changing."

After each answer, re-score the failing items. Update and re-show the score block.

**After 3 rounds without reaching score ≥ 3**, use AskUserQuestion:
"Still at X/5 after 3 rounds. How do you want to proceed?"
- A) Generate a partial plan with gaps flagged (I'll fill them in during implementation)
- B) Stop — I'll update the ticket and re-run `/curious-preplan CUR-XXXX`

If A → proceed to Step 5.
If B → "Run `/curious-preplan CUR-XXXX` again once the ticket is updated." Stop.

## Step 5: Partial plan (gap-flagged)

Generate the plan normally but mark each missing piece:

```
⚠️ GAP: No acceptance criteria — define "done" before starting implementation.
⚠️ GAP: UI changes detected but no Figma link — confirm design before building.
```

Then continue to Steps 6, 7, and 8.

## Step 5.5: Output contract

The final output from this skill is a standard planner input format called a
`Preplan Packet`. Generate it every time, even in partial-plan mode.

This packet is intended to be:
- the preferred input format for standard planner flows and specialized planner skills
- human-readable when used with the standard planning mode of AI tools
- resilient to missing information by carrying explicit gaps forward

Planner skills may also accept freeform input, but this skill should always emit the
packet format below so downstream planning can rely on stable headings.

## Step 6: Codebase investigation

Before generating output, investigate the codebase to enrich the context.
Keep this lightweight — the goal is orientation, not a full audit.

From the ticket content, identify:
- What feature area / domain is this touching? (auth, billing, routing, etc.)
- Are there keywords, endpoint names, or component names mentioned in the ticket?

Then search for the most relevant files:
```bash
# Search for mentioned terms, file names, or route patterns from the ticket
# Use Grep for keyword matches, Glob for file patterns
# Limit to 3-5 most relevant files — don't read everything
```

For each file found, note:
- What it does (1 line)
- The existing pattern (how similar things are currently done)
- Any constraints or gotchas visible from a quick read

If the codebase investigation turns up nothing relevant (greenfield area, new module),
note that too — "No existing code found for this area."

**Time-box:** If you can't find relevant files in 3 searches, stop and proceed.
Don't spend more than 60 seconds on investigation.

## Step 7: Generate enriched context

This output is the starting point for `/plan` or any planner skill. It must follow
the `Preplan Packet` format below exactly, using the same section headings and order.

Formatting rules:
- Keep the output in Markdown.
- Keep all top-level headings exactly as written below.
- Omit only the optional sections explicitly marked optional.
- Use `Unknown` when a required scalar field cannot be determined.
- Preserve `CUR-XXXX` ticket IDs, file paths, endpoint names, and other literals exactly.
- If there are no open questions, write `- None identified.` instead of omitting the section.
- If there are no gaps, write `- None.` in `### Gaps`.

```
## Preplan Packet

### Ticket
- ID: CUR-XXXX
- Title: [ticket title]
- Status: [ticket status]
- Readiness: [ready | partial | forced]
- Score: [X/5]

### Problem
[2-3 sentences describing what needs to change and why. Keep this implementation-free.]

### Acceptance Criteria
- [Explicit, verifiable outcome]
- [Explicit, verifiable outcome]

### Dependencies
- [Named dependency, owner, and status]
- None identified.

### Evidence
- Jira: [key details from the ticket that matter for planning]
- Docs/Links: [design doc, Figma, API contract, schema diff, or `None found`]
- Code signals: [terms, routes, components, tables, flags, or `None found`]

### Codebase Context
- [path] — [what it does]
  Pattern: [existing implementation pattern to follow]
  Constraints: [important gotcha, coupling, or invariant]
- No existing code found for this area.

### Suggested Approach
- [Smallest obvious implementation direction]
- [Optional second step if it naturally follows]

### Open Questions
- [Unknown that could affect implementation or planning]
- None identified.

### Gaps
- [Missing info that should be resolved before or during planning]
- None.

### Planner Notes
- Use this packet as the primary planning input.
- Planner skills may enrich or reorganize it, but should preserve any unresolved gaps.
```

Field guidance:
- `Readiness` = `ready` when score is at least 3 without `--force`; `partial` when proceeding with unresolved gaps after the clarification loop; `forced` when `--force` is used.
- `Dependencies` should include explicitly named blockers only. If none are known, write `- None identified.`
- `Evidence` should stay short and factual. Do not dump the full ticket.
- `Codebase Context` should include 1-5 bullets max. If nothing relevant is found, use the fallback line from the template.
- `Suggested Approach` should describe a likely path, not a full task breakdown.
- `Gaps` must include every unresolved issue carried forward from partial-plan mode.
- `Planner Notes` should always be present so downstream planner skills know this is the canonical packet format.

If `--save` was set, write the output to `TASK.md`:
```bash
cat > TASK.md << 'EOF'
[output here]
EOF
echo "Saved to TASK.md"
```

## Step 8: Branch setup (optional)

Use AskUserQuestion:
"Set up the git branch for CUR-XXXX?"
- A) Yes — show me the command
- B) No — I'll handle it myself

If A, run these steps:

```bash
# 1. Detect production branch (master or main)
PROD_BRANCH=$(git branch -a | grep -E "^\*? *(master|main)$" | head -1 | tr -d '* ')

# 2. Check if a feature/epic branch exists (if ticket has an epic link)
git branch -a | grep -i "Feature/CUR-<epic-key>" 2>/dev/null
```

Derive a short description from the ticket title: lowercase, hyphen-separated, 2-4 words
(e.g. ticket "OTA update banner not showing" → `ota-update-banner`).

Then run the appropriate command:

```bash
# If already on CUR-XXXX_*:
#   → note "✓ Already on the right branch" and skip

# If feature/epic branch exists:
git checkout -b CUR-XXXX_short-description Feature/CUR-EPIC

# Otherwise — base from production branch:
git checkout $PROD_BRANCH && git pull && git checkout -b CUR-XXXX_short-description
```

**Never base on `development` or any integration branch — always production branch or feature branch.**

If B, skip silently.
