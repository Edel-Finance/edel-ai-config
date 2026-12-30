# Edel Swaps / RFQ API, Official SDKs, and Embeddable Swap Widget

This guide covers Edel's public Swaps / RFQ endpoints (`/v2/swaps/*`), realtime swap WebSocket
channels (`swap.quote` and `swap.order`), official multi-language SDKs, and the embeddable Swap
Widget across MainNet (`https://mainnet.edel-api.xyz`) and TestNet (`https://testnet.edel-api.xyz`).

The live `GET <REST origin>/openapi.json` and <https://docs.edel.finance/developers/swaps> are the
source of truth for exact schemas, limits, and error codes.

## Swaps / RFQ API (`/v2/swaps/*`)

Edel Swaps provides firm Request-for-Quote (RFQ) pricing over Edel Spot liquidity with atomic
on-ledger settlement via CIP-0112 V2 user allocations.

| Capability | REST route | Notes | Docs |
| --- | --- | --- | --- |
| List active Spot swap pairs and live book depth | `GET /v2/swaps/pairs` | Public discovery of supported input/output pairs | [swaps](https://docs.edel.finance/developers/swaps) |
| Request a firm short-lived swap quote | `POST /v2/swaps/quotes` | `20s` firm quote TTL; `maxSlippageBps` defaults to `100` bps (`1.0%`); returns `minAmountOutAtoms` and `priceImpactBps` | [rest-api/swaps](https://docs.edel.finance/developers/rest-api/swaps) |
| Accept a firm swap quote idempotently | `POST /v2/swaps/orders` | Requires `Idempotency-Key`; locks the firm quote for settlement | [rest-api/swaps](https://docs.edel.finance/developers/rest-api/swaps) |
| Submit signed CIP-0112 V2 user allocation | `POST /v2/swaps/orders/{swapId}/submit` | Fills and settles the swap atomically; enforces `>= 120s` lock TTL guard | [rest-api/swaps](https://docs.edel.finance/developers/rest-api/swaps) |
| Get live status of one swap order | `GET /v2/swaps/orders/{swapId}` | Current lifecycle state and settlement details | [rest-api/swaps](https://docs.edel.finance/developers/rest-api/swaps) |
| List swap orders and accrued integrator markup | `GET /v2/swaps/orders` | Paginated swap history and integrator markup | [rest-api/swaps](https://docs.edel.finance/developers/rest-api/swaps) |
| Get accrued and settled integrator swap markup earnings | `GET /v2/swaps/earnings` | Integrator fee attribution and settlement summary | [rest-api/swaps](https://docs.edel.finance/developers/rest-api/swaps) |

### Swap Execution Flow (CIP-0112 V2 Atomic Settlement)

1. Discover active pairs and live depth with `GET /v2/swaps/pairs`.
2. Request a firm quote with `POST /v2/swaps/quotes`. If `maxSlippageBps` is omitted, it defaults
   to `100` bps (`1.0%`). Inspect `minAmountOutAtoms`, `priceImpactBps`, and the `20s` quote TTL.
3. Show the quote to the owner and require an explicit "yes" before accepting.
4. Accept the quote with `POST /v2/swaps/orders`, sending a fresh `Idempotency-Key` header (reuse
   the same key on retry).
5. The owner signs the CIP-0112 V2 user allocation (which enforces a `>= 120s` lock TTL guard),
   then submits it to `POST /v2/swaps/orders/{swapId}/submit` for atomic on-ledger fill and
   settlement.
6. Stream live status updates on the `swap.order` WebSocket channel (or inspect one order with
   `GET /v2/swaps/orders/{swapId}`).

### Realtime Swap Channels and Protobuf Contract

- `swap.quote` ([docs](https://docs.edel.finance/developers/realtime/swap-quote)): live indicative
  and firm swap quote updates.
- `swap.order` ([docs](https://docs.edel.finance/developers/realtime/swap-order)): live swap order
  lifecycle and CIP-0112 V2 atomic settlement status transitions.
- Canonical Protobuf schema for all realtime streams:
  <https://docs.edel.finance/v2/contracts/realtime-streams.proto>
- Market ticker enhancement: `GET /v2/tickers` includes `info.tradeCount24h` for each market's
  24-hour trade count.

## Official Multi-Language SDKs (`Edel-Finance/edel-sdks`)

When writing application, bot, or integrator code, prefer the official Edel SDKs over hand-rolled
HTTP/WebSocket clients. Every SDK is generated directly from Edel's production OpenAPI 3.1,
AsyncAPI 3.1, and Protobuf contracts (399 OpenAPI endpoints and 32 AsyncAPI channels across MainNet
and TestNet).

Every SDK provides a thin core that handles:

- MainNet (`https://mainnet.edel-api.xyz`) and TestNet (`https://testnet.edel-api.xyz`) routing
- Bearer / API key authentication (`Authorization: Bearer <key>`)
- Automatic `Idempotency-Key` UUID injection on mutating requests
- Bounded exponential backoff retries and resilient WebSocket heartbeats/reconnects

### TypeScript (`@edel-finance/sdk`)

Install with `pnpm`:

```sh
pnpm add @edel-finance/sdk
```

```ts
import { EdelClient } from "@edel-finance/sdk";

const client = new EdelClient({
  network: "mainnet", // or "testnet"
  apiKey: process.env.EDEL_API_KEY,
});

// Request active swap pairs or a firm swap quote (Idempotency-Key injected on mutating calls)
const pairs = await client.request("GET", "/v2/swaps/pairs");

// Subscribe to realtime WebSocket streams
const ws = client.realtime();
ws.onMessage((frame) => console.log("stream frame:", frame));
ws.connect();
```

### Python (`edel-finance`)

Install with `pip` or `uv`:

```sh
pip install edel-finance
```

```python
import asyncio
import os
from edel_finance import EdelClient

async def main() -> None:
    async with EdelClient(network="mainnet", api_key=os.environ.get("EDEL_API_KEY")) as client:
        pairs = await client.request("GET", "/v2/swaps/pairs")
        print(pairs)

asyncio.run(main())
```

### Rust (`edel-sdk` on `buffa`)

Install with `cargo`:

```sh
cargo add edel-sdk
cargo add reqwest@0.12 --no-default-features
cargo add serde_json@1
cargo add tokio@1 --features macros,rt-multi-thread
```

The last three packages are dependencies of the example below. `edel-sdk` uses `buffa` for Protobuf
realtime stream decoding (`realtime-streams.proto`). Save the snippet as `src/main.rs` in a new
binary project and run `cargo run`. This public endpoint does not require credentials.

```rust
use edel_sdk::{EdelClient, EdelClientConfig, EdelNetwork};
use reqwest::Method;
use serde_json::Value;

#[tokio::main]
async fn main() -> Result<(), Box<dyn std::error::Error>> {
    let client = EdelClient::new(EdelClientConfig {
        network: EdelNetwork::Mainnet, // or EdelNetwork::Testnet
        ..Default::default()
    });

    let pairs: Value = client
        .request::<(), Value>(Method::GET, "/v2/swaps/pairs", None, None)
        .await?;
    println!("{pairs}");
    Ok(())
}
```

## Embeddable Swap Widget (`@edel-finance/swap-widget`)

Partners and dApps can embed Edel Swaps with fee attribution (`integratorId`) in three ways: React
component, Shadow DOM Web Component, or a 3-line standalone iframe.

Install the package with `pnpm`:

```sh
pnpm add @edel-finance/swap-widget
```

### 1. React Component

```tsx
import { EdelSwapWidget } from "@edel-finance/swap-widget";

export function SwapPage() {
  return (
    <EdelSwapWidget
      network="mainnet"
      integratorId="your-integrator-id"
      defaultFromAsset="USDCx"
      defaultToAsset="CC"
      theme="dark"
    />
  );
}
```

### 2. Web Component (`<edel-swap-widget>`)

Framework-agnostic Custom Element with Shadow DOM CSS isolation:

```ts
import { registerSwapWidgetElement } from "@edel-finance/swap-widget";

registerSwapWidgetElement();
```

```html
<edel-swap-widget
  network="mainnet"
  integrator-id="your-integrator-id"
  default-from="USDCx"
  default-to="CC"
  theme="dark"
></edel-swap-widget>
```

### 3. 3-Line Standalone iframe Embed

No build step required (`https://app.edel.finance/embed/swap` for MainNet or
`https://testnet.edel.finance/embed/swap` for TestNet):

```html
<iframe src="https://app.edel.finance/embed/swap?network=mainnet&from=USDCx&to=CC&theme=dark" title="Edel Swap Widget"
  width="100%" height="560" allow="clipboard-write"
  style="border:0;border-radius:18px;overflow:hidden;max-width:440px;"></iframe>
```
