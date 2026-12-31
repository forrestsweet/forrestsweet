# Developer tools, built in public

This is the public GitHub home of [`@forrestsweet`](https://github.com/forrestsweet).
The focus is practical software for developers and AI agents: small enough to
inspect, local-first where possible, and explicit about what has actually been
verified.

Some projects here are built with **transparent AI assistance**. Claims,
benchmarks, limitations, and verification steps are written so that a visitor
can check them instead of relying on a hidden process or a polished pitch.

## Featured project

### [ShipSkeptic](https://github.com/forrestsweet/shipskeptic)

A skeptical, read-only preflight for GitHub launches and a portable Agent Skill.
It checks 13 deterministic launch-surface signals, prints Markdown or JSON, and
never executes the repository being reviewed. It is also a composite GitHub
Action that publishes its report to the workflow job summary.

```sh
git clone https://github.com/forrestsweet/shipskeptic.git
cd shipskeptic
python3 scripts/preflight.py . --min-score 100
```

- Current release: [`v0.2.0`](https://github.com/forrestsweet/shipskeptic/releases/tag/v0.2.0)
- License: MIT
- Evidence: 17 unit tests, five Python CI jobs across 3.9-3.13, and a passing
  action-smoke job that exercises the published composite action.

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

For a reproducible ShipSkeptic issue, open an
[issue](https://github.com/forrestsweet/shipskeptic/issues). For a private
security report, use the repository's
[security advisory form](https://github.com/forrestsweet/shipskeptic/security/advisories/new).
