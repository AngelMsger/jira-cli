# Changelog

All notable changes to `jira-cli` are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.11.3] - 2026-12-21

### Fixed

- Upgrade `agent-cli-kit` to `v0.10.1`. A headless session sharing a config
  directory now reports incomplete replacement or logout for credentials
  recorded in an unavailable keychain. Fresh headless accounts still use
  the file fallback without launching D-Bus. Unix file replacement restores
  mode `0600`. Secret Service providers can expose `login` without `ReadAlias`,
  and malformed collection lists cause a storage error.

## [0.11.2] - 2026-12-20

### Fixed

- Upgrade `agent-cli-kit` to `v0.10.0` so Linux and Unix sessions without a Freedesktop Secret Service or initialized `login`/`default` collection (such as WSL, containers, CI runners, and headless servers) automatically fall back to the `0600` credentials file on `auth login`, `auth status`, `doctor`, and `auth logout` instead of failing with `CREDENTIAL_SAVE_FAILED` / `CREDENTIAL_STORE_INACCESSIBLE`. Locked existing keychains and sandbox-blocked session buses continue to fail closed.

## [0.11.1] - 2026-11-29

Pin agent-cli-kit v0.9.1 so standalone checkouts can read the shared CLI contract from the Go module cache.

### Skill

- Advance the companion Skill to `0.4.6`: align issue description and comment AI
  attribution with the family contract under Jira's cross-flavor plain-text body
  format. Wholly agent-written issue descriptions open with one naturally
  localized plain-text attribution line (plus a blank line) carrying `[AI]`, the
  active host coding agent's official homepage URL when known, and `jira-cli`'s
  URL; comments (`comment add`/`update`, `issue transition --comment`) use the
  inline `[AI] https://angelmsger.github.io/jira-cli/ ` prefix on the opening
  line.

## [0.11.0] - 2026-11-10

### Added

- `apiclient.Reader` and `apiclient.Writer`, the read and write halves of
  `apiclient.Client`, for library callers. `Client` keeps exactly the same
  methods and signatures.
- `pkg/errors` re-exports agent-cli-kit's `RedirectGuide`, which names the
  setting and next steps a redirect's error gives.

### Changed

- The read-only wrapper (`apiclient.NewReadOnly`) now holds the inner client
  only as a `Reader` and blocks every `Writer` method itself, so a write added
  to the client without a blocking override fails to compile instead of
  passing through read-only mode. CLI behavior, output and errors are
  unchanged.
- `READONLY_BLOCKED` uses the family's wording from agent-cli-kit. The hint
  says nothing was sent and that read-only mode is the user's setting, naming
  `JIRA_CLI_READ_ONLY` and `defaults.read_only`. The next steps are `--dry-run`
  and, only for a write the user authorized, `--allow-writes`; they no longer
  suggest unsetting the variable or editing the config. Code, category and
  exit code are unchanged.
- The write-outcome rule now comes from agent-cli-kit (`errors.FromWrite`),
  shared with the other CLIs. Errors read as before, with two differences: an
  internal error during a write (such as failing to encode the request) is now
  an unknown outcome too, and a rewrapped error keeps the cause's details.
  `pkg/errors` re-exports `WriteTarget`, `FromWrite`, `WriteSucceeded`,
  `MissingWriteIdentity`, `ShellArg`, `ReadOnlyBlocked` and their codes.

### Fixed

