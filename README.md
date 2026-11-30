# edel-ai-config

Agent skills and MCP configuration for the Edel PERPS public API. Install them into your coding
agent, then let the agent read the Edel developer docs and trade only after you say so.

## Public MCP servers

Every plugin package in this repository carries the `edel-markets` skill plus the public Edel MCP
endpoints, authenticated with your own API key only. Never use another person's browser session.

| Server | Environment | URL | Environment variable |
| --- | --- | --- | --- |
| `edel-mainnet` | MainNet (live, real funds) | `https://mcp.edel-api.xyz/mcp` | `EDEL_MCP_KEY_MAINNET` |
| `edel-testnet` | TestNet (test venue) | `https://mcp-testnet.edel-api.xyz/mcp` | `EDEL_MCP_KEY_TESTNET` |
| `edel-development` | Development (test venue) | `https://mcp-dev.edel-api.xyz/mcp` | `EDEL_MCP_KEY_DEVELOPMENT` |

Each server needs its own key, approved on that venue. Approve a key in your browser and store it
in the macOS login Keychain with `scripts/connect.sh` (see [mcp/README.md](mcp/README.md)), then
export `EDEL_MCP_KEY_MAINNET`, `EDEL_MCP_KEY_TESTNET` or `EDEL_MCP_KEY_DEVELOPMENT` in your shell
profile before starting your agent client. Test a new client on TestNet or Development first.

## Platform status

Each package was installed into a throwaway home or config folder, never the global config. Every
MCP package reaches the public MCP and gets the documented `401` with `nextTool: edel_connect`
until you approve your own key. A public read (`GET /v2/markets`) returns the live markets
on MainNet, TestNet and Development. Status: tested means installed and run with the
real CLI; structure-checked means checked against the platform's published format because its CLI
is not on the test machine. The `edel-mainnet` server was added on 2026-11-06 with the same URL and
header shape as the test venues. `scripts/smoke.sh mainnet` gets the documented `401`; the
per-platform runs in this table were made before that.

| Platform | Install | What it can do | MCP tool call | Status | Format doc |
| --- | --- | --- | --- | --- | --- |
| Claude Code | `claude plugin install edel@edel-ai-config` | Skill plus MainNet, TestNet and Development MCP | Reaches server, needs `edel_connect` key | tested on Development and TestNet; MainNet not run | <https://code.claude.com/docs/en/plugins-reference> |
| Codex | `codex plugin add edel@edel-ai-config` | Skill plus MainNet, TestNet and Development MCP | Reaches server, needs `edel_connect` key | tested on Development and TestNet; MainNet not run | <https://developers.openai.com/codex/plugins> |
| Grok | `grok plugin install Edel-Finance/edel-ai-config --trust` | Skill plus MainNet, TestNet and Development MCP | Reaches server, needs `edel_connect` key | tested on Development and TestNet; MainNet not run | `grok plugin --help` |
| Antigravity | `agy plugin install .` | Skill plus MainNet, TestNet and Development MCP | Reaches server, needs `edel_connect` key | tested on Development and TestNet; MainNet not run | `agy plugin validate --help` |
| Hermes | `hermes plugins install Edel-Finance/edel-ai-config --enable` | Skill; MCP added with `hermes mcp add` | Reaches server, needs `edel_connect` key | tested on Development and TestNet; MainNet not run | <https://agent-plugins.org> |
| Cursor | `cursor-agent --plugin-dir <clone>`, or a team marketplace | Skill plus MainNet, TestNet and Development MCP | Same URL and header, not run | structure-checked | <https://cursor.com/docs/plugins/building> |
| Gemini CLI | `gemini extensions install https://github.com/Edel-Finance/edel-ai-config` | Skill plus MainNet, TestNet and Development MCP | Same URL and header, not run | structure-checked | <https://geminicli.com/docs/extensions/reference/> |
| Pi | `pi install git:github.com/Edel-Finance/edel-ai-config` | Skill only (Pi has no MCP); REST through the skill | Not applicable | structure-checked | <https://github.com/badlogic/pi-mono/blob/main/packages/coding-agent/docs/packages.md> |
| OpenClaw | `openclaw skills install git:Edel-Finance/edel-ai-config` | Skill; MCP from `mcp/servers.json` | Same URL and header, not run | structure-checked | <https://docs.openclaw.ai> |
| ChatGPT custom GPT | Paste [chatgpt/](chatgpt/README.md) files into a GPT | Public read-only market data, no trading | Not applicable (REST Actions) | structure-checked; every action route answered on TestNet | <https://help.openai.com/en/articles/9442513> |
| ChatGPT MCP plugin | none | none | ChatGPT cannot send an API key | not yet | <https://developers.openai.com/plugins/build/auth> |

