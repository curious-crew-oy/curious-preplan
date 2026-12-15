# Example tickets

Tickets for the `curious-preplan-local` skill, which reads tickets from this folder
instead of Jira. One ticket per file, named after its key: `CUR-123.md`, or
`CUR-123_short-description.md`.

The three examples are written to land at different points of the skill's
readiness rubric, so you can see how the gate behaves:

| Ticket | What it is | Expected score | What the skill does |
|---|---|---|---|
| [CUR-101](CUR-101.md) | A sticky note: "Improve search", three short sentences, a dependency with no owner | 2/5 | Pushes back and asks one question at a time |
| [CUR-102](CUR-102.md) | A fair ticket: clear criteria, but a UI change with no design | 4/5 | Passes the gate, carries the missing design into the packet |
| [CUR-103](CUR-103.md) | A ready ticket: criteria, contract, design, owned dependency, scope limits | 5/5 | Goes straight to the Preplan Packet |

Expected scores per rubric item:

| Check | CUR-101 | CUR-102 | CUR-103 |
|---|---|---|---|
| 1. Acceptance criteria | FAIL: nothing to check off | PASS: button, 30 days on the account page | PASS |
| 2. Bounded scope | FAIL: "Improve search" | PASS | PASS |
| 3. Dependencies named | FAIL: "the data team", no owner or ticket | N/A: none mentioned | PASS: CUR-98, owner named, done |
| 4. Design doc / assets | N/A: no UI, schema or API change of our own | FAIL: new button, no Figma | PASS: Figma link and API payload |
| 5. Status is open | PASS: To Do | PASS: Backlog | PASS: Ready |

CUR-101 can also score 1/5 if the agent reads the new search index as a schema change
without a schema diff. Either way it stays under the threshold of 3.

## Format

Jira fields go in YAML frontmatter, the ticket text in Markdown sections below it.

```markdown
---
key: CUR-123
title: Short imperative title
type: Story            # Story, Task, Bug, Spike
status: To Do          # To Do, Backlog, Ready, In Progress, Done, ...
assignee: Name or Unassigned
reporter: Name or role
epic: CUR-90 (Epic name) or None
links:                 # Jira issue links and documents
  - type: is blocked by
    target: CUR-98 Title of the blocking ticket
    owner: Name
    status: Done
  - type: is documented by
    target: https://www.figma.com/design/...
attachments:           # file names, or paths relative to this folder
  - screenshot.png
---

## Description
## Acceptance criteria
## Comments
```

Only `key`, `title` and `status` are required. Any section may be missing; the skill
scores what is there. Other sections, such as `API contract` or `Out of scope`, are
read as part of the ticket.