- `pkg/transport`, for a library caller that passes its own HTTP client
  (`Options.Doer`): a read with a body (a `RetryMethods` verb, or a request
  marked with agent-cli-kit's `transport.AsRead`) that the client turned into
  a GET on a 301, 302 or 303 is answered by that redirect, not by the GET's
  page, and a transient failure of that page no longer retries the read. This
  is agent-cli-kit v0.8.1. The CLI's own client never follows such a redirect,
  so the CLI's behavior is unchanged.
- A write that Jira answered with a redirect (a login page or single sign-on
  proxy, or `http` to `https`) is an unknown outcome with the redirect's
  status and a hint on what a redirect usually means. agent-cli-kit v0.8.0's
  transport returns a write's redirect instead of following it. Before, a
  301, 302 or 303 was followed with a GET, and a 200 from the page it landed
  on read as an acknowledged write whose response could not be decoded; a 307
  or 308 sent the write again to the new location. **Codes change for such a
  write.** 0.10.0 reported, for a redirect to an HTML page:
  `WRITE_SUCCEEDED_RESPONSE_INVALID` (parse, exit 10) when the command
  decodes the write's response (`issue create`, `comment add`/`update`,
  `worklog add`/`update`); success (exit 0) when it decodes nothing
  (`issue assign`, `comment delete`, `worklog delete`); and for `issue edit`
  and `issue transition`, which read the issue afterwards, success when
  that read worked or `WRITE_SUCCEEDED_READ_FAILED` (parse, exit 10) when it
  landed on the same page. It is now an unknown outcome whose code is the
  redirect's (`HTTP_Moved Permanently`, `HTTP_Found`, `HTTP_See Other`,
  `HTTP_Temporary Redirect` or `HTTP_Permanent Redirect`; server, exit 9),
  with `retryable: false` and the read to check.
- Update the companion Skill to `0.4.5`: a redirect is not retryable,
  `doctor`'s `redirected` status, and read-only mode's wording.