## Install by harness

### Claude Code

1. Add the marketplace and install the plugin:

   ```sh
   claude plugin marketplace add Edel-Finance/edel-ai-config
   claude plugin install edel@edel-ai-config
   ```

2. Approve your own key for each environment you use and store it in the OS secure credential
   store:

   ```sh
   scripts/connect.sh mainnet claude
   scripts/connect.sh testnet claude
   scripts/connect.sh development claude
   ```

   Or set the key with `/plugin`, then Installed, `edel`, Configure options. Do not pass a key on
   the command line.

3. Restart Claude Code and run `claude mcp list` and `claude plugin list` to verify the servers
   and skill.

### Codex

1. Add the marketplace and install the plugin:

   ```sh
   codex plugin marketplace add Edel-Finance/edel-ai-config
   codex plugin add edel@edel-ai-config
   ```

2. Export `EDEL_MCP_KEY_MAINNET`, `EDEL_MCP_KEY_TESTNET` or `EDEL_MCP_KEY_DEVELOPMENT` from your
   secret store before starting Codex.

3. Verify the installed plugin and MCP servers:

   ```sh
   codex plugin list
   codex mcp list
   ```

### Antigravity

1. Install the plugin from a clone of this repository (or point `agy plugin install` at the
   directory):

   ```sh
   agy plugin install .
   ```

2. Export `EDEL_MCP_KEY_MAINNET`, `EDEL_MCP_KEY_TESTNET` or `EDEL_MCP_KEY_DEVELOPMENT` from your
   secret store before starting Antigravity.

3. Verify the installed plugin, skill and MCP servers:

   ```sh
   agy plugin list
   ```

### Grok

1. Install and enable the plugin:

   ```sh
   grok plugin install Edel-Finance/edel-ai-config --trust
   grok plugin enable edel
   ```

   Or install through the Grok marketplace commands:

   ```sh
   grok plugin marketplace add Edel-Finance/edel-ai-config
   grok plugin install edel --trust
   grok plugin enable edel
   ```

2. Export `EDEL_MCP_KEY_MAINNET`, `EDEL_MCP_KEY_TESTNET` or `EDEL_MCP_KEY_DEVELOPMENT` from your
   secret store before starting Grok.

3. Verify the installed plugin and MCP servers:

   ```sh
   grok plugin list
   grok plugin details edel
   grok mcp doctor
   ```

### Hermes

1. Install the portable Agent Plugins v1 package:

   ```sh
   hermes plugins install Edel-Finance/edel-ai-config --enable
   ```

2. Add the MainNet MCP server. Hermes prompts for your key and saves it to its private secret
   store; the key never appears on the command line:

   ```sh
   hermes mcp add edel-mainnet --url https://mcp.edel-api.xyz/mcp --auth header
   ```

   Use `edel-testnet` and `https://mcp-testnet.edel-api.xyz/mcp` for TestNet, or
   `edel-development` and `https://mcp-dev.edel-api.xyz/mcp` for Development.

3. Verify the installed skill and MCP server:

   ```sh
   hermes plugins list --no-bundled
   hermes plugins show edel
   hermes mcp list
   ```

### OpenClaw

Install the OpenClaw skill from `.openclaw/skills/edel-markets/SKILL.md`:

```sh
openclaw skills install git:Edel-Finance/edel-ai-config
```

Or copy `.openclaw/skills/edel-markets` into `~/.openclaw/skills/edel-markets`, then add the
MCP entries from [mcp/servers.json](mcp/servers.json) to your OpenClaw MCP configuration.

### Cursor

