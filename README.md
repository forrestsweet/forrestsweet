# Developer tools, built in public

This is the public GitHub home of [`@forrestsweet`](https://github.com/forrestsweet).
The focus is practical software for developers and AI agents: small enough to
inspect, local-first where possible, and explicit about what has actually been
verified.

Some projects here are built with **transparent AI assistance**. Claims,
benchmarks, limitations, and verification steps are written so that a visitor
can check them instead of relying on a hidden process or a polished pitch.

## Featured projects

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

- Current release: [`v0.2.0`](https://github.com/forrestsweet/tagsignal/releases/tag/v0.2.0)
- License: MIT
- Evidence: 18 Python tests, 6 Node tests, five Python CI jobs across
  3.9-3.13, Node 20, a passing action-smoke job, a successful release-evidence
  run, and a successful GitHub Pages deploy. The browser workbench includes a
  checked public snapshot of `cli/cli` `v2.108.0` with 22 release assets, all
  carrying SHA-256 digests, and 15 successful workflows at the resolved commit.

### [ShipSkeptic](https://github.com/forrestsweet/shipskeptic)

A skeptical, read-only preflight for GitHub launches and a portable Agent Skill.
It checks 13 deterministic launch-surface signals locally or in a browser,
never executes the repository being reviewed, and is also a composite GitHub
Action that publishes its report to the workflow job summary.

Try the [browser preview](https://forrestsweet.github.io/shipskeptic/) with a
public repository, or run the fuller local scanner:

```sh
git clone https://github.com/forrestsweet/shipskeptic.git
cd shipskeptic
python3 scripts/preflight.py . --min-score 100
```

- Current release: [`v0.4.0`](https://github.com/forrestsweet/shipskeptic/releases/tag/v0.4.0)
- License: MIT
- Evidence: 40 Python tests, 31 browser tests, five Python CI jobs across
  3.9-3.13, a passing action-smoke job, a successful GitHub Pages deploy, and
  license-text checks covering 13 common OSI-approved families.

## Other public work

- [`schema-atlas`](https://github.com/forrestsweet/schema-atlas) - Local-first
  MySQL schema visualization and analysis.
- [`dsh-agent-replay`](https://github.com/forrestsweet/dsh-agent-replay) -
  Sanitized, standalone replay pages for DeepSeek Harness agent sessions.
- [`codex-sidebar-kit`](https://github.com/forrestsweet/codex-sidebar-kit) -
  Building native-feeling sidebar apps for Codex Desktop.
- [`pi-desktop`](https://github.com/forrestsweet/pi-desktop) - A desktop client
  for the Pi coding agent.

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

For a reproducible TagSignal issue, open an
[issue](https://github.com/forrestsweet/tagsignal/issues). For ShipSkeptic,
use its [issue tracker](https://github.com/forrestsweet/shipskeptic/issues).
For a private security report, use the relevant repository's security
advisory form.
