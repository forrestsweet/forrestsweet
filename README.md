# Practical tools for developers and coding agents

Public home of [`@forrestsweet`](https://github.com/forrestsweet). The projects
here focus on inspectable developer workflows: local-first by default,
reproducible demos, explicit limitations, and release evidence a visitor can
check.

This profile and several releases are developed with disclosed
**Codex (OpenAI) assistance**. Claims are tied to tests, releases, or runnable
demos; missing evidence is not treated as proof of absence.

[![Schema Atlas showing PostgreSQL tables and their foreign-key relationship](https://raw.githubusercontent.com/forrestsweet/schema-atlas/e0c5631ef80d4e10e55c106baf9567d196c044bc/public/screenshots/schema-overview-og.jpg)](https://forrestsweet.github.io/schema-atlas/?demo=postgres)

## Featured projects

### [Gitphony](https://github.com/forrestsweet/gitphony)

![Animated Gitphony browser studio showing five colorful commit-history lanes, transport controls, playback progress, and a speed change](https://raw.githubusercontent.com/forrestsweet/gitphony/a2522f65a1e5396bb052ed66e6326caa560cdca3/site/assets/demo.gif)

Turn real Git history into deterministic, playable soundtracks. The same
repository and seed always produce the same score, visuals, signature, and
stereo WAV. The browser studio maps commits to five live canvas lanes and
supports playback, scrubbing, speed changes, remixing, share links, and local
WAV export; the Node CLI reads only local Git metadata. A composite GitHub
Action wraps the same CLI to generate WAV and JSON outputs inside a workflow.

[Open the live studio](https://forrestsweet.github.io/gitphony/),
[listen to the demo WAV](https://github.com/forrestsweet/gitphony/releases/download/v0.2.1/gitphony-demo.wav),
or inspect the
[`v0.2.1` release](https://github.com/forrestsweet/gitphony/releases/tag/v0.2.1).

- Evidence: 10/10 unit tests, Node.js 20/22/24 CI, a real CLI WAV smoke test,
  a hosted-runner composite Action smoke test with uploaded WAV/JSON artifact,
  successful Pages deployment, desktop and mobile browser checks, and a live
  GitHub API repository load.
- Boundary: this is an offline-first creative tool; the browser calls GitHub's
  unauthenticated public API only after a visitor explicitly loads an
  `owner/repository`.

### [Schema Atlas](https://github.com/forrestsweet/schema-atlas)

Open a MySQL or PostgreSQL DDL export in a local-first canvas, inspect tables,
fields, comments, keys, and foreign-key relationships, then export a Mermaid
ER diagram or a standalone SVG ER diagram when needed. Compare two saved
schemas by table, column, index, foreign key, and manual relationship, then copy
a Markdown diff report. Parsing runs in a Web Worker and saved schemas remain
in browser IndexedDB; the optional copilot uses only the context explicitly
sent to the model provider the user configures.

[Try the PostgreSQL demo](https://forrestsweet.github.io/schema-atlas/?demo=postgres)
or the [MySQL demo](https://forrestsweet.github.io/schema-atlas/?demo=mysql)
without installing anything. Demo links do not overwrite an existing saved
schema.

- Current source release: [`v0.4.0`](https://github.com/forrestsweet/schema-atlas/releases/tag/v0.4.0)
- Evidence: 30/30 local tests, lint, typecheck, default and static builds,
  IPv4, wildcard, and IPv6 CLI smoke tests, Node.js 20/22 CI, and a successful
  Pages deploy. The GitHub Actions release workflow rebuilt and smoke-tested
  the offline package, verified its published SHA-256 checksum, and published
  a public Linux amd64/arm64 container image.
  Desktop and mobile browser checks covered demo loading, non-overwrite
  behavior, schema comparison, Markdown report copy, Mermaid copy/download,
  standalone SVG ER diagram download, and a PostgreSQL dump with RLS, index,
  policy, and role statements reported as explicit parser notices.
- Boundary: npm's latest registry version remains `0.1.9` with MySQL support.
  Schema comparison, PostgreSQL support, and dialect selection are in the
  `v0.3.0` GitHub source release, checksum-verified offline tarball, and public
  container image; standalone SVG ER diagram export is in `v0.4.0`. The app
  does not connect to a database, execute SQL, or inspect production data.

### [MCP Dossier](https://github.com/forrestsweet/mcp-dossier)

Probe a stdio or Streamable HTTP MCP server and turn its declared capabilities
into an offline HTML report, JSON manifest, `llms.txt`, and SVG badge. The
report uses a network-blocking CSP, redacts common credentials and sensitive
arguments, and records deterministic review signals without executing listed
tools.

[Open the live demo](https://forrestsweet.github.io/mcp-dossier/) or inspect
the [`v0.1.1` release](https://github.com/forrestsweet/mcp-dossier/releases/tag/v0.1.1).

- Evidence: 18 passing unit tests, a Python 3.10/3.13/3.14 CI matrix with a
  package smoke job, desktop/mobile browser checks, and checksum-covered
  single-file `.pyz`, wheel, and source-distribution artifacts.
- Boundary: this is review evidence, not a safety certificate. It does not
  prove a server is harmless, execute its tools, support the older HTTP+SSE
  transport, or complete interactive OAuth flows.

### [mda11y](https://github.com/forrestsweet/mda11y)

Lint Markdown documentation, READMEs, runbooks, and release notes for
source-level accessibility problems. `mda11y` flags missing image alt text,
heading hierarchy jumps, ambiguous link labels, empty table headers, and
selected raw-HTML issues in text, JSON, or SARIF. The same engine powers a
GitHub Action with inline annotations and a job summary.

[Try the browser playground](https://forrestsweet.github.io/mda11y/) without
installing anything. It runs locally in the page and does not upload Markdown.

- Current release: [`v0.1.1`](https://github.com/forrestsweet/mda11y/releases/tag/v0.1.1)
- Evidence: 21/21 tests, a zero-diagnostic documentation self-check, a clean
  production dependency audit, Node.js 20/22 CI, an Action smoke test, and a
  successful Pages deploy.
- Boundary: this is a deterministic source linter, not a WCAG conformance
  claim. It does not measure rendered contrast, reading order, screen-reader
  output, keyboard behavior, motion, or prose quality.

### [SkillQuarantine](https://github.com/forrestsweet/skillquarantine)

Treat third-party Agent Skills like untrusted packages: resolve a GitHub ref
to an immutable commit, quarantine and hash the tree, inspect static prompt
and capability risks, and install only the exact manifest ID a reviewer
approves. Later verification detects modified, missing, added, and
mode-changed files.

Inspect the [clean example](https://github.com/forrestsweet/skillquarantine/tree/v0.3.0/examples/clean-skill)
or run the pinned CLI:

```sh
npx --yes github:forrestsweet/skillquarantine#c38a723ffac46d4e502b76c64730eef079fb05e1 examine forrestsweet/skillquarantine@v0.3.0 --path examples/clean-skill --fail-on high
```

- Current release: [`v0.3.0`](https://github.com/forrestsweet/skillquarantine/releases/tag/v0.3.0)
- Evidence: 41 Node tests, a Node.js 20/22/24 CI matrix, a read-only
  `node20` GitHub Action smoke job against clean and risky fixtures, and a
  clean-profile smoke run of the commit-pinned command.
- Boundary: static analysis supports review but is not a safety certificate.
  The tool does not sandbox the agent that later reads an approved skill and
  does not support private repositories. The npm registry package remains
  unpublished.

### [Commit Receipt](https://github.com/forrestsweet/commitreceipt)

Turn a local Git commit range into deterministic SVG, Markdown, and
schema-versioned JSON receipts. Commit Receipt fingerprints the canonical
binary Git diff with SHA-256 and records declared collaboration or
AI-assistance trailers without contacting a model or network service.

[Open the offline browser workspace](https://forrestsweet.github.io/commitreceipt/)
or create all formats for the current commit:

```sh
npx --yes github:forrestsweet/commitreceipt --all receipt
```

- Current release: [`v0.2.0`](https://github.com/forrestsweet/commitreceipt/releases/tag/v0.2.0)
- Evidence: 8/8 Node tests, syntax and docs checks, Node.js 20/22/24 CI, a
  hosted-runner composite Action smoke test, and a successful Pages deploy.
- Boundary: verification outcomes are explicitly `author-declared`.
  Commit Receipt does not execute the listed commands or certify security,
  licensing, authorship, or release readiness. An absent trailer is not proof
  that AI was not involved.

## More public tools

| Project | Purpose | Entry |
| --- | --- | --- |
| [Hourloom](https://github.com/forrestsweet/hourloom) | Offline desktop timeline for comparing working hours across cities | [macOS arm64](https://github.com/forrestsweet/hourloom/releases/download/v0.1.1/hourloom-v0.1.1-macos-arm64.tar.gz) · [`v0.1.1`](https://github.com/forrestsweet/hourloom/releases/tag/v0.1.1) |
| [Conflict Dossier](https://github.com/forrestsweet/conflict-dossier) | Deterministic provenance and review report for unresolved two-sided Git merges | [demo](https://forrestsweet.github.io/conflict-dossier/) · [`v0.2.0`](https://github.com/forrestsweet/conflict-dossier/releases/tag/v0.2.0) |
| [AssistLedger](https://github.com/forrestsweet/assistledger) | Canonical ledger and verifier for explicit AI-assistance trailers in Git history | [scanner](https://forrestsweet.github.io/assistledger/) · [`v0.2.0`](https://github.com/forrestsweet/assistledger/releases/tag/v0.2.0) |
| [PolicyFit](https://github.com/forrestsweet/policyfit) | Quoted, commit-pinned AI contribution rules and policy index | [index](https://forrestsweet.github.io/policyfit/policy-index.html) · [`v0.3.1`](https://github.com/forrestsweet/policyfit/releases/tag/v0.3.1) |
| [ShipSkeptic](https://github.com/forrestsweet/shipskeptic) | Read-only GitHub launch preflight and portable Agent Skill | [preview](https://forrestsweet.github.io/shipskeptic/) · [`v0.4.45`](https://github.com/forrestsweet/shipskeptic/releases/tag/v0.4.45) |
| [TagSignal](https://github.com/forrestsweet/tagsignal) | SVG and JSON evidence for public GitHub release facts | [workbench](https://forrestsweet.github.io/tagsignal/) · [`v0.2.1`](https://github.com/forrestsweet/tagsignal/releases/tag/v0.2.1) |
| [PasteWarden](https://github.com/forrestsweet/pastewarden) | Local scanner for dangerous shell pastes and credential-shaped tokens | [browser scanner](https://forrestsweet.github.io/pastewarden/) · [`v0.2.1`](https://github.com/forrestsweet/pastewarden/releases/tag/v0.2.1) |
| [Agent Replay](https://github.com/forrestsweet/dsh-agent-replay) | Redacted, offline replays for DeepSeek Harness agent sessions | [studio](https://forrestsweet.github.io/dsh-agent-replay/studio.html) · [`v0.6.0`](https://github.com/forrestsweet/dsh-agent-replay/releases/tag/v0.6.0) |
| [Codex Sidebar Kit](https://github.com/forrestsweet/codex-sidebar-kit) | Configuration-driven local Web apps for the Codex Desktop sidebar | [browser preview](https://forrestsweet.github.io/codex-sidebar-kit/) · [`v0.2.1`](https://github.com/forrestsweet/codex-sidebar-kit/releases/tag/v0.2.1) |
| [Profile Medic](https://github.com/forrestsweet/dsh-profile-medic) | Offline diagnostics and explicit recovery for DeepSeek Harness profiles | [`v0.1.0`](https://github.com/forrestsweet/dsh-profile-medic/releases/tag/v0.1.0) |
| [Pi Desktop](https://github.com/forrestsweet/pi-desktop) | Desktop client for the Pi coding agent | [repository](https://github.com/forrestsweet/pi-desktop) |

## Evidence first

- Every important claim points to a command, test, release asset, CI run, or
  reproducible demo.
- Local-first and read-only are defaults where broad access is unnecessary;
  broader access must be explicit and explainable.
- AI involvement is disclosed plainly in the relevant profile, repository,
  commit, and release materials.
- Engagement is never manufactured with purchased activity, follow or star
  exchanges, bulk outreach, invented social proof, or concealed automation.

## Feedback

Use the issue tracker on the relevant project with a minimal reproducible
example and no private data or credentials. For a security-sensitive report,
use that repository's GitHub security advisory form instead of a public issue.