`.cursor-plugin/plugin.json` carries the skill and the three MCP servers. The plugin is not in the
Cursor Marketplace yet. Add this repository as a team marketplace, or load a clone with
`cursor-agent --plugin-dir <clone>`. Set
`EDEL_MCP_KEY_MAINNET`, `EDEL_MCP_KEY_TESTNET` or `EDEL_MCP_KEY_DEVELOPMENT` as a plugin variable
under Plugins, then Configure. Never commit a key.

### Gemini CLI

```sh
gemini extensions install https://github.com/Edel-Finance/edel-ai-config
```

The install asks for your MainNet, TestNet and Development keys and keeps them in the extension's own
settings, marked sensitive. Leave one empty to skip that environment. Verify with
`gemini extensions list` and `/mcp` inside Gemini CLI.

### Pi

```sh
pi install git:github.com/Edel-Finance/edel-ai-config
```

Pi loads the `edel-markets` skill from `skills/`. Pi has no MCP client, so the skill uses the REST
API directly and follows `skills/edel-markets/AUTH.md`. Verify with `pi list`.

### ChatGPT

See [chatgpt/README.md](chatgpt/README.md). A custom GPT reads public market data through Actions.
ChatGPT cannot connect to the Edel MCP yet, because it does not send API keys.

### Install the skill only (any Agent Skills client)

```sh
npx skills add Edel-Finance/edel-ai-config --skill edel-markets
```

This adds one skill, `edel-markets`, to your agent. It covers every public Edel capability
(Spot, Perps, Common, and Organizations/Partners): REST `/v2`, WebSockets, MCP tools, strategy
agents, deposits and withdrawals. The skill reads `skills/edel-markets/AUTH.md` before any private
call and finds each capability in `skills/edel-markets/CAPABILITIES.md`.

## Generic MCP config and smoke test

[mcp/README.md](mcp/README.md) has a generic config, `mcp/servers.json`, that reads the key from
an environment variable or the macOS Keychain. It also has the smoke test:

```sh
scripts/smoke.sh mainnet testnet development
```

`scripts/check.sh` tests both scripts offline with a fake `curl`. It needs no key and no network.

## Onboarding for direct API use

Do these steps in order. Step 2 (and optional step 4, only for legacy personal-party sweeps or
external bridges) needs a human with a browser and a passkey. An agent cannot complete them alone.

1. Install the skill or plugin with the commands above.
2. Read [skills/edel-markets/AUTH.md](skills/edel-markets/AUTH.md). Create or reuse your signing
   identity (passkey plus delegated signing key), then log in, or authenticate with an approved
   trader or Business API organization key (`edel_ok_...`). The agent keeps credentials in memory
   and never prints them.
3. Let the agent run the read-only sanity check in AUTH.md: capabilities, account id, markets,
   account snapshot. Reads need only the bearer or key.
4. Deposit via the unified Omnibus Canton rail (`GET /v2/accounts/{accountId}/deposit-address`,
   `$0` deposit fee, 1-step credit using `custodyPartyId` and your required 10-digit `memo`) and
   withdraw directly in 1 hop to any external Canton Party ID (`destinationPartyId`). Personal
   Canton Party setup is optional and only required for legacy personal-party sweeps or external
   bridges (Squid Router, Circle xReserve).
5. Give the agent explicit permission for each order, transfer, deposit or withdrawal. The skill
   refuses to write without it.

A key expires (24 hours by default, 7 days at most). Approve a fresh key when the server answers
`401` with `nextTool: edel_connect`.

## Where the facts live

The docs are the source of truth. The skill points at them and quotes them; it does not restate
facts from memory.

- Developer docs: <https://docs.edel.finance/developers/overview> (live; one site for every venue).
- MCP and API keys: <https://docs.edel.finance/developers/accounts/for-agents>.
- REST contract: `GET <REST origin>/openapi.json` of the venue you use. The origins per venue are
  in `skills/edel-markets/AUTH.md`.
- CI: `.github/workflows/contract-names.yml` fails when the skill names an MCP tool or a REST
  route that the published contract does not have.
- This repo carries no SDK, MCP server, dependencies or copied contracts. See
  [AGENTS.md](AGENTS.md).

License: MIT. See [LICENSE](LICENSE).
