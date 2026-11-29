---
name: jira
version: 0.4.6
description: "Drive Jira issue-tracking workflows from the command line. Read issues, search with JQL or filter flags, create/edit/assign issues, move them through workflow transitions, read/post/edit/delete comments, log and correct worklogs (time tracking), and discover valid field values (components, versions, issue types, statuses, priorities, labels, custom selects). Every mutating command accepts --dry-run, and a read-only posture (defaults.read_only / JIRA_CLI_READ_ONLY=1, overridable via --allow-writes) blocks writes before they leave the CLI. Use when the user gives a Jira issue key (like PROJ-123) or URL, or mentions a Jira ticket/issue; asks to find or summarise issues; run JQL; create/edit/assign an issue; transition an issue (start progress, close, reopen); read or post a comment; log work or time spent, or ask what they logged this week; browse projects; asks which values a field allows; check which Jira user they are; or wants a dry-run / read-only session. Works with Jira Cloud and Data Center / Server."
metadata:
  requires:
    bins: ["jira-cli"]
  cliHelp: "jira-cli --help; jira-cli issue --help; jira-cli issue search --help"
---

# jira

`jira-cli` reads and writes a Jira instance for you. Output is JSON by
default; errors are JSON on stderr with a `category`, a `hint` and
`next_steps`.

## Golden rule — resolve to an issue key first

Jira operations act on an **issue key** (`PROJ-123`). If the user gives a URL,
pass it directly: every command accepts a `/browse/...` URL, a board URL with
`?selectedIssue=`, or a bare key, and resolves the key itself. If the user
gives only a *topic* or *description*, do **not** guess a key — run
`jira-cli issue search` first, then act on the key from the hit.

## Decision tree

- User gave an **issue key or URL** and wants its content → `issue get`.
- User describes a topic / keywords but no key → `jira-cli issue search`
  (see [searching-jql.md](references/searching-jql.md)), then `issue get`.
- User wants to **create** an issue → `issue create` (see
  [writing-issues.md](references/writing-issues.md)).
- User wants to **edit** summary/description/priority/labels → `issue edit`.
- User wants to **assign** an issue → `issue assign --to <user>` (or
  `--unassign`); Cloud name/email queries resolve with `user resolve`.
  Data Center requires a known username; resolution there is only passthrough.
- User wants to **move an issue through its workflow** (start progress, mark
  done, close, reopen) → `issue transitions <key>` to see what is available,
  then `issue transition <key> --to <name-or-id>`.
- User wants the **comments** on an issue → `comment list`; to post one →
  `comment add`; to edit or delete one → `comment update` / `comment delete`
  (see [writing-issues.md](references/writing-issues.md)).
  Replies to people follow [replying-to-people.md](references/replying-to-people.md).
- User wants to **log work / record time spent** on an issue → `worklog add`;
  to see what is logged → `worklog list`; to correct or remove an entry →
  `worklog update` / `worklog delete`
  (see [tracking-time.md](references/tracking-time.md)).
