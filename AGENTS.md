# Agent rules for edel-ai-config

This repository distributes agent skills and MCP client configuration for the Edel PERPS public
API. Nothing else.

Read [Coding standards](CODING_STANDARDS.md) for review judgments. The safety rules below remain authoritative.

## Scope

- Keep the owner-selected engineering review skill and provenance at `.agents/skills/code-review/`; it is repository policy, not a distributed public trading capability.
- Keep it small: `README.md`, `AGENTS.md`, `CODING_STANDARDS.md`, `GLOSSARY.md`, `LICENSE`, `.gitignore`, the skill setup notes in `docs/agents/`, `skills/<name>/SKILL.md` with its local
  references, the plugin and skill manifests for Claude Code (`.claude-plugin/`), Codex
  (`.codex-plugin/`, `.agents/plugins/`, `skills/.codex-plugin/`), Grok (`.grok-plugin/`,
  `skills/plugin.json`, `skills/.mcp.json`), Antigravity (`plugin.json`, `mcp_config.json`),
  Hermes (`plugin.json`, `mcp.json`), Cursor (`.cursor-plugin/`), Gemini CLI
  (`gemini-extension.json`), Pi (the conventional `skills/` folder), ChatGPT (`chatgpt/`),
  OpenClaw (`.openclaw/skills/`), the shared `.mcp.json` and
  generic client config in `mcp/`, the shell helpers in `scripts/` (`connect.sh`, `smoke.sh`, and
  the offline `check.sh` that tests them), the `contract-names` CI check in `.github/`, and the
  hourly `sync-public-tools` workflow that regenerates `skills/edel-markets/TOOLS.md` from the same
  public sources. Install paths include `npx skills add Edel-Finance/edel-ai-config`,
  `claude plugin install edel@edel-ai-config`, `codex plugin add edel@edel-ai-config`,
  `agy plugin install`, `grok plugin install Edel-Finance/edel-ai-config --trust`, and
  `hermes plugins install Edel-Finance/edel-ai-config`.
- The docs are the source of truth. A skill points at the docs page or the live contract and
  quotes it. It never states a limit, scope, field or status from memory.
- The `contract-names` check reads only public sources and needs no secret. Never add a token.
- `sync-public-tools` reads the same public sources. Its only optional secret is `SYNC_PR_TOKEN`
  (pull requests write on this repository), because the organization does not let `GITHUB_TOKEN`
  open pull requests. It pushes only `automation/sync-public-tools`, never `main`. Never edit
  `TOOLS.md` by hand.
- No application code, SDK, MCP server, package manifest, lockfile or dependency. The helpers use
  only `bash`, `curl` and the OS credential tool.
- MCP configs point only at the public MCP URL of each environment: MainNet
  (`https://mcp.edel-api.xyz/mcp`) and TestNet. Each server has its own key variable.
  MainNet moves real funds; TestNet stays the test venue.
- MCP auth uses the user's own API key from the OS secure store or an environment variable. Never a
  key in a repo file or on a command line, and never another person's browser session.
- No copied OpenAPI, AsyncAPI, Postman or realtime contract files. Link to the live docs and the
  live `GET /openapi.json` instead. Copies drift.
  One exception: `chatgpt/actions.openapi.json` is a small read-only subset for a custom GPT,
  because a GPT needs only the public reads. `contract-names` fails when it drifts.
- Public API only. Document the routes and channels in the public OpenAPI and AsyncAPI documents,
  including their use by public trading bots. Do not document Admin, operator or internal
  bot-control surfaces, internal service hostnames, environment variables, provider request
  bodies or private runbooks.
- Verified public origins (the REST, WebSocket and docs hosts in the public docs) are not secrets
  and may be written down.

## Safety

- No secrets, tokens, tickets, passkeys, private keys, connection strings or Party identifiers,
  in any file, example, commit or log. Examples hold credentials in memory only and print only
  status, booleans, `code`, `retryable` and `requestId`. Never put a credential on a command line.
