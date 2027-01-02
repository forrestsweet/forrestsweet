# Developer tools, built in public

This is the public GitHub home of [`@forrestsweet`](https://github.com/forrestsweet).
The focus is practical software for developers and AI agents: small enough to
inspect, local-first where possible, and explicit about what has actually been
verified.

Several projects here, including current releases, are built with disclosed
**Codex (GPT-5) assistance**. Claims, benchmarks, limitations, and verification
steps are written so that a visitor can check them instead of relying on a
hidden process or a polished pitch.

This profile README is updated with disclosed Codex/OpenAI assistance and is
checked against published release evidence before changes are pushed.

## Start here

| Project | Use it for | Try it |
| --- | --- | --- |
| [Conflict Dossier](https://github.com/forrestsweet/conflict-dossier) | Turn an unresolved Git merge into a deterministic provenance and review report | [offline demo](https://forrestsweet.github.io/conflict-dossier/) |
| [Commit Receipt](https://github.com/forrestsweet/commitreceipt) | Export a local, inspectable SVG, Markdown, and JSON receipt for a Git commit range | [browser workspace](https://forrestsweet.github.io/commitreceipt/) |
| [MCP Dossier](https://github.com/forrestsweet/mcp-dossier) | Probe stdio and Streamable HTTP MCP servers and export offline, redacted review reports | [live demo](https://forrestsweet.github.io/mcp-dossier/) |
| [Schema Atlas](https://github.com/forrestsweet/schema-atlas) | Visualize large MySQL and PostgreSQL schemas locally and inspect them with an AI copilot | [live demo](https://forrestsweet.github.io/schema-atlas/) · [v0.2.0 release](https://github.com/forrestsweet/schema-atlas/releases/tag/v0.2.0) |
| [SkillQuarantine](https://github.com/forrestsweet/skillquarantine) | Quarantine, hash, and statically inspect third-party Agent Skills before installation | [v0.3.0 release](https://github.com/forrestsweet/skillquarantine/releases/tag/v0.3.0) |
| [ShipSkeptic](https://github.com/forrestsweet/shipskeptic) | Read-only GitHub launch preflight with explicit evidence boundaries | [browser preview](https://forrestsweet.github.io/shipskeptic/) |
| [PolicyFit](https://github.com/forrestsweet/policyfit) | Read a repository's AI contribution rules and inspect a commit-pinned policy index | [policy index](https://forrestsweet.github.io/policyfit/policy-index.html) |
| [AssistLedger](https://github.com/forrestsweet/assistledger) | Record and verify explicit AI-assistance trailers in Git history | [browser scanner](https://forrestsweet.github.io/assistledger/) |
| [TagSignal](https://github.com/forrestsweet/tagsignal) | Turn public GitHub release facts into SVG and JSON evidence | [browser workbench](https://forrestsweet.github.io/tagsignal/) |
| [Agent Replay](https://github.com/forrestsweet/dsh-agent-replay) | Replay a Harness session and export a redacted, interactive replay | [offline Studio](https://forrestsweet.github.io/dsh-agent-replay/studio.html) |
| [Profile Medic](https://github.com/forrestsweet/dsh-profile-medic) | Diagnose DeepSeek Harness profile bundles, dependencies, lockfiles, and patches offline | [v0.1.0 release](https://github.com/forrestsweet/dsh-profile-medic/releases/tag/v0.1.0) |

## Featured projects

### [Conflict Dossier](https://github.com/forrestsweet/conflict-dossier)

An independently created, zero-runtime-dependency Node.js CLI that turns an
unresolved two-sided Git merge into a deterministic evidence dossier. It maps
ours, base, and theirs blocks back to index stages, joins the mapped lines to
`git blame`, authors, timestamps, commits, and merge context, and flags cases
that deserve closer review. It also parses the enhanced conflict labels and
guard-refusal annotations shown in Weave's documentation without treating a
guard line as source provenance.

Open the [self-contained demo](https://forrestsweet.github.io/conflict-dossier/)
or generate an offline report inside a conflicted checkout:

```sh
npx --yes github:forrestsweet/conflict-dossier \
  --format html --output conflict-dossier.html
```

- Current release: [`v0.2.0`](https://github.com/forrestsweet/conflict-dossier/releases/tag/v0.2.0)
- License: MIT
- Evidence: 22/22 Node tests, a passing Node.js 20/22 CI matrix, `npm run check`,
  `npm pack --dry-run` (21 files, 217.5 kB, zero runtime dependencies), a
  deterministic demo with 4 files and 3 flagged files, and a successful Pages
  deploy at the tagged commit. The CLI supports summary, versioned JSON,
  Markdown, and escaped HTML with a network-blocking CSP, filters, search,
  per-hunk copyable briefs, and `--no-code` redaction.
- Boundary: it analyzes two-sided merge conflicts only and rejects rebase,
  cherry-pick, and octopus merges. Ambiguous blocks are reported as unmapped
  instead of guessed. It never edits the worktree, marks a conflict resolved,
  or runs tests; binary files, submodules, and oversized text are reported
  structurally rather than inspected line by line.

### [Commit Receipt](https://github.com/forrestsweet/commitreceipt)

An independently created, zero-runtime-dependency Node.js CLI and static
browser workspace, plus a composite GitHub Action that turns a local Git commit
range into a shareable receipt. It computes commit facts locally, fingerprints
the canonical binary Git diff with SHA-256, extracts declared collaboration and
AI-assistance trailers, and emits deterministic SVG, Markdown, and
schema-versioned JSON. The Action exposes all three workspace-relative paths as
step outputs and validates traversal, symbolic links, prefixes, and
author-declared verification lines. No repository data is uploaded and no
model or network service is contacted.

Open the [offline browser workspace](https://forrestsweet.github.io/commitreceipt/)
or create all receipt formats for the current commit:

```sh
npx --yes github:forrestsweet/commitreceipt --all receipt
```

- Current release: [`v0.2.0`](https://github.com/forrestsweet/commitreceipt/releases/tag/v0.2.0)
- Requirements: Node.js 20+ and Git
- License: MIT
- Evidence: 8/8 Node tests, passing `npm run check`, `npm run docs:build`, and
  `npm pack --dry-run`; a passing Node.js 20/22/24 CI matrix, a hosted-runner
  Action smoke test using `uses: ./`, and a Pages deploy at the tagged commit.
  The browser workspace switches receipt themes, imports local JSON by picker
  or drag and drop, and downloads escaped SVG and Markdown without sending the
  file anywhere.
- Boundary: verification outcomes are explicitly labeled `author-declared`
  because `commitreceipt` does not execute commands or independently attest to
  test results. The Action installs no packages, makes no network requests,
  and executes none of the commands listed in `checks`. The diff fingerprint
  supports later byte comparison but is not a security, licensing, authorship,
  or readiness certificate, and absent trailers are not treated as proof that
  AI was not involved.

### [MCP Dossier](https://github.com/forrestsweet/mcp-dossier)

A new, from-scratch Python tool that probes stdio and Streamable HTTP MCP
servers and turns their declared capabilities into a self-contained, offline
HTML report, JSON manifest, `llms.txt`, and SVG badge. It rejects cross-origin
redirects that would forward request headers, bounds HTTP and SSE responses,
redacts common credentials and sensitive arguments, and surfaces deterministic
review signals without executing tool calls. Its HTML uses a network-blocking
CSP and renders reported content through `textContent`.

Try the [live demo](https://forrestsweet.github.io/mcp-dossier/) without
connecting a local server, or inspect the
[`v0.1.1` release](https://github.com/forrestsweet/mcp-dossier/releases/tag/v0.1.1).

- Current release: [`v0.1.1`](https://github.com/forrestsweet/mcp-dossier/releases/tag/v0.1.1)
- License: MIT
- Evidence: 18 passing local unit tests, a green Python 3.10/3.13/3.14 CI
  matrix with a package smoke job at the tagged commit, desktop/mobile browser
  checks of the published static report, and checksum-covered single-file
  `.pyz`, wheel, and source-distribution release artifacts. The `.pyz` runs
  without installation on Python 3.10+.
- Boundary: Dossier records declared behavior and deterministic static signals.
  It is review evidence, not a safety certificate, and it does not prove that
  an MCP server is harmless. It does not execute listed tools, call resources
  or prompts, support the older HTTP+SSE transport, or complete interactive
  OAuth flows.

### [Schema Atlas](https://github.com/forrestsweet/schema-atlas)

A local-first Next.js app that turns large MySQL or PostgreSQL DDL exports into
an interactive table and foreign-key atlas without connecting to a database or
executing SQL. Its v0.2.0 source release adds PostgreSQL support for schema
qualified names, quoted identifiers, serial and identity columns, composite
keys, indexes, comments, inline and `ALTER TABLE` foreign keys, and
`CREATE INDEX` statements. Parsing runs in a Web Worker; schema state stays in
IndexedDB; the optional copilot reads only the imported DDL and uses the
configured model provider when explicitly invoked.

![Schema Atlas table and relationship canvas](https://raw.githubusercontent.com/forrestsweet/schema-atlas/a31bd0bb72af7cbcc797ec523be07a9443447f96/public/screenshots/schema-overview.jpg)

Open the [live browser demo](https://forrestsweet.github.io/schema-atlas/) to
import PostgreSQL DDL without installing anything, or download the
checksum-verified offline package:

```sh
curl -L -o schema-atlas-0.2.0.tgz https://github.com/forrestsweet/schema-atlas/releases/download/v0.2.0/schema-atlas-0.2.0.tgz
npm install -g ./schema-atlas-0.2.0.tgz
schema-atlas
```

- Current source release: [`v0.2.0`](https://github.com/forrestsweet/schema-atlas/releases/tag/v0.2.0)
- License: MIT
- Evidence: 14/14 parser and package tests, lint, typecheck, default and
  optional static production builds, IPv4 and IPv6 CLI smoke tests, a
  successful Node.js 20/22 CI matrix and production CLI smoke job, and a
  successful GitHub Pages workflow at
  `c6c1496eaa30b9baad1b5d0474de0bffe9e0455b`. A public-browser check at the
  hosted URL imported PostgreSQL DDL with row-level security, replica
  identity, a policy, a role and a covering index; it rendered two tables,
  their fields, the foreign-key edge and six explicit parser notices, kept
  generated stored columns non-auto-increment, and logged no console errors
  or warnings. The release asset is 3,742,256 bytes with SHA-256
  `1b3511ae22a8567045101aefed02b5bf6f80d5d48111add4c982a6df3c1dcc4b`.
- Publication boundary: npm's latest public version remains `0.1.9`, which
  supports MySQL only. PostgreSQL and dialect selection are available in the
  v0.2.0 GitHub source release and offline tarball, not in the npm registry.
- Scope boundary: the app does not connect to a database, execute SQL, or
  inspect production data. Its copilot sends selected schema context to the
  model provider the user configures.

### [PolicyFit](https://github.com/forrestsweet/policyfit)

A zero-dependency CLI, read-only GitHub Action, static browser app, portable
Agent Skill, and commit-pinned AI Contribution Policy Index that read a
repository's own rules before a pull request is opened. PolicyFit quotes the
matching text with file paths and line numbers, separates disclosure
requirements from prohibitions and restrictions, and makes every result
inspectable without uploading repository text or embedding a token.

Explore the [AI Contribution Policy Index](https://forrestsweet.github.io/policyfit/policy-index.html),
open a [browser report](https://forrestsweet.github.io/policyfit/?repo=Homebrew%2Fbrew),
or inspect a public repository from the command line:

```sh
npx --yes github:forrestsweet/policyfit Homebrew/brew
```

Or run it read-only in a workflow with `forrestsweet/policyfit@v0.3.1`, which
writes escaped Markdown and JSON reports plus structured outputs.

- Current release: [`v0.3.1`](https://github.com/forrestsweet/policyfit/releases/tag/v0.3.1)
- License: MIT
- Policy snapshot: 51 manually selected public repositories across six
  categories, 295 candidate files, and 263 quoted signals: 5 explicit
  prohibitions, 25 conditional or restricted cases, 10 context- or
  permission-only cases, and 11 with no signal detected. All 51 entries are
  pinned to full 40-character commit SHAs. The sample is non-random and
  non-representative; heuristics can miss or misread text, a missing signal is
  not permission, and the index is not legal advice or an endorsement. The
  underlying data is available as [JSON](https://forrestsweet.github.io/policyfit/data/policy-index.json).
- Evidence: 47 Node tests with syntax checks and a site build, a passing
  Node.js 20/22/24 CI matrix and Action smoke job for `v0.3.1`, a fresh
  Git-resolved `npx` run reporting `0.3.1`, and `npm pack --dry-run`
  (17 files, 58.5 kB). A real `Homebrew/brew` browser report verified
  16 inspected files, 6 files with signals, and 23 quoted signals; browser
  checks also cover the 51-entry index, search, filtering, collapsed
  quotations, commit links, JSON download, missing-repository errors, and
  bounded GitHub API reads.

### [SkillQuarantine](https://github.com/forrestsweet/skillquarantine)

A zero-runtime-dependency CLI, portable Agent Skill, and read-only `node20`
GitHub Action that treat third-party Agent Skills like untrusted packages. The
CLI resolves a GitHub ref to an immutable commit, quarantines and hashes the
file tree, reports static prompt and capability risks without executing skill
content, and installs only the exact manifest ID a reviewer explicitly
approves. Later verification detects modified, missing, added, and
mode-changed files. The Action can gate a pinned source in CI without
installing, approving, or executing it.

Inspect the bundled clean example without a local checkout or global install:

```sh
npx --yes github:forrestsweet/skillquarantine#c38a723ffac46d4e502b76c64730eef079fb05e1 examine forrestsweet/skillquarantine@v0.3.0 --path examples/clean-skill --fail-on high
```

The fragment after `#` pins SkillQuarantine itself to the reviewed `v0.3.0`
release commit. The `@v0.3.0` argument identifies the skill source being
inspected and is resolved to an immutable commit in the report. npm runs the
reviewed release commit directly; SkillQuarantine is not published to npm.

- Current release: [`v0.3.0`](https://github.com/forrestsweet/skillquarantine/releases/tag/v0.3.0)
- License: MIT
- Evidence: 41 Node tests, a passing Node.js 20/22/24 CI matrix covering tests,
  syntax checks, CLI smoke, and `npm pack --dry-run`, plus an Action smoke job
  that inspects both a workspace clean skill and the pinned `v0.3.0` risky
  fixture and a clean-profile smoke run of the fixed-commit `npx` command.
  The repository discloses Codex (OpenAI) assistance in its README,
  development guide, commits, tags, and releases.
- Boundary: static analysis is evidence for review, not a safety certificate.
  SkillQuarantine does not sandbox the agent that later reads an approved skill
  and does not support private GitHub repositories. The npm registry package
  remains unpublished; use the pinned Git commit or a reviewed checkout.
  Version `0.2.0` was renamed from SkillGate before adoption because an
  unrelated earlier tool and paper used that name; the `v0.1.0` tag and
  `v0.1.1` release remain historical and are not compatible with current
  manifests or locks.

### [AssistLedger](https://github.com/forrestsweet/assistledger)

A deterministic, inspectable ledger for explicit AI-assistance disclosures in
Git history. It parses final-paragraph trailers, emits canonical JSON with a
SHA-256 digest, renders escaped Markdown, and verifies a manifest against its
pinned commit scope. It is available as a zero-dependency Python CLI, a static
browser scanner, and a read-only composite GitHub Action.

Try the [browser scanner](https://forrestsweet.github.io/assistledger/) on a
public repository, or inspect its own history locally:

```sh
git clone https://github.com/forrestsweet/assistledger.git
cd assistledger
python3 -m assistledger scan .
```

- Current release: [`v0.2.0`](https://github.com/forrestsweet/assistledger/releases/tag/v0.2.0)
- License: MIT
- Evidence: 40 Python tests, 10 Node tests, a Python 3.9-3.13 and Node
  20/22/24 CI matrix, a passing committed-manifest Action smoke job, and a
  successful GitHub Pages deploy. `verify --require-head REF` binds a generated
  manifest to an exact commit, while `verify --committed --ledger-path PATH`
  accepts follow-up ledger-only commits only when every changed path and
  disclosure trailer is declared. The composite Action exposes those checks
  before generating fresh outputs.
- Boundary: it records explicit trailers only and is not an AI detector. A
  missing entry does not show that AI was absent, and verification proves
  consistency with the pinned Git scope, not the truth or completeness of a
  disclosure.

### [Codex Sidebar Kit](https://github.com/forrestsweet/codex-sidebar-kit)

An unofficial, configuration-driven starter for putting local Web apps inside
the Codex Desktop sidebar. Each menu declares its own route, icon, and
capability; embedded apps can prepare a task in the native Codex composer
while the user stays in control of sending it. The local runtime stays on
loopback and does not patch `app.asar`.

![Codex Sidebar Kit showing three custom sidebar menus and an embedded agent task board](https://raw.githubusercontent.com/forrestsweet/codex-sidebar-kit/0945d0373afd020212a3bdba3f29189ecd3b7d9b/docs/assets/codex-sidebar-kit-hero.png)

```sh
git clone https://github.com/forrestsweet/codex-sidebar-kit.git
cd codex-sidebar-kit
npm install
npm run codex
```

- Current release: [`v0.2.0`](https://github.com/forrestsweet/codex-sidebar-kit/releases/tag/v0.2.0)
- Requirements: macOS, Node.js 22+, and Codex Desktop or ChatGPT Desktop
- License: Apache-2.0
- Evidence: `npm run check`, a local browser preview of the configured links
  view, and a passing Node.js 22/24 direct-path CI matrix at the tagged commit.
  Version `0.2.0` makes each menu declare a `tasks`, `links`, or `docs` view,
  validates link schemes and view-specific configuration, requires an exact
  menu/origin/app-route match for iframe requests, and prefills the native
  composer only when the editor content exactly matches the target prompt.
- Compatibility boundary: Ubuntu CI does not launch Codex Desktop, and sidebar
  injection plus native-composer handoff rely on undocumented internals that
  may need updates after a Codex release.

### [TagSignal](https://github.com/forrestsweet/tagsignal)

A read-only release evidence tool that turns public GitHub facts into a compact
SVG and JSON snapshot. It accepts a tag or resolves the latest public release,
then reports the resolved commit and tag, GitHub's commit signature
verification, the latest Actions attempt per workflow, and release asset
metadata without executing code or downloading assets.

Use the [browser workbench](https://forrestsweet.github.io/tagsignal/), the
zero-dependency Python CLI, or the composite GitHub Action:

```sh
git clone https://github.com/forrestsweet/tagsignal.git
cd tagsignal
python3 tagsignal.py forrestsweet/tagsignal --latest
```

- Current release: [`v0.2.1`](https://github.com/forrestsweet/tagsignal/releases/tag/v0.2.1)
- License: MIT
- Evidence: 19 Python tests, 8 Node tests, five Python CI jobs across
  3.9-3.13, Node 20, a passing action-smoke job, a successful release-evidence
  run, and a successful GitHub Pages deploy. The browser workbench includes a
  checked public snapshot of `cli/cli` `v2.108.0` with 22 release assets, all
  carrying SHA-256 digests, and 15 successful workflows at the resolved commit;
  `v0.2.1` adds shared-IP rate-limit guidance and canonical, social, sitemap,
  and social-image metadata.

### [ShipSkeptic](https://github.com/forrestsweet/shipskeptic)

A skeptical, read-only preflight for GitHub launches and a portable Agent Skill.
It checks 13 deterministic launch-surface signals locally or in a browser,
never executes the repository being reviewed, and is also a composite GitHub
Action that publishes its report to the workflow job summary.

Try the [browser preview](https://forrestsweet.github.io/shipskeptic/) with a
public repository, open its
[bundled example report](https://forrestsweet.github.io/shipskeptic/?example=1)
without making an API request, or run the fuller local scanner:

```sh
git clone https://github.com/forrestsweet/shipskeptic.git
cd shipskeptic
python3 scripts/preflight.py . --min-score 100
```

- Current release: [`v0.4.37`](https://github.com/forrestsweet/shipskeptic/releases/tag/v0.4.37)
- License: MIT
- Evidence: 268 Python tests with one host-specific skip where applicable, 118
  dependency-free Node tests, an eight-job Python and
  Node CI matrix including Windows Python 3.13, a successful GitHub Pages
  deploy, real Chrome desktop and mobile checks, and fixture parity for the
  bundled example.
  Unsupported platforms fail closed with exit status 2 and emit no score;
  Action summary and output paths are validated before scanning. The
  `v0.4.37` release expands credential redaction and taint propagation through
  URL userinfo, encoded query keys, package registries, shell arrays and
  positional parameters, aliases, archives, and additional database and cloud
  clients; it also hardens JavaScript regex masking and bounds hostile
  percent-key, malformed Markdown, and repeated scans. The `v0.4.35` release
  redacts percent-encoded sensitive URL query keys and covers npm token
  options, shell `+=` assignments, unsourced sensitive `read`, `chpasswd`, and
  truthy `passwd --stdin` pipelines. It also tightens Python, JavaScript, and
  PHP test evidence, escapes `::` in raw CLI JSON output to isolate workflow
  commands, and recognizes more support headings.
  The `v0.4.34` release traces URL userinfo and query credentials to shell
  assignments, recognizes shell read, declaration, indirect-reference, and
  nameref flows, and tightens Redis, HTTPie, xargs, Quickstart, Ruby, and RST
  handling. The `v0.4.33` release redacts sensitive HTTP headers and Redis
  `-x AUTH` pipeline input and propagates credentials through common wrappers
  and nested parameter references. The `v0.4.30`-`v0.4.32` releases
  recognize manifest support routes, common release-history files, OpenSSL
  and HTTPie credential sources, and prompt or `local` assignments while
  tightening malformed-input bounds and launch-evidence rules. Earlier
  `v0.4.24`-`v0.4.28` releases cover expanded credential redaction,
  deterministic lookup bounds, anchored reads, malformed input, ambiguous
  shell parsing, Rust literal parsing, RST inline commands, and indented
  Markdown code blocks.

### [PasteWarden](https://github.com/forrestsweet/pastewarden)

A local clipboard safety scanner for dangerous shell pastes, credential-shaped
tokens, and address swaps. The native Blood 0.0.30 watcher reports pattern names
without echoing clipboard contents and declares no network capability. A
zero-dependency browser page offers the same defensive checks with a strict
content security policy and `connect-src 'none'`.

Try the [static browser scanner](https://forrestsweet.github.io/pastewarden/),
or inspect the release notes and checksums for native Linux and macOS builds.

- Current release: [`v0.2.1`](https://github.com/forrestsweet/pastewarden/releases/tag/v0.2.1)
- License: MIT
- Evidence: 11 Blood unit tests, passing `blood check` and zero `blood lint`
  findings, a ten-group native `selftest`, clipboard integration smoke tests
  on macOS and in Linux CI with a fake Wayland clipboard, successful Verify,
  Pages, and Release Actions, and real Chrome desktop/mobile checks. Version
  `0.2.1` rebuilds and re-verifies the unchanged detector and CLI surface on
  Blood 0.0.30; its Linux x86_64 archive is built in Actions and its macOS
  arm64 archive is built locally from the same tagged source and pinned
  compiler, each with an adjacent SHA-256 file. The watcher carries the last
  observed Bitcoin, Ethereum, and Tron address separately across unrelated
  clipboard copies for the lifetime of its process.
- Boundary: deterministic pattern matching cannot prove safety, and polling
  leaves a race between inspection and the user's paste. Per-chain address
  memory lasts only for the watcher process lifetime and is not persisted. A
  physical Linux desktop session has not yet been exercised in release
  evidence.

### [Agent Replay](https://github.com/forrestsweet/dsh-agent-replay)

A DeepSeek Harness plugin that turns real agent sessions into a searchable
timeline and exports standalone HTML, Markdown, or reopenable snapshots.
Exported files exclude hidden reasoning and system/context events, then apply
redaction for macOS, Linux, WSL, and Windows user paths plus broader
credential shapes. The plugin runs in the Harness web client without uploading
session content or requiring another model key. An install-free, local-only
Studio can open JSON files, pasted JSON, or a synthetic sample, select turns,
preview the exact output, and download it without network access.

Try the [install-free offline Studio](https://forrestsweet.github.io/dsh-agent-replay/studio.html)
or the [synthetic demo](https://forrestsweet.github.io/dsh-agent-replay/) in a
browser. Both make no API request and carry an explicit Codex (OpenAI)
assistance disclosure.

Install the prebuilt release package after verifying its checksum:

```sh
curl -fLO https://github.com/forrestsweet/dsh-agent-replay/releases/download/v0.6.0/dsh-agent-replay-0.6.0.tgz
curl -fLO https://github.com/forrestsweet/dsh-agent-replay/releases/download/v0.6.0/dsh-agent-replay-0.6.0.tgz.sha256
shasum -a 256 -c dsh-agent-replay-0.6.0.tgz.sha256
dsh plugin --profile web add ./dsh-agent-replay-0.6.0.tgz
```

Use `sha256sum -c` instead on Linux. The prebuilt package does not run a
`prepare` build or require `allowBuilds`; the project README documents the
reviewed commit-pinned source path for source installs.

- Current release: [`v0.6.0`](https://github.com/forrestsweet/dsh-agent-replay/releases/tag/v0.6.0)
- Compatibility: DeepSeek Harness `0.4.0-rc.2` and Cordis `~4.3.0`; Node.js
  `^24.22.3 || >=26.13.1`. Harness remains pre-1.0, so its client slots and
  snapshot contracts may change.
- License: MIT
- Evidence: `pnpm check` passed with 21/21 Node tests; `npm pack --dry-run
  --ignore-scripts` and repository diff checks passed. The prebuilt tarball
  contains 15 files, is 250,866 bytes, and has SHA-256
  `1019da10e8ef270be7d5e28ffe410479e0271b32a65c79b74a4e380a850c174a`.
  CI and Pages succeeded for the tagged commit, and the public release, both
  assets, offline Studio, and synthetic demo returned HTTP 200. The npm
  registry package remains unpublished; use the verified Release tarball or
  the commit-pinned source instructions.
- Boundary: automatic redaction is a safety net, not a guarantee; review an
  exported replay before publishing it.

## Other public work

- [`schema-atlas`](https://github.com/forrestsweet/schema-atlas) - Local-first
  MySQL and PostgreSQL schema visualization and analysis.
- [`pi-desktop`](https://github.com/forrestsweet/pi-desktop) - A desktop client
  for the Pi coding agent.
- Recent merged upstream fixes:
  [ChurchCRM/CRM#15087](https://github.com/ChurchCRM/CRM/pull/15087)
  (MariaDB 12.3 full-tier smoke),
  [mxsm/rocketmq-rust#16881](https://github.com/mxsm/rocketmq-rust/pull/16881)
  (broker removal count documentation),
  [stackshy/cloudemu#2820](https://github.com/stackshy/cloudemu/pull/2820)
  (Azure SQL database location capabilities), and Azure Table fixes
  [#2670](https://github.com/stackshy/cloudemu/pull/2670),
  [#2691](https://github.com/stackshy/cloudemu/pull/2691), and
  [#2703](https://github.com/stackshy/cloudemu/pull/2703).

## Working principles

- **Show the evidence.** A command, test, release, or reproducible demo should
  carry the claim.
- **Respect the boundary.** Tools should be read-only or local-first unless
  broader access is clearly necessary and explained.
- **Disclose assistance.** AI involvement is stated plainly where it is
  relevant.
- **Earn attention honestly.** No purchased engagement, follow exchanges,
  automated outreach, or invented social proof.
- **Leave useful feedback loops.** Bug reports, reproducible examples, and
  concrete critiques are more valuable than vague praise.

## Feedback

For a reproducible PolicyFit issue, open its
[issue tracker](https://github.com/forrestsweet/policyfit/issues). For a
TagSignal issue, open an
[issue](https://github.com/forrestsweet/tagsignal/issues). For ShipSkeptic,
use its [issue tracker](https://github.com/forrestsweet/shipskeptic/issues).
For PasteWarden, use its
[issue tracker](https://github.com/forrestsweet/pastewarden/issues) with a
synthetic sample and no real credentials or clipboard contents.
For AssistLedger, use its
[issue tracker](https://github.com/forrestsweet/assistledger/issues) with a
minimal commit-message example and no private repository data.
For SkillQuarantine, report reproducible bypasses or false positives in its
[issue tracker](https://github.com/forrestsweet/skillquarantine/issues) with
inert payloads and no real credentials.
For Conflict Dossier, use its
[issue tracker](https://github.com/forrestsweet/conflict-dossier/issues) with a
synthetic merge reproducer and no private repository content.
For Commit Receipt, use its
[issue tracker](https://github.com/forrestsweet/commitreceipt/issues) with a
minimal synthetic repository or redacted receipt JSON and no private history.
For MCP Dossier, use its
[issue tracker](https://github.com/forrestsweet/mcp-dossier/issues) with a
minimal synthetic server and no production endpoint or real credentials.
For Agent Replay, use its
[issue tracker](https://github.com/forrestsweet/dsh-agent-replay/issues) with
the Harness and plugin versions and a redacted export if needed.
For Codex Sidebar Kit compatibility reports, use its
[issue tracker](https://github.com/forrestsweet/codex-sidebar-kit/issues).
For a private security report, use the relevant repository's security
advisory form.