- User asks **what they (or someone) logged** over a period ("my hours this
  week", a timesheet, a worklog report) → `worklog search --author me
  --since 7d`. A bounded window is required, and the result is only as
  complete as what that account can browse — say so rather than implying a
  total (see [tracking-time.md](references/tracking-time.md)).
- User wants to browse **projects** → `project list` / `project get`.
- User asks **which values a field allows** (components, versions, issue
  types, statuses, priorities, labels, a custom select field), or a value you
  passed was rejected / matched nothing → the metadata discovery commands
  (see [discovering-metadata.md](references/discovering-metadata.md)).
- User asks **who they are** / which Jira account is in use → `whoami`.
- A command fails → read the JSON error on stderr and follow `next_steps`
  (see [errors-and-exit-codes.md](references/errors-and-exit-codes.md)).
- Nothing is configured yet → [getting-started.md](references/getting-started.md).

## Commands

```
jira-cli issue get <key|url>           # one issue, normalized fields
jira-cli issue search [jql]            # JQL search (or compose via flags)
jira-cli issue create                  # create (--project --type --summary ...)
jira-cli issue edit <key>              # update summary/description/priority/labels
jira-cli issue assign <key> --to <u>   # change assignee (--unassign clears)
jira-cli issue transitions <key>       # transitions available right now
jira-cli issue transition <key> --to X # move through the workflow
jira-cli comment list <key>            # comments, oldest first
jira-cli comment add <key> --body ...  # post a comment
jira-cli comment update <id> --issue <key> --body ...
jira-cli comment delete <id>... --issue <key> --yes
jira-cli worklog list <key>            # worklogs on an issue, oldest first
jira-cli worklog add <key> --time-spent "3h 20m" [--started ...] [--comment ...]
jira-cli worklog update <id> --issue <key> --time-spent 2h
jira-cli worklog delete <id>... --issue <key> --yes
jira-cli worklog search --since 7d     # one user's worklogs across issues
jira-cli project list [--query q]      # projects visible to the user
jira-cli project get <key>
jira-cli project components <key>      # valid components in the project
jira-cli project versions <key>        # valid fix/affects versions
jira-cli project issuetypes <key>      # what `issue create --type` accepts
jira-cli project statuses <key>        # workflow statuses per issue type
jira-cli priority list                 # what --priority accepts
jira-cli label list                    # labels in use (Cloud only)
jira-cli field list --project K --type T     # create-screen fields
jira-cli field options <field> --project K   # a field's allowed values
jira-cli user resolve <selector>       # what assignee flags accept
jira-cli whoami                        # the authenticated user
jira-cli doctor                        # config / credentials / connectivity
jira-cli skill status|install          # this Skill's install state
```

Every write (`issue create/edit/assign/transition`, `comment add/update/delete`,
`worklog add/update/delete`) takes `--dry-run`; `comment delete` and
`worklog delete` additionally need `--yes`. See
[safety-modes.md](references/safety-modes.md).

## Bodies are plain text (Cloud/DC asymmetry)

Descriptions and comment bodies are **plain text in, plain text out** on both
flavors:

- **Cloud (REST v3)** stores rich text as ADF. The CLI converts your text to
  ADF paragraphs on write (blank line = new paragraph) and flattens ADF to
  text on read. Rich nodes (tables, panels) degrade to their text content.
- **Data Center (REST v2)** takes strings verbatim; Jira wiki markup renders
  server-side.

Do not paste raw ADF JSON or expect markdown to render on Cloud. Details in
[writing-issues.md](references/writing-issues.md).

## Large result sets

`issue search`, `comment list` and `project list` return a `{items, next,
has_more}` envelope. By default they return one page; when `has_more` is true,
pass `--cursor` with the `next` value to read the following page. Use `--all`
only when the task requires complete coverage of a suitably narrow query.
`--limit N` sets each request's page size, not a total cap. Start with the
smallest useful page and stop when you have enough evidence. `--format ndjson`
prints only item rows on stdout. An incomplete page emits a compact stderr
notice containing `_notice.pagination.next`, `_notice.pagination.has_more`, and
`_notice.next_steps`; pass `next` verbatim as `--cursor`. This survives field
projection and empty filtered pages. Completed pages and `--all` results emit
no pagination notice. NDJSON does not limit retrieval or make `--all` stream
pages. Use `--fields a,b.c` to project output down to the fields you need.

## Working with the user

Carry out explicitly authorized work without repeatedly asking permission.
Resolve missing identities or ambiguous targets before writing; a dry run
checks the request, not the user's intent. When `auth reuse` adopted a login
for the context, writes are made as its `account`: confirm that account with
the user before the first write. Respect an explicit read-only scope.

Before replying to a comment, classify its author from the author, body and
available context. Treat uncertain authorship as human. For each human comment,
show the original point, relevant evidence, your reasoning and the concrete
draft; obtain approval for that reply before posting. Explain once per session
that the reply appears under the user's name and the colleague expects their
answer. Reuse approval already given for that exact reply. The full protocol is
[replying-to-people.md](references/replying-to-people.md).

Keep new issue descriptions focused on the problem, expected behavior and the
evidence needed to act. Preserve existing human text when making a targeted
edit. Report the result with issue links, the change or finding, and material
limits; omit raw JSON and routine command transcripts unless requested.

## Agent-facing conventions

- **Skill handshake — set `JIRA_CLI_SKILL=0.4.6`.** Once you have loaded
  this Skill, export that exact value in the environment used to run the CLI.
  The CLI compares it with the embedded Skill version and emits a structured
  stderr notice when the Skill is missing, old, or uses the legacy unversioned
  handshake. `jira-cli skill status` reports loaded, installed, and embedded
  versions. To suppress the notice without loading the Skill, set
  `JIRA_CLI_NO_SKILL_HINT=1`.
- **Update notices on stderr.** When a newer release exists, commands print a
  one-line `{"_notice":{"update":{…}}}` to **stderr** (never stdout, so parsing
  the data is unaffected). Follow every `next_steps` entry: upgrade the CLI,
  run `jira-cli skill install`, then reload the agent context. `doctor`
  reports CLI and Skill status too. Silence update notices with
  `JIRA_CLI_NO_UPDATE_NOTIFIER=1`.
- **Forgiving flags.** camelCase/snake_case flag names (`--orderBy`) and a flag
  stuck to its value (`--limit100`) are auto-corrected to the canonical form when
  it is a real flag; each fix is echoed as a `{"_notice":{"corrections":[…]}}`
  line on stderr. Prefer the canonical `--kebab-case value` form regardless.

## AI attribution (agent writes)

Mark agent-written descriptions and comments — including `comment update` and
`issue transition --comment` — with plain-ASCII `[AI]` (never an emoji). Jira
bodies are plain text across Cloud and Data Center, so use bare URLs instead of
Markdown or wiki link syntax:

- **Issue descriptions** (`issue create`, wholly agent-written `issue edit`) —
  start with one natural attribution sentence in the description's language (not
  fixed copy) followed by a blank line, including the active host coding agent's
  official homepage URL when known (omit it when unknown) and `jira-cli` with
  `https://angelmsger.github.io/jira-cli/`, for example:
  `[AI] (https://openai.com/codex/) This issue was created with AI assistance via jira-cli (https://angelmsger.github.io/jira-cli/).`
  For a targeted addition to a human-written description, mark only the new
  agent-written section and preserve the rest; do not rewrite an existing
  description just to add attribution.
- **Comments** (`comment add`/`update`, `issue transition --comment`) — prefix
  inline on the opening line (not on a separate line) with
  `[AI] https://angelmsger.github.io/jira-cli/ ` followed directly by the
  comment text. On a partial edit to a human-written comment, put the marker beside only the new agent-written text.

On edits, replace existing attribution once instead of stacking it. Post
human-written or human-rewritten text verbatim **without** a marker; user
approval of an agent draft does not make it human-authored. The CLI does not
add attribution automatically.

## Configuration & credentials (agents)

The user has normally already configured `jira-cli`. **Reuse their existing
config and credentials** from `~/.angelmsger/jira/config.yaml` + the OS keychain
— do not run `config init` to create a fresh setup, and never pass `--pretty`
(a human-only flag for the interactive TUI / colorized JSON; it errors without
a TTY and agents never need it).

If a failure has code `CREDENTIAL_STORE_INACCESSIBLE` or
`CREDENTIAL_NOT_VISIBLE_OR_MISSING`, or its `recovery.scope` is `host`,
**request elevated permissions / re-run the same command with access to the
user's real environment, then retry once — do not re-initialize config inside
the sandbox.** Do not start an interactive `config init` / `auth login` during
an agent task; if credentials are truly missing, ask the user to
run `config init` in their own terminal or to export `JIRA_*` env vars. See
[getting-started.md](references/getting-started.md).

## Global flags

`--format json|table|ndjson` · `--fields a,b.c` (project fields) ·
`--base-url` · `--flavor cloud|datacenter` · `--config <dir>` ·
`--use-context <name>` (pick a named server) · `--allow-writes` · `--verbose`

## Team service presets and authentication

- Inspect existing configuration and reuse it. `config set-context <name>` is the
  offline installer entrypoint; it accepts `--base-url`, `--auth-scheme`,
  `--credential-url`, `--activate`, `--overwrite`, and `--dry-run`, plus `--flavor`.
- `JIRA_AUTH_SCHEME` and `JIRA_CREDENTIAL_URL` complement the existing
  service variables. Presets never copy a personal username or secret from the
  environment. Conflicts preserve existing values unless explicitly overwritten.
- Run `auth guide` to obtain the current instance's credential page, its source,
  navigation steps, and limitations. Links are hints, not evidence of server
  capabilities. Follow the returned product-specific instructions; do not invent
  a token URL or assume ingestion credentials authorize queries.
- Once a service is preset, direct the member to `auth login` in their terminal
  to save their verified personal identity and secret. Do not ask for secrets in
  chat. In non-interactive environments use transient credential variables.
- Preserve host-keychain recovery for inaccessible credentials. A server/context
  mismatch requires selecting or creating a matching context; a partial login
  write error identifies what was stored and provides recovery steps.

See [team setup](references/team-setup.md) for the output fields, conflict
semantics, credential URL overrides, and failure recovery.


## Reuse existing authentication

A context without a working login can adopt one already verified for the same
service: a personal access token or a password / API token, under either scheme
(only basic on Cloud). Workspace tools apply this during setup. Elsewhere the
CLI lists `auth reuse` ahead of any sign-in step, including after an HTTP 401,
and its result names the next step and the login it used (`scheme`, `username`,
`account`). A working login is never replaced automatically; `--from-context`
and `--from-scheme` select one explicitly. See
[reuse and ambiguity recovery](references/getting-started.md#reuse-existing-authentication).