- Cloud's JQL search is a POST that only reads, so it is marked as a read
  (agent-cli-kit's `transport.AsRead`): a 307 or 308 sends the same search
  again and a transient failure is retried, as for a GET. A 301, 302 or 303,
  which would turn it into a GET without the JQL, reports the redirect
  (`HTTP_<status text>`, server, exit 9) instead of a decode error (parse,
  exit 10) for the login page behind it.
- A redirect the client does not follow is not retryable and says where it
  points (the scheme and host only) and what a redirect usually means (a
  login page, a single sign-on proxy, or a `--base-url` that should use
  https), with `doctor` as the next step. It was a retryable server error,
  but the same request is redirected again. A 3xx without a `Location` (a
  300 or 304) is not retryable either, with a hint that the same request
  gets the same answer. The rule is agent-cli-kit v0.9.0's
  `CLIError.WithRedirect`, shared by the family.
- A read that loops through 10 redirects reports the last one
  (`HTTP_Found` or the redirect's own code, server, exit 9, not retryable,
  with the redirect hint). 0.10.0 reported `NETWORK` (exit 8, retryable, a
  DNS/TLS/timeout hint), although nothing retried it.
- `doctor` reports a check that got a redirect with status `redirected`
  instead of `unreachable`, and its `detail` adds the redirect hint (where it
  points, and to check `--base-url`). 0.10.0 showed only "Jira returned HTTP
  302". The status and detail rules come from agent-cli-kit's `doctor`
  package, shared by the family.
- `config init`'s plain prompts read through agent-cli-kit's `terminal`
  package too: an answer cut short by a failed read (not the end of input) is
  an error, not an answer, so a broken stdin can no longer confirm "Save
  configuration anyway?".
- A command started with stdin on `/dev/null` (cron, CI, agent runners) no
  longer counts it as a terminal. `comment delete` and `worklog delete` without
  `--yes` now fail with `DELETE_NEEDS_YES` instead of reading an empty answer
  and reporting `DELETE_ABORTED`, and `auth login` and `config init --pretty`
  refuse to prompt. Terminal checks and prompts use agent-cli-kit's `terminal`
  package.

- Mask passwords embedded in the server URL in `--verbose` request logs, with
  agent-cli-kit v0.6.0's transport.
- Omit URL credentials from issue links returned by get and search on both
  Cloud and Data Center, while retaining them for authenticated requests.

- `docs/read-only-mode.md` now lists `worklog add|update|delete` among the
  commands that accept `--dry-run`.
- `--verbose` now logs each request to the server (method, URL and status) on
  stderr, for every command as well as `doctor`, the login check and flavor
  detection. The flag was accepted but logged nothing, although the error
  guidance points at it. It uses agent-cli-kit's transport log, which never
  writes headers or bodies. The release check, which asks for a newer version,
  is not logged.

## [0.10.0] - 2026-10-27

### Changed

- `auth reuse` no longer stops at the destination's own scheme. A context
  without a working login (its token missing or rejected, or a basic context
  without a username) adopts a login already verified for the same service and
  flavor under the other scheme: another context's personal access token or
  password, or one stored for this service that no context points at any more,
  paired with the usernames the service's contexts record. Contexts under the
  destination's own scheme still come first. Cloud accepts only basic
  authentication, so a token is never adopted there, even when selected. A
  working login is never replaced automatically. A username under `pat` is now
  only a label: such a context is checked instead of being reported `unchanged`,
  and a context on the same stored token no longer makes the command fail when
  the keychain shows that token is gone. Checks the command did not make before run within ten
  seconds (or `--timeout`), adopt only when the keychain itself showed the
  destination has no working login, and otherwise leave the earlier answer. A
  scheme supplied by flag, environment, `.env` or a credential variable keeps
  reuse within it. The decision now comes from agent-cli-kit's shared `reuse`
  package.
- `auth reuse` reports the account a login signs in as (`account`: the Cloud
  accountId or the Data Center username, and `account_name`), and logins the
  service signs in as one account are one login rather than
  `AUTH_REUSE_AMBIGUOUS`. The result also adds `scheme`, `username` and
  `next_steps` (`whoami` to check access); `AUTH_REUSE_AMBIGUOUS` adds
  `details.candidates`.
- `config set-context`, `auth guide`, missing-credential errors, `doctor` and
  HTTP 401 errors list `auth reuse` before any sign-in step when the
  configuration file shows that a stored login could apply.
- Update the companion Skill to `0.4.4` for `auth reuse`.

### Added

- `auth reuse --from-scheme <scheme>` selects the credential stored for the
  service under that scheme; with `--from-context`, paired with that context's
  username.

## [0.9.1] - 2026-10-19

### Changed

- The `skill` commands, the Skill notice and `doctor` read the Skill version,
  load state, installed copies and agent directories through agent-cli-kit's
  `skill` package instead of a private copy. Output is unchanged.
- Every write request declares `Content-Type: application/json`, as
  bitbucket-cli and confluence-cli do, so a future write without a body is not
  refused by Data Center's XSRF check. No current command changes.

### Fixed

- Login storage failures preserve any known saved backend and direct recovery
  to the host credential store without recording an unconfirmed identity.
  Logout failures report incomplete removal instead of generic recovery.

## [0.9.0] - 2026-10-12

### Changed

- Layered configuration, context selection, the config file write and
  `config set-context` planning now come from agent-cli-kit's `config`
  package. Commands, output, hints and the `config.yaml` format are unchanged
  with one exception: `UNKNOWN_CONTEXT` (from `--use-context`, `JIRA_CONTEXT`,
  the saved `current_context`, `config use-context` or `config delete-context`)
  now names `jira-cli config get-contexts` as its next step, in place of the
  generic `config init` and `config show --explain`.
- Credential validation, header encoding, keychain lookup and the credential
  recovery errors now come from agent-cli-kit's `auth` package. Messages, error
  codes and stored credentials are unchanged.
- Output rendering, argv correction, the release check, the credential store,
  and the code behind `pkg/errors` and `pkg/transport` now come from the shared
  [agent-cli-kit](https://github.com/AngelMsger/agent-cli-kit) module. Commands,
  output, exit codes, hints and stored credentials are unchanged, and
  `pkg/errors` and `pkg/transport` keep their exported names.

### Fixed

- `config set-context` and `config init` no longer read
  `JIRA_PERSONAL_ACCESS_TOKEN` from the environment or `.env`, as documented
  for every other secret. Before, that one variable switched the planned scheme
  to `pat`: on a Cloud site `set-context` failed with `AUTH_CLOUD_NEEDS_BASIC`
  and the `config init` prefill offered `pat`, and on an existing basic context
  `set-context` reported a `CONFIG_CONTEXT_CONFLICT`.
- Never raise the macOS "Reset To Defaults" keychain dialog. When the user's
  HOME had no default keychain (common in agent sandboxes), saving a credential
  made macOS offer to reset the default keychain, then failed with `exit status
  154`. The credential store now checks for a default keychain first, once per
  store, and uses its protected file fallback when none exists. Ported from
  `openobserve-cli`.
- Name `config get-contexts` in the `auth reuse --from-context` help. It still
  pointed at a `config contexts` command this CLI does not have, after 0.8.0
  fixed the errors, the guide and the Skill.

## [0.8.0] - 2026-10-06

### Added

- Preserve NDJSON list continuation on stderr as `_notice.pagination` with the
  opaque `next` cursor, `has_more`, and an actionable `--cursor` hint. Keep stdout
  item-only, including projected and empty filtered pages; completed pages and
  `--all` results emit no pagination notice. JSON envelopes remain unchanged.
- Document the output contract and bump the companion Skill to `0.4.3`.

### Changed

- List all seven family CLIs in the README and on the landing page, and state
  on the landing page how many coding agents `skill install` supports.

### Fixed

- Keep a stored credential that another context still uses. `config
  delete-context` removed the secret shared by every context on the same server
  and authentication scheme, so deleting a team preset signed out the personal
  context beside it. The secret is now removed only when no remaining context
  resolves it, and only after the config file is written.
- Keep the credential `config init` has just saved when an edit changes only
  the spelling of the server URL, such as a trailing slash, and keep an old
  server's credential while another context still uses it.
- Point `auth reuse` source-selection errors, the installation guide and the
  Skill at `config get-contexts`; they named a `config contexts` command this
  CLI does not have.

## [0.7.0] - 2026-09-24
### Added

- Add `auth reuse` to verify and associate an existing matching login with a team
  context without another login or copying secrets; include dry-run and explicit
  source selection for ambiguous identities.


## [0.6.0] - 2026-09-20

### Added

- **Time tracking: read and maintain Jira worklogs.**
  - `worklog list <key>` reads an issue's worklogs in the standard
    `{items, next, has_more}` envelope; every item carries its `issue_key` and
    both `time_spent` (Jira's human form) and `time_spent_seconds`.
  - `worklog add/update/delete` log, correct and remove entries. Writes accept
    `--dry-run`, are blocked by read-only posture, and `delete` needs `--yes`
    and accepts several IDs or `-` for stdin.
  - `--time-spent` takes Jira's own units (`"3h 20m"`) and is forwarded
    verbatim, because `w`/`d` expand from the instance's time-tracking
    configuration; the shape is validated before any request is sent.
    `--time-spent-seconds` is the unambiguous alternative.
  - `--started` accepts `now`, an RFC 3339 instant, a local wall clock or a
    UTC date, and is normalized into the colon-free instant Jira requires.
  - `--adjust-estimate auto|new|leave|manual`, with `--new-estimate`,
    `--reduce-by` and `--increase-by`, controls the remaining estimate. The
    parameters ride on the request path, so `--dry-run` previews the exact
    query string. `manual` is rejected on `update`, which Jira does not
    support.
  - `worklog search --author me --since 7d` finds one user's worklogs across
    issues. A bounded window is mandatory; `--since`/`--from`/`--to` follow the
    family's half-open `[from, to)` contract, the author is matched on a stable
    backend identity, and coverage gaps surface as `WORKLOG_SOURCE_FAILED` and
    `WORKLOG_ACTOR_COVERAGE` stderr notices instead of a silently short result.
- Add `skills/jira/references/tracking-time.md` and document the worklog error
  codes and dry-run previews in the existing Skill references. Skill bumped to
  `0.4.0`.

## [0.5.0] - 2026-09-17

### Added

- Add offline `config set-context` with target-specific presets, explicit conflict
  handling, activation, and dry-run; add `--auth-scheme`, `--credential-url`, and
  matching environment variables.
- Add `auth guide` with display-only credential pages, navigation fallbacks, and
  product-aware guidance shared by login, setup wizards, and missing credentials.

### Fixed

- Persist the personal username and authentication scheme after login; verify
  authentication and reject a mismatched service before storing credentials.
- Preserve credential-page metadata and replace configuration files atomically.
- Hide secret input in terminal prompts while retaining the plain setup pipe flow.
- Preserve the default project through configuration read/modify/write.

## [0.4.1] - 2026-09-16

### Fixed

- Make the companion-Skill doctor test use both Unix `HOME` and Windows
  `USERPROFILE`, so native Windows CI validates version alignment against the
  isolated test home instead of the runner account.

## [0.4.0] - 2026-09-16

### Added

- Close the CLI/Skill upgrade loop: update notices provide ordered CLI upgrade,
  Skill refresh and agent-reload steps; versioned handshakes detect stale or
  legacy loaded Skills; `skill status` compares loaded, installed and embedded
  versions; and `doctor` reports companion-Skill state without changing its
  connectivity verdict. npm setup text now treats Skill refresh as an explicit
  post-install/post-upgrade step. Skill bumped to `0.3.1`.

## [0.3.0] - 2026-09-16

### Fixed

- Preserve issue identity and acknowledged-write status when create, edit or
  transition succeeds but the following read fails. Errors keep their original
  category/exit status and cause, carry read-only recovery steps, and never
  recommend replaying the mutation or emit incomplete issue data as success.
- Mark uncertain write failures and partial delete batches non-retryable.
  Successful writes with invalid or missing response identifiers are explicit
  failures with verification guidance rather than misleading empty results.
- Correct Skill and CLI guidance for normalized search fields, Data Center
  username passthrough, full-description replacement and lossy Cloud rich text.

### Changed

- The companion Skill now guides concise issue writing, preservation of human
  text, bounded retrieval and outcome verification. Replies to human comments
  require approval of the concrete reply with the reason explained once;
  existing approval is reused and ordinary authorized writes need no extra gate.
- Agent attribution covers comment updates and transition comments, preserves
  human-written content, and uses a plain-text URL suited to both flavors.

## [0.2.2] - 2026-08-12

### Added

- **Broader skill install agent matrix.** `skill install` now treats Cursor,
  the shared Agents tree, Gemini CLI, GitHub Copilot, OpenCode, Continue,
  Windsurf, Kilo Code, and Roo Code as first-class targets alongside Claude
  Code, Codex, Grok Build, and Pi (13 agents total). Auto-detection probes
  each product's home and project markers; `--agent` accepts the full id
  list. Installation guides, generated CLI docs, and help text stay in sync.

## [0.2.1] - 2026-08-11

### Added

- **Pi skill install target.** `skill install` now deploys the companion Skill
  for Pi (`--agent pi`) to `~/.pi/agent/skills/<name>` globally and
  `./.pi/skills/<name>` with `--project`. Auto-detection probes `~/.pi` /
  `./.pi` alongside Claude Code, Codex, and Grok Build. Installation guides,
  generated CLI docs, and agent help text list the new target.

## [0.2.0] - 2026-08-11

### Added

- **Metadata discovery: enumerate the valid values of issue fields.** The CLI
  could validate a known value through JQL but not tell an agent what values
  exist — the normalized issue even dropped an explicitly requested
  `components` field. New commands close the gap:
  - `project components` / `project versions` / `project issuetypes` /
    `project statuses` list a project's components, fix/affects versions,
    creatable issue types (from the create metadata, so permissions apply) and
    workflow statuses per issue type.
  - `priority list` and `label list` cover the instance-wide value sets
    (`label list` is Jira Cloud only — Data Center has no label-listing
    endpoint; the DC error says how to discover labels from search results).
  - `field list --project --type` and `field options <field> --project
    [--type]` are the generic form: create-screen field metadata and any
    constrained field's allowed values — including `customfield_*` select
    fields — honoring Jira field contexts. Without `--type`, every creatable
    issue type is scanned and each option is annotated with the issue types it
    applies to.
- Normalized issues now carry `components`, `fix_versions` and
  `affects_versions` (name arrays); search results include components and
  fixVersions in the default field set, and an explicitly requested
  `--field components` is no longer dropped by the mapper.
- Two new capability-table rows record the flavor divergences: label listing
  (unsupported on DC) and metadata-list pagination (DC returns components,
  versions and priorities as one full-list response).
- **Grok Build skill install target.** `skill install` now deploys the companion
  Skill for Grok Build (`--agent grok`) to `~/.grok/skills/<name>` globally and
  `./.grok/skills/<name>` with `--project`. Auto-detection probes `~/.grok` /
  `./.grok` alongside Claude Code and Codex. Installation guides, generated CLI
  docs, and agent help text list the new target.

## [0.1.1] - 2026-07-16

### Added

- Family-style hero image (`docs/image.png`), shown in the README and in the
  docs-site hero like the sibling CLIs.

### Changed

- README now follows the family-canonical section order ("Errors and exit
  codes" section, "Related" moved to the end) and lists siblings in the
  family-canonical order, as does the docs-site footer.

### Fixed

- The npm installation banner now suggests Jira `issue search` and `issue get`
  commands instead of copied Confluence commands.
- The npm package README now describes Jira issue workflows (the previous
  description was copied from confluence-cli's "external knowledge base"
  text).

## [0.1.0] - 2026-07-16

### Added

- Initial release: an agent-facing CLI for Jira Cloud (REST v3) and Data
  Center / Server (REST v2) behind one flavor-agnostic client.
- `issue get` / `issue search` (raw JQL or composed from
  `--project/--assignee/--status/--type/--label/--text/--order-by`, with
  `me`/`unassigned` conveniences), `issue create`, `issue edit`,
  `issue assign` (with Cloud user resolution via `user resolve`),
  `issue transitions` and `issue transition` (name → ID resolution with
  candidate listing on ambiguity).
- `project list` / `project get`, `comment list/add/update/delete`
  (batch + stdin `-` on delete), `whoami`, `user resolve`.
- Family safety contract: `--dry-run` on every write via
  `Client.DescribeWrite`, session read-only posture
  (`defaults.read_only` / `JIRA_CLI_READ_ONLY=1`, overridable with
  `--allow-writes`), `--yes` confirmation on `comment delete`.
- Plain-text body contract on both flavors: text → ADF paragraphs on Cloud
  writes, ADF → text on Cloud reads; verbatim strings on Data Center. The
  divergence is recorded in the capability table
  (`pkg/apiclient/capability.go`).
- Meta commands shared with the CLI family: `config` (multi-context wizard),
  `auth`, `doctor`, `skill` (embedded companion Skill for Claude Code /
  Codex), `completion`, `version`; structured JSON errors with stable exit
  codes; `{items, next, has_more}` list envelope; `--fields` projection;
  forgiving flag normalization; unknown-subcommand rejection (exit 2);
  update notifier.

### Known gaps

- Issue types and priorities are not yet discoverable via a dedicated
  command (`issue create --type` relies on server-side validation errors).
- Worklogs, watchers, issue links, attachments and Agile boards/sprints are
  out of scope for v0.1.
- The e2e mockserver fakes the Data Center dialect only; the Cloud
  `/search/jql` path is covered by unit tests.

[Unreleased]: https://github.com/AngelMsger/jira-cli/compare/v0.11.3...HEAD
[0.11.3]: https://github.com/AngelMsger/jira-cli/compare/v0.11.2...v0.11.3
[0.11.2]: https://github.com/AngelMsger/jira-cli/compare/v0.11.1...v0.11.2
[0.11.1]: https://github.com/AngelMsger/jira-cli/compare/v0.11.0...v0.11.1
[0.11.0]: https://github.com/AngelMsger/jira-cli/compare/v0.10.0...v0.11.0
[0.10.0]: https://github.com/AngelMsger/jira-cli/compare/v0.9.1...v0.10.0
[0.9.1]: https://github.com/AngelMsger/jira-cli/compare/v0.9.0...v0.9.1
[0.9.0]: https://github.com/AngelMsger/jira-cli/compare/v0.8.0...v0.9.0
[0.8.0]: https://github.com/AngelMsger/jira-cli/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/AngelMsger/jira-cli/compare/v0.6.0...v0.7.0
[0.6.0]: https://github.com/AngelMsger/jira-cli/compare/v0.5.0...v0.6.0
[0.5.0]: https://github.com/AngelMsger/jira-cli/compare/v0.4.1...v0.5.0
[0.4.1]: https://github.com/AngelMsger/jira-cli/compare/v0.4.0...v0.4.1
[0.4.0]: https://github.com/AngelMsger/jira-cli/compare/v0.3.0...v0.4.0
[0.3.0]: https://github.com/AngelMsger/jira-cli/compare/v0.2.2...v0.3.0
[0.2.2]: https://github.com/AngelMsger/jira-cli/compare/v0.2.1...v0.2.2
[0.2.1]: https://github.com/AngelMsger/jira-cli/compare/v0.2.0...v0.2.1
[0.2.0]: https://github.com/AngelMsger/jira-cli/compare/v0.1.1...v0.2.0
[0.1.1]: https://github.com/AngelMsger/jira-cli/compare/v0.1.0...v0.1.1
[0.1.0]: https://github.com/AngelMsger/jira-cli/releases/tag/v0.1.0
