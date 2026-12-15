# curious-preplan

A ticket-first planning gate for coding agents, as an [Agent Skill](https://docs.claude.com/en/docs/claude-code/skills).
It loads a Jira ticket, scores it for planning readiness, pushes back when it is not ready,
looks at the relevant parts of the codebase, and hands a standard **Preplan Packet**
to your agent's plan mode or a planner skill.

Built at [curious](https://curious.fi) and used in our own development. Shared as an example
of a skill that sits *between* a human-written ticket and an agent that builds it.

## What it does

1. **Loads the ticket** from Jira over MCP.
2. **Scores it** against five checks: acceptance criteria, bounded scope, named
   dependencies, design doc or assets, open status.
3. **Pushes back** when the score is below 3/5: asks one clarifying question at a time,
   for up to three rounds, then offers a partial plan with the gaps flagged.
4. **Investigates the codebase** briefly, three to five relevant files.
5. **Outputs a Preplan Packet**, a fixed Markdown format that plan mode or a planner skill
   can rely on, with unresolved gaps carried forward.

## Install

Copy the skill folder into your Claude Code skills directory:

```bash
# for yourself, in every project
cp -r skills/curious-preplan ~/.claude/skills/

# or for one project, shared with the team through git
cp -r skills/curious-preplan .claude/skills/
```

It needs a Jira MCP server configured in Claude Code (the skill calls
`mcp__jira__getJiraIssue`).

## Use

```
/curious-preplan CUR-123
/curious-preplan CUR-123 --save    # also write the packet to TASK.md
/curious-preplan CUR-123 --force   # skip the quality gate, still show the score
```

## Local variant: tickets from the repository

`skills/curious-preplan-local` is the same gate, but it reads the ticket from a
`tickets/` folder in the repository instead of Jira, so you can try it without a Jira
connection. Jira is still available with `--jira`.

The [`tickets/`](tickets/) folder has three example tickets written to land at
different scores: a sticky note (2/5), a fair ticket with a gap (4/5) and a ready
ticket (5/5). See [`tickets/README.md`](tickets/README.md) for the expected scores
and the file format.

Try it in this repository:

```bash
mkdir -p .claude/skills && cp -r skills/curious-preplan-local .claude/skills/
claude
```

```
/curious-preplan-local CUR-101    # pushes back, asks clarifying questions
/curious-preplan-local CUR-102    # passes at 4/5, missing design carried into the packet
/curious-preplan-local CUR-103    # straight to the Preplan Packet
/curious-preplan-local tickets/CUR-103.md --save
/curious-preplan-local CUR-123 --jira     # load from Jira instead
```

In your own project, add a `tickets/` folder at the repository root, or point the
skill at another folder with `--tickets <dir>`.

## Adapt it

The skill assumes our conventions: `CUR-` ticket keys and a `CUR-XXXX_short-description`
branch naming scheme. Change those in `SKILL.md` to match your Jira project and your branching.
Study it and adapt it to your own process rather than adopting it as is.

## License

MIT, see [LICENSE](LICENSE).
