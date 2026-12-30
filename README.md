<p align="center">
  <img src="assets/banner.svg" alt="Edel AI Config" width="100%">
</p>

# edel-ai-config

Agent skills and MCP server configs for Edel Markets (Spot, Perps, Swaps / RFQ, Official SDKs, Swap Widget, and the Business API). Install them into your coding agent so it can read live Edel docs, inspect markets, integrate Edel SDKs, and trade only when you explicitly approve an action or preauthorize a bounded Spot strategy mandate.

## Quick start

If your client supports Agent Skills, install the `edel-markets` skill directly:

```sh
npx skills add Edel-Finance/edel-ai-config --skill edel-markets
```

To install both the skill and the Edel MCP servers, pick your client in the install section below.

## Public MCP servers

Every plugin in this repo ships the `edel-markets` skill alongside two public MCP endpoints (MainNet and TestNet). Each environment needs its own API key approved in your browser (never share someone else's browser session).

| Server | Environment | URL | Environment variable |
| --- | --- | --- | --- |
| `edel-mainnet` | MainNet (real funds) | `https://mcp.edel-api.xyz/mcp` | `EDEL_MCP_KEY_MAINNET` |
| `edel-testnet` | TestNet | `https://mcp-testnet.edel-api.xyz/mcp` | `EDEL_MCP_KEY_TESTNET` |

Approve a key and save it to your macOS Keychain with `scripts/connect.sh` (details in [mcp/README.md](mcp/README.md)), then export the matching environment variable before starting your client. Keys expire after 24 hours by default (7 days max); when a server returns `401` with `nextTool: edel_connect`, approve a new key. Try TestNet first when setting up a new client.

## Install by client

For clients that read environment variables (`Codex`, `Antigravity`, `Grok`, `Cursor`), export `EDEL_MCP_KEY_MAINNET` or `EDEL_MCP_KEY_TESTNET` from your secret store before starting the client. Never commit a key or pass one on the command line.

### Claude Code

```sh
claude plugin marketplace add Edel-Finance/edel-ai-config
claude plugin install edel@edel-ai-config
```

Store your key for each venue you use (or configure it inside Claude Code via `/plugin` > Installed > `edel` > Configure options):

```sh
scripts/connect.sh mainnet claude
scripts/connect.sh testnet claude
```

Restart Claude Code, then check with `claude mcp list` and `claude plugin list`.

### Codex

```sh
codex plugin marketplace add Edel-Finance/edel-ai-config
codex plugin add edel@edel-ai-config
```

Verify with `codex plugin list` and `codex mcp list`.

### Antigravity

Clone this repo and install the plugin from the directory:

```sh
agy plugin install .
```

Verify with `agy plugin list`.

### Grok

```sh
grok plugin install Edel-Finance/edel-ai-config --trust
grok plugin enable edel
```

Verify with `grok plugin list`, `grok plugin details edel`, and `grok mcp doctor`.

### Hermes

```sh
hermes plugins install Edel-Finance/edel-ai-config --enable
hermes mcp add edel-mainnet --url https://mcp.edel-api.xyz/mcp --auth header
```

Hermes prompts for your key and keeps it in its private secret store. For TestNet, swap in `edel-testnet` (`https://mcp-testnet.edel-api.xyz/mcp`). Verify with `hermes plugins list --no-bundled`, `hermes plugins show edel`, and `hermes mcp list`.

### OpenClaw

```sh
openclaw skills install git:Edel-Finance/edel-ai-config
```

You can also copy `.openclaw/skills/edel-markets` into `~/.openclaw/skills/edel-markets` and add the MCP servers from [mcp/servers.json](mcp/servers.json).

### Cursor

`.cursor-plugin/plugin.json` includes the skill and both MCP servers (MainNet and TestNet). Add this repo as a team marketplace or load a local clone with `cursor-agent --plugin-dir <clone>`, then set your environment variables under Plugins > Configure.

### Gemini CLI

```sh
gemini extensions install https://github.com/Edel-Finance/edel-ai-config
```

The installer prompts for your MainNet and TestNet keys and marks them sensitive (leave either venue blank to skip it). Verify with `gemini extensions list` and `/mcp`.

### Pi

```sh
pi install git:github.com/Edel-Finance/edel-ai-config
```

Pi loads `edel-markets` from `skills/` and talks to the REST API directly using `skills/edel-markets/AUTH.md`. Verify with `pi list`.

### ChatGPT

See [chatgpt/README.md](chatgpt/README.md) to set up a read-only custom GPT backed by REST Actions. ChatGPT cannot connect to the Edel MCP servers yet because it does not send API keys.

## Supported clients

| Client | Includes | Verification status |
| --- | --- | --- |
| Claude Code | Skill + MCP (MainNet, TestNet) | Tested on TestNet |
| Codex | Skill + MCP (MainNet, TestNet) | Tested on TestNet |
| Grok | Skill + MCP (MainNet, TestNet) | Tested on TestNet |
| Antigravity | Skill + MCP (MainNet, TestNet) | Tested on TestNet |
| Hermes | Skill + MCP (`hermes mcp add`) | Tested on TestNet |
| Cursor | Skill + MCP (MainNet, TestNet) | Manifest checked |
| Gemini CLI | Skill + MCP (MainNet, TestNet) | Manifest checked |
| OpenClaw | Skill + MCP (`mcp/servers.json`) | Manifest checked |
| Pi | Skill only (REST via `AUTH.md`) | Manifest checked |
| ChatGPT custom GPT | Public read-only REST Actions | Routes checked on TestNet |

## Using the REST API directly

1. Install the skill or plugin.
2. Follow [skills/edel-markets/AUTH.md](skills/edel-markets/AUTH.md) to sign in with a passkey and delegated signing key, or use an approved trader or Business API organization key (`edel_ok_...`). A human must complete passkey steps in a browser.
3. Run the read-only check in `AUTH.md` (capabilities, account id, markets, account snapshot).
4. Deposit through the Omnibus Canton rail (`GET /v2/accounts/{accountId}/deposit-address` gives your `custodyPartyId` and required 10-digit `memo`, with a `$0` deposit fee). Withdraw in 1 hop to any external Canton Party ID (`destinationPartyId`). Personal Canton Party setup is only needed for legacy sweeps or external bridges (Squid Router, Circle xReserve).
5. Confirm each order, transfer, deposit, or withdrawal before the agent submits it. For Spot orders only, you may instead preauthorize a revocable, expiring, locally enforced bounded Spot mandate as defined in [skills/edel-markets/AUTH.md](skills/edel-markets/AUTH.md). Transfers, deposits, withdrawals, funding, Perps, Swaps, and deploys always require separate per-action approval.

## Generic config and smoke tests

[mcp/README.md](mcp/README.md) documents the generic `mcp/servers.json` config and two scripts for checking your setup:

```sh
scripts/smoke.sh mainnet testnet
scripts/check.sh
```

`scripts/check.sh` runs offline against a mock `curl` with no keys or network access.

## References

This repo contains no SDK, MCP server code, or copied contracts. Live documentation is the source of truth:

- Developer docs: <https://docs.edel.finance/developers/overview>
- Swaps / RFQ docs: <https://docs.edel.finance/developers/swaps>
- Swaps, official SDKs (`@edel-finance/sdk`, `edel-finance`, `edel-sdk`), and Swap Widget guide: [skills/edel-markets/SWAPS_AND_SDKS.md](skills/edel-markets/SWAPS_AND_SDKS.md)
- Agent and MCP guide: <https://docs.edel.finance/developers/accounts/for-agents>
- Realtime Protobuf schema: <https://docs.edel.finance/v2/contracts/realtime-streams.proto>
- OpenAPI spec: `GET <REST origin>/openapi.json` (venue URLs are in `skills/edel-markets/AUTH.md`)
- Contract CI check: `.github/workflows/contract-names.yml`
- Repo rules: [AGENTS.md](AGENTS.md)

License: MIT. See [LICENSE](LICENSE).