- Authentication comes first. Every public trading skill must require the AUTH.md order, moving
  through capabilities, signing identity (or organization API key), login, account id, reads,
  optional personal Canton Party binding only when using legacy sweeps or external bridges, and
  explicit owner permission per money action by default. The only narrow exception is autonomous
  Spot order management under an explicit, revocable, expiring, locally enforced bounded Spot
  mandate defined in `skills/edel-markets/AUTH.md`. A key scope is necessary and never itself
  consent, stricter workspace or venue rules always win, and transfers, deposits, withdrawals,
  funding, deploys, Perps, Swaps and all other non-Spot actions still require separate per-action
  owner approval.
- A Canton Party binding is not the signing identity. Registration creates the passkey and the
  delegated signing key; secure setup binds the Party. Say which one you mean.
- Never describe a passkey or DFNS User Action as something an agent completes unattended. A human
  approves each one in a browser.
- On `401` or `403`, classify (authentication rejected, forbidden), read the documented `code`,
  and stop. No blind retry and no invented diagnosis.
- Never invent an endpoint. Every route named here must exist in the live OpenAPI document, and
  every MCP tool on the public MCP tools page; CI enforces both. Mark unavailable paths as
  unavailable, do not work around them.

- The scripts treat every remote value as untrusted. Check each one against a strict pattern
  before use, numbers as digits only before any bash arithmetic, and stop with a line that names a
  missing field. Run `scripts/check.sh` after any script change.
- Before pushing, run the tracked offline gate with `git -c core.hooksPath=.githooks push`: Prettier 3.9.10 for changed policy Markdown, shfmt 3.14.1 for shell formatting, ShellCheck 0.11.0, Ruff 0.15.6 for the Python gate, then all offline shell and process-fixture checks. CI installs these development tools; they add no runtime capability. The existing public-contract Python tools are unchanged; Ruff applies to the new gate and its separate unit tests.

## Style

- English only. Plain, active sentences. No em dashes.
- Public trading skill frontmatter: one-line quoted `description` that starts with `Trigger:`. Preserve the owner-supplied canonical engineering review content and semantics; existing repository formatting may reflow its Markdown.
- Keep public trading `SKILL.md` under about 700 tokens. Put detail in a sibling reference file. The canonical engineering review skill retains its supplied content and semantics.
- Update this repo when the public contract changes, not before.

## Agent skills

### Issue tracker

GitHub Issues of this repo, via the `gh` CLI. See `docs/agents/issue-tracker.md`.

### Triage labels

Default five-role vocabulary (`needs-triage`, `needs-info`, `ready-for-agent`, `ready-for-human`, `wontfix`). See `docs/agents/triage-labels.md`.

### Domain docs

Single-context: root `GLOSSARY.md` plus `docs/adr/`. See `docs/agents/domain.md`.

Pull requests of one feature or with dependencies are stacked with `gh stack`; see [CODING_STANDARDS.md](CODING_STANDARDS.md#stack-related-pull-requests).

## Canonical engineering review policy

Load the [canonical Matt code-review skill](.agents/skills/code-review/SKILL.md) for every engineering PR review. Pin one complete candidate head and fixed main commit/merge-base, link the originating spec issue, and run exactly two independent agents in parallel: **Standards** and **Spec**. Load repository standards, relevant domain rules and the skill's Fowler smell baseline; publish the actual reports side by side under the personal GitHub user `ogarciarevett`. The author does not supply their own approval.

Start review only after CI is green at that head. Preserve valid approvals, original reports and reviewer history. These are two agents in one review, not two mandatory rounds or an automatic second whole review. Actual source corrections may receive scoped confirmation from the same reviewers; PR metadata changes do not reset code review. The `pr` skill is a PR body template, not another reviewer. Designer review applies only to actual visual work. Security, money and test-integrity criteria belong within the two axes and existing domain standards. Explicitly invoked standalone adversarial reviews retain their own contracts and are not automatic PR gates.

Two actual code PASS reports plus current CI and Designer PASS only for visual work allow the whole compatible official `gh stack` to merge with `gh stack merge`, without another Chief approval or Development soak. Preserve all actual hooks, CI gates and meaningful tests. Merge permission does not authorize deployment, money actions or issue closure: issues close only with MainNet acceptance proof. Use `Refs` for this policy slice. All GitHub writes use `ogarciarevett`; the App is read-only for CI/Actions. Verify the effective `gh api user` before publication without changing authentication or accounts.
