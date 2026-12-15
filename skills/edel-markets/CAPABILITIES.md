# Edel public capabilities (v2)

Each row pairs a public MCP tool or SDK capability with its corresponding REST `/v2` route,
API key scope and documentation. Before you use a row, open its
docs page and the route description in the live `GET <REST origin>/openapi.json`. Limits,
fields, statuses and error codes live there. Do not copy them from here or from memory.

The CI check in this repo fails when a tool named here is missing from the live MCP tools docs
page (<https://docs.edel.finance/developers/mcp/tools>) or a route named here is missing from the
live TestNet `GET /openapi.json`. A capability that is absent from the live contract of your venue
is unavailable there. MainNet and TestNet can serve different route sets: read the
`/openapi.json` of the venue you use.

Docs root: <https://docs.edel.finance/developers/overview>.

## Surfaces

| Surface | What it is | Docs |
| --- | --- | --- |
| REST `/v2` | The public API for Spot, Perps, Swaps (RFQ), Common and Organizations/Partners (CCXT wire shape). | <https://docs.edel.finance/developers/rest-reference> |
| Swaps / RFQ | Firm short-lived Spot swap quotes (`/v2/swaps/*`) with CIP-0112 V2 atomic settlement and realtime channels. | <https://docs.edel.finance/developers/swaps> |
| WebSockets | Live market, swap and account channels (canonical Protobuf: `realtime-streams.proto`). Needs a realtime ticket for private channels. | <https://docs.edel.finance/developers/realtime-reference> |
| Official SDKs & Swap Widget | TypeScript (`@edel-finance/sdk`), Python (`edel-finance`), Rust (`edel-sdk` on `buffa`), and `@edel-finance/swap-widget` (React / Web Component / iframe). | [SWAPS_AND_SDKS.md](SWAPS_AND_SDKS.md) |
| MCP | Hosted tools with public market reads and authenticated account actions. | <https://docs.edel.finance/developers/mcp/tools> |

Use MCP for snapshots and WebSockets for live updates. Public Spot reads and the Pre-IPO
list and detail tools work without a key. For other hosted tools, use an approved read-capable
key with the required permissions. For an organization key, select the intended linked account.

## Connect and status

| Capability | MCP tool | REST route | Scope | Docs |
| --- | --- | --- | --- | --- |
| Connect an agent (device grant) | `edel_connect` | `POST /v2/agent-connect/start`, `POST /v2/agent-connect/complete` | none | [for-agents](https://docs.edel.finance/developers/accounts/for-agents) |
| Read the current key metadata | `edel_connect` | `GET /v2/api-keys/current` | `read` | [api-keys](https://docs.edel.finance/developers/authentication/api-keys) |
| Account readiness and Party status | `edel_status` | `GET /v2/accounts/{accountId}`, `GET /v2/accounts/{accountId}/party` | `read` | [for-agents](https://docs.edel.finance/developers/accounts/for-agents) |
| Account snapshot | `edel_account` | `GET /v2/accounts/{accountId}` | `read` | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Account balance (CCXT shape) | `edel_fetch_balance` | `GET /v2/accounts/{accountId}` | `read` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Portfolio equity and PnL history | `edel_portfolio_history` | `GET /v2/accounts/{accountId}/portfolio/history` | `read` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Venue state and availability of each action | `edel_system_status` | `GET /v2/system/status` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Read the account's acceptance of the current trading terms | `edel_terms` | `GET /v2/accounts/{accountId}/terms` | `read` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| The owner's own profile (email, sign-in providers, passkeys, Party, key metadata) | `edel_me` | `GET /v2/me` | `read` | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| The owner's passkeys and their status in this venue | `edel_passkeys` | `GET /v2/accounts/{accountId}/passkeys` | `read` | [for-humans](https://docs.edel.finance/developers/accounts/for-humans) |
| The account's fee tier | `edel_fee_tier` | `GET /v2/accounts/{accountId}/fee-tier` | `read` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Trading fees for Spot and Perps (CCXT shape) | `edel_fetch_trading_fees` | `GET /v2/spot/trading-fees`, `GET /v2/perps/trading-fees` | `read` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| The account's active campaigns | `edel_campaigns` | `GET /v2/accounts/{accountId}/campaigns` | `read` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| The account's campaign earnings | `edel_campaign_earnings` | `GET /v2/accounts/{accountId}/campaign-earnings` | `read` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |

## Markets (Spot and Perps)

| Capability | MCP tool | REST route | Scope | Docs |
| --- | --- | --- | --- | --- |
| Fetch Spot and Perps markets (CCXT shape) | `edel_fetch_markets` | `GET /v2/spot/markets`, `GET /v2/perps/markets` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Market catalogue | `edel_markets` | `GET /v2/markets` | none | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Supported currencies (CCXT shape) | `edel_fetch_currencies` | `GET /v2/currencies` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| One market | `edel_market` | `GET /v2/markets/{marketId}` | none | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Upcoming markets | `edel_upcoming_markets` | `GET /v2/markets/upcoming` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Stats and book snapshot | `edel_price` | `GET /v2/markets/{symbol}/stats`, `GET /v2/markets/{symbol}/book` | none | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Order book for Spot or Perps (CCXT shape) | `edel_fetch_order_book` | `GET /v2/spot/markets/{symbol}/book`, `GET /v2/perps/markets/{symbol}/book` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Single market ticker for Spot or Perps (CCXT shape) | `edel_fetch_ticker` | `GET /v2/spot/markets/{symbol}/stats`, `GET /v2/perps/markets/{symbol}/stats` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Tickers for Spot or Perps markets (CCXT shape) | `edel_fetch_tickers` | `GET /v2/spot/tickers`, `GET /v2/perps/tickers` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Ticker snapshots for all or selected markets (CCXT shape, includes `info.tradeCount24h`) | `edel_market_tickers` | `GET /v2/tickers` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Recent public trades for Spot or Perps (CCXT shape) | `edel_fetch_trades` | `GET /v2/spot/markets/{symbol}/trades`, `GET /v2/perps/markets/{symbol}/trades` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Recent public trades of one market (CCXT shape) | `edel_market_trades` | `GET /v2/markets/{symbol}/trades` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| OHLCV candles for Spot or Perps (CCXT shape) | `edel_fetch_ohlcv` | `GET /v2/spot/markets/{symbol}/candles`, `GET /v2/perps/markets/{symbol}/candles` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Candles | `edel_candles` | `GET /v2/markets/{symbol}/candles` | none | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Venue open interest, 24h volume and mean funding rates per settlement asset | `edel_venue_totals` | `GET /v2/venue/totals` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Settled funding rates for one Perps market | `edel_fetch_funding_rate_history` | `GET /v2/perps/markets/{symbol}/funding-rate-history` | none for REST | [Funding rates](https://docs.edel.finance/developers/rest/perps/fetch-funding-rate-history) |
| Venue collateral units (CCXT shape) | `edel_venue_collateral` | `GET /v2/venue/collateral` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Candidate markets | `edel_candidate_markets` | `GET /v2/market-data/candidate-markets` | none | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Leaderboard | `edel_leaderboard` | `GET /v2/leaderboard` | none | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Affiliate availability | `edel_affiliate_availability` | `GET /v2/affiliate/availability` | none | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Check referral code status | `edel_referral_code_status` | `GET /v2/affiliate/referral-codes/{code}` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| The published fee ladder | `edel_fee_ladder` | `GET /v2/fee-tiers` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |

## Pre-IPOs and referral rewards

| Capability | MCP tool | REST route | Scope | Docs |
| --- | --- | --- | --- | --- |
| List published pools | `edel_list_pre_ipo_campaigns` | `GET /v2/pre-ipo/campaigns` | none | [Pre-IPOs](https://docs.edel.finance/developers/pre-ipos) |
| Read one pool and its terms | `edel_get_pre_ipo_campaign` | `GET /v2/pre-ipo/campaigns/{preIpoCampaignId}` | none | [Pre-IPOs](https://docs.edel.finance/developers/pre-ipos) |
| Commit USDCx to a pool | `edel_deposit_pre_ipo_campaign` | `POST /v2/pre-ipo/campaigns/{preIpoCampaignId}/deposits` | `trade` or organization `trading_spot` write | [Deposits](https://docs.edel.finance/developers/pre-ipos#submit-once) |
| Read account allocations and refunds | `edel_get_pre_ipo_allocations` | `GET /v2/pre-ipo/allocations` | `read` or organization `trading_spot` read | [Allocations](https://docs.edel.finance/developers/pre-ipos) |
| Separate trading fee and Pre-IPO rewards | REST / SDK | `GET /v2/referrals/summary` | `read` or organization `trading_spot` read | [Rewards](https://docs.edel.finance/developers/pre-ipos#reconcile-a-settlement) |
| Reconcile individual rewards and payments | REST / SDK | `GET /v2/referrals/accruals` | `read` or organization `trading_spot` read | [Rewards](https://docs.edel.finance/developers/pre-ipos#reconcile-a-settlement) |

Get explicit owner approval for each deposit, including the network, account, campaign,
USDCx amount and purchase fee. Explain that committed funds stay locked until settlement or
cancellation. Verify the deadline and terms before submitting. Preserve the original
idempotency key and inputs. If the result is uncertain, reconcile the original deposit
before any retry. A new key can commit funds again.

## Orders and positions (Spot and Perps)

| Capability | MCP tool | REST route | Scope | Docs |
| --- | --- | --- | --- | --- |
| Preview an order | `edel_preview_order` | `POST /v2/orders/preview` | `read` | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Create a Spot or Perps order (CCXT shape) | `edel_create_order` | `POST /v2/spot/order`, `POST /v2/perps/order` | `trade` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Create a Spot TWAP order | `edel_create_twap_order` | `POST /v2/spot/twap-orders` | `trade` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Place an order | `edel_place_order` | `POST /v2/order` | `trade` | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Place a batch | `edel_place_order_batch` | `POST /v2/orders` | `trade` | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Fetch one Spot or Perps order (CCXT shape) | `edel_fetch_order` | `GET /v2/spot/orders/{orderId}`, `GET /v2/perps/orders/{orderId}` | `read` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Read one order | `edel_order` | `GET /v2/orders/{orderId}` | `read` | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Edit an open Spot or Perps order in place (CCXT shape) | `edel_edit_order` | `POST /v2/spot/orders/{orderId}/edit`, `POST /v2/perps/orders/{orderId}/edit` | `trade` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Edit a batch of open Spot or Perps orders (CCXT shape) | `edel_edit_orders` | `POST /v2/spot/orders/edit`, `POST /v2/perps/orders/edit` | `trade` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Replace an open limit order in place | `edel_replace_order` | `POST /v2/spot/orders/{orderId}/edit`, `POST /v2/perps/orders/{orderId}/edit` | `trade` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Cancel a Spot or Perps order (CCXT shape) | `edel_cancel_spot_order` | `POST /v2/spot/orders/{orderId}/cancel`, `POST /v2/perps/orders/{orderId}/cancel` | `trade` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Cancel an order | `edel_cancel_order` | `POST /v2/orders/{orderId}/cancel` | `trade` | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Cancel a batch | `edel_cancel_order_batch` | `POST /v2/orders/cancel` | `trade` | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Cancel every open order of one market (CCXT shape) | `edel_cancel_all_orders` | `POST /v2/spot/orders/cancel-all`, `POST /v2/perps/orders/cancel-all` | `trade` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Fetch open Spot or Perps orders (CCXT shape) | `edel_fetch_open_orders` | `GET /v2/spot/accounts/{accountId}/orders/open`, `GET /v2/perps/accounts/{accountId}/orders/open` | `read` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Open orders | `edel_orders` | `GET /v2/accounts/{accountId}/orders/open` | `read` | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Open Perps positions | `edel_positions` | `GET /v2/accounts/{accountId}/positions` | `read` | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Settled funding payments for the account | `edel_fetch_funding_history` | `GET /v2/perps/accounts/{accountId}/funding-history` | `read` or organization `trading_perps` read | [Funding payments](https://docs.edel.finance/developers/rest/perps/fetch-funding-history) |
| Confirm cross margin for Perps | `edel_set_margin_mode` | `PUT /v2/perps/margin-mode` | `trade` or organization `trading_perps` write | [Margin mode](https://docs.edel.finance/developers/rest/perps/set-margin-mode) |
| Close a Perps position | `edel_close_position` | `GET /v2/accounts/{accountId}/positions`, `POST /v2/order` | `trade` | [for-agents](https://docs.edel.finance/developers/accounts/for-agents) |
| Fetch Spot or Perps order history (CCXT shape) | `edel_fetch_orders` | `GET /v2/spot/accounts/{accountId}/orders`, `GET /v2/perps/accounts/{accountId}/orders` | `read` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Order history | `edel_order_history` | `GET /v2/accounts/{accountId}/orders` | `read` | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Fetch Spot or Perps fills (CCXT shape) | `edel_fetch_my_trades` | `GET /v2/spot/accounts/{accountId}/fills`, `GET /v2/perps/accounts/{accountId}/fills` | `read` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Fill history | `edel_trade_history` | `GET /v2/accounts/{accountId}/fills` | `read` | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Position history | `edel_position_history` | `GET /v2/accounts/{accountId}/positions/history` | `read` | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Funding paid per position | `edel_funding` | `GET /v2/accounts/{accountId}/positions/history` | `read` | [rest-reference](https://docs.edel.finance/developers/rest-reference) |

From [for-agents](https://docs.edel.finance/developers/accounts/for-agents):

> Take profit and stop loss travel as `autoClose` (`takeProfitPriceAtoms`, `stopLossPriceAtoms`)
> on `edel_place_order` and on each `edel_place_order_batch` entry.

> `fundingPaidAtoms` is cumulative funding paid per episode. It is not per-payment funding
> history; the API does not serve that ledger, and this tool never invents payment rows.

## Deposits, withdrawals, internal transfers and listing requests

A key with the opt-in `funding` scope starts, reads and advances funding flows. It never signs.
When the owner must sign, the answer is `owner_signature_required` and the owner signs in the
browser. Each money action needs separate owner permission.

| Capability | MCP tool | REST route | Scope | Docs |
| --- | --- | --- | --- | --- |
| Unified Omnibus Canton deposit address and required 10-digit memo (`USDCx` and listed Spot tokens) | REST only | `GET /v2/accounts/{accountId}/deposit-address` | `read` or `funding` (check live contract) | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Deposit and withdrawal fee schedule (CCXT shape, venue + dynamic Canton network fee) | REST only | `GET /v2/fees/withdrawals` | none | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Test funds (TestNet only) | `edel_faucet_grant` | `POST /v2/accounts/{accountId}/faucet-grant` | `funding` | [for-agents](https://docs.edel.finance/developers/accounts/for-agents) |
| Funding intents | `edel_funding_intents` | `GET /v2/accounts/{accountId}/local-signing-funding-intents` | `funding` | same |
| xReserve deposit inputs (USDC bridged to USDCx) | `edel_xreserve_deposit` | `GET /v2/accounts/{accountId}/xreserve-deposit` | see the route | same |
| Start a legacy personal-Party deposit sweep (`fundingIntentId`, `inboundInstructionId`, or `amount` + `requestId`) | `edel_deposit` | `POST /v2/accounts/{accountId}/deposits` | `funding` | same |
| Advance a deposit (`depositId` or `conversionId`) | `edel_deposit_confirm` | `POST /v2/accounts/{accountId}/deposits/confirm` | `funding` | same |
| Request a 1-hop direct withdrawal (`asset`, `amount`, optional external `destinationPartyId` or `squidSwap` for Omnibus `USDCx` EVM payouts, `requestId`, optional `accountId`) | `edel_withdraw` | `POST /v2/withdrawals` | `funding` | same |
| Read a withdrawal (`withdrawalId`) | `edel_withdrawal` | `GET /v2/withdrawals/{withdrawalId}` | `funding` | same |
| Advance a withdrawal (`withdrawalId`, optional `action`: `status` or `initiate`) | `edel_withdrawal_confirm` | `POST /v2/withdrawals/{withdrawalId}/confirm` | `funding` | same |
| Settle a withdrawal (`withdrawalId`) | `edel_withdrawal_settle` | `GET /v2/withdrawals/{withdrawalId}`, `POST /v2/withdrawals/{withdrawalId}/authorize` | `funding` | same |
| Transfer history with nullable per-token `balanceBefore` / `balanceAfter` (`USDCx` and listed Spot tokens) | `edel_transfers` | `GET /v2/accounts/{accountId}/transfers` | `funding` | same |
| Resolve an off-chain internal transfer recipient (email, `accountId`, or Canton `partyId`) | owner passkey only | `GET /v2/accounts/{accountId}/internal-transfers/recipient` | passkey session | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Issue a passkey challenge for an instant `$0`-fee internal transfer | owner passkey only | `POST /v2/accounts/{accountId}/internal-transfers/challenge` | passkey session | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Execute an instant `$0`-fee off-chain internal transfer (`transfer_in` / `transfer_out`) | owner passkey only | `POST /v2/accounts/{accountId}/internal-transfers` | passkey session | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| List sent and received off-chain internal transfers | owner passkey only | `GET /v2/accounts/{accountId}/internal-transfers` | passkey session | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Manage saved internal transfer contacts | owner passkey only | `GET /v2/accounts/{accountId}/internal-transfers/contacts`, `PUT /v2/accounts/{accountId}/internal-transfers/contacts`, `DELETE /v2/accounts/{accountId}/internal-transfers/contacts` | passkey session | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Deposit route admission of the account (CCXT shape) | `edel_deposit_capabilities` | `GET /v2/accounts/{accountId}/deposit-capabilities` | `funding` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Read the custody deposit address, required account memo and supported assets | `edel_deposit_address` | `GET /v2/accounts/{accountId}/deposit-address` | `read` | [Deposit address](https://docs.edel.finance/developers/rest/common/get-account-deposit-address) |
| Cross-chain swap quote for a deposit or an outbound Canton-to-EVM withdrawal (`fromChain: "canton"`) | `edel_squid_quote` | `POST /v2/accounts/{accountId}/squid-quote` | `funding` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Send a completed personal-Party withdrawal on to another Canton Party (`withdrawalId`, `receiverPartyId` or `squidSwap`, `requestId`) | `edel_withdrawal_party_transfer` | `POST /v2/withdrawals/{withdrawalId}/party-transfer` | `funding` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Completed treasury credits with their payout reason | `edel_treasury_credits` | `GET /v2/accounts/{accountId}/treasury-credits` | `funding` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Pending fee-share payout offers | `edel_fee_share_offers` | `GET /v2/accounts/{accountId}/fee-share-offers` | `funding` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Read or start the acceptance of a fee-share offer | `edel_fee_share_accept` | `POST /v2/accounts/{accountId}/fee-share-offers/{offerId}/accept` | `funding` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Create a market listing request | `edel_create_listing_request` | `POST /v2/accounts/{accountId}/listing-requests` | `trade` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| List the account's market listing requests | `edel_listing_requests` | `GET /v2/accounts/{accountId}/listing-requests` | `read` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Read deposit status for a listing request | `edel_listing_request_deposit` | `GET /v2/accounts/{accountId}/listing-requests/{requestId}/deposit` | `read` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Confirm deposit for a listing request | `edel_listing_request_deposit_confirm` | `POST /v2/accounts/{accountId}/listing-requests/{requestId}/deposit/confirm` | `funding` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |

Which funding rail a venue offers is in its live contract and in
[for-humans](https://docs.edel.finance/developers/accounts/for-humans):

- **Unified Omnibus Canton deposits (default rail, `$0` fee, 1-step instant credit):** call
  `GET /v2/accounts/{accountId}/deposit-address` (or
  `GET /v2/organizations/{organizationId}/mother-account/deposit-address` for a Business Mother
  Account). It returns `custodyPartyId`, the account's dedicated 10-digit numeric Luhn-checked
  `memo`, `supportedAssets` (`USDCx` and listed Spot tokens), `feeUsd: "0"`, and
  `routing: "direct_custody_memo"`. No personal Canton Party setup is needed. Send `USDCx` or any
  listed Spot token directly on Canton to `custodyPartyId` with that exact 10-digit `memo`.
  **Warning:** both the address and the exact 10-digit memo are required to credit the deposit;
  omitting the memo or entering an incorrect one causes permanent loss of funds.
- **Direct 1-hop withdrawals (Canton or EVM via Squid):** call `POST /v2/withdrawals` (or
  MCP `edel_withdraw`) with `asset`, `amount`, and either:
  - an explicit external `destinationPartyId` (`hint::1220` plus 64 lowercase hex characters) for
    `USDCx` or any listed Spot token, or
  - an optional `squidSwap` payload (`USDCx` collateral only) for a 1-hop Omnibus withdrawal to any
    Squid-supported EVM `toChain` and `toToken` after quoting outbound Canton (`fromChain: "canton"`)
    via `POST /v2/accounts/{accountId}/squid-quote`. Edel deducts the withdrawal fee first to compute
    `netPayoutAtoms` (`withdrawal_amount_below_fee` if below fee) and settles with a single Omnibus
    passkey consent.
  Both work directly for Omnibus accounts (`party_id = null`) without personal Canton Party
  onboarding, as well as accounts with a personal Party. Withdrawals incur the venue fee plus the
  dynamic Canton network fee quoted by `GET /v2/fees/withdrawals`. Omitting `destinationPartyId`
  (without `squidSwap`) pays out only to an account that already has an active personal Canton
  Party. External withdrawals from sub-accounts are refused (`403 sub_account_external_transfer_refused`).
- **Off-chain internal transfers (`transfer_in` / `transfer_out`, instant `$0` fee):** move
  collateral or listed Spot tokens between active Edel accounts directly inside the matching engine
  with zero Canton transaction. Resolve the recipient with
  `GET /v2/accounts/{accountId}/internal-transfers/recipient`, request a passkey challenge with
  `POST /v2/accounts/{accountId}/internal-transfers/challenge`, and submit the signed proof to
  `POST /v2/accounts/{accountId}/internal-transfers`. Requires a passkey-authenticated human
  session; API keys receive `403 passkey_required`.
- **Transfer history balance snapshots:** `GET /v2/accounts/{accountId}/transfers` and
  `GET /v2/organizations/{organizationId}/mother-account/transfers` include nullable per-token
  `balanceBefore`, `balanceAfter`, `balanceBeforeAtoms`, and `balanceAfterAtoms` across `USDCx` and
  listed Spot tokens.
- **TestNet test funds:** `edel_faucet_grant` (`POST /v2/accounts/{accountId}/faucet-grant`).
- **Legacy personal-Party sweeps and external bridges:** `edel_deposit` + `edel_deposit_confirm`
  sweep `USDCx` held on an account's personal Canton Party (`Move to trading account`), which
  incurs a dynamic Canton network fee and requires meeting the minimum deposit amount. Circle
  xReserve (`edel_xreserve_deposit`) delivers to the account's personal Canton Party, where USDC
  becomes `USDCx` only after the owner signs `POST /v2/accounts/{accountId}/xreserve-deposit/mint`
  in the browser.

## Strategy agents

From the `agents` scope row of [for-agents](https://docs.edel.finance/developers/accounts/for-agents#what-a-key-can-do):

> Opt-in, never requested by default, and only a key the owner approved with a passkey through
> agent connect may hold it; a bot key cannot. [...] deploy it in paper or live mode [...] Paper
> agents simulate fills without placing orders or moving funds. Live agents trade from their own
> bound agent account, never the owner account, and only where the venue enables live agents;
> elsewhere a live deployment answers 400 `invalid_request`. Funding requires the separate
> `funding` scope and any required owner signature in the browser. Available on TestNet only.

Quote the current row before you deploy. Do not restate it from this file.

Read each route description in the live OpenAPI document for its limits and the venues that
offer it.

| Capability | MCP tool | REST route | Scope | Docs |
| --- | --- | --- | --- | --- |
| Strategy catalogue | `edel_agent_strategies` | `GET /v2/agents/strategies` | none | [rest-reference](https://docs.edel.finance/developers/rest-reference) |
| Historical money estimate per strategy | `edel_agent_money_estimates` | `GET /v2/agents/strategy-estimates` | none | same |
| Net profit or required deposit for one strategy and market | `edel_agent_estimate_scenario` | `POST /v2/agents/strategy-estimate-scenarios` | none | same |
| Models an agent can use, with their cost | `edel_agent_models` | `GET /v2/agents/models` | none | same |
| What auto market selection uses | `edel_agent_market_selection` | `GET /v2/agents/market-selection` | none | same |
| Draft Pine from plain English | `edel_agent_pine` | `POST /v2/accounts/{accountId}/agents/pine` | `agents` | same |
| Backtest with a probability estimate | `edel_agent_backtest` | `POST /v2/accounts/{accountId}/agents/backtest` | `agents` | same |
| Deploy a paper or live agent | `edel_agent_deploy` | `POST /v2/accounts/{accountId}/agents` | `agents` | same |
| List agents | `edel_agents` | `GET /v2/accounts/{accountId}/agents` | `agents` | same |
| Pause, resume, start, delete | `edel_agent_command` | `POST /v2/accounts/{accountId}/agents/{deploymentId}/pause`, `POST /v2/accounts/{accountId}/agents/{deploymentId}/resume`, `POST /v2/accounts/{accountId}/agents/{deploymentId}/activate`, `DELETE /v2/accounts/{accountId}/agents/{deploymentId}` | `agents` | same |
| Choose the model | `edel_agent_model` | `PUT /v2/accounts/{accountId}/agents/{deploymentId}/model` | `agents` | same |
| Rename an agent | `edel_agent_rename` | `PUT /v2/accounts/{accountId}/agents/{deploymentId}/name` | `agents` | same |
| Send a message to an agent | `edel_agent_chat` | `POST /v2/accounts/{accountId}/agents/{deploymentId}/chat` | `agents` | same |
| List preset questions for agent chat | `edel_agent_chat_presets` | `GET /v2/agents/chat-presets` | none | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Read an agent's chat messages | `edel_agent_chat_messages` | `GET /v2/accounts/{accountId}/agents/{deploymentId}/chat` | `agents` | same |
| Close all positions of an owned, paused or stopped live agent with reduce-only market orders, with owner approval | `edel_agent_close` | `POST /v2/accounts/{accountId}/agents/{deploymentId}/close-position` | `agents` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Read the recorded decision behind an owned live agent's fill | `edel_agent_fill_decision` | `GET /v2/accounts/{accountId}/agents/{deploymentId}/fills/{tradeId}/decision` | `agents` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Read an owned agent's deployed Pine v5 code and strategy version | `edel_agent_strategy` | `GET /v2/accounts/{accountId}/agents/{deploymentId}/strategy` | `agents` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Action log and PnL | `edel_agent_actions` | `GET /v2/accounts/{accountId}/agents/{deploymentId}/actions` | `agents` | same |
| An agent account's wallet (owner live view) | `edel_agent_wallet` | `GET /v2/accounts/{accountId}/agents/{deploymentId}/wallet` | `agents` | same |
| An agent account's positions (owner live view) | `edel_agent_positions` | `GET /v2/accounts/{accountId}/agents/{deploymentId}/positions` | `agents` | same |
| An agent account's orders (owner live view) | `edel_agent_orders` | `GET /v2/accounts/{accountId}/agents/{deploymentId}/orders` | `agents` | same |
| An agent account's fills (owner live view) | `edel_agent_fills` | `GET /v2/accounts/{accountId}/agents/{deploymentId}/fills` | `agents` | same |
| An agent's protective skills | `edel_agent_skills` | `GET /v2/accounts/{accountId}/agents/{deploymentId}/skills` | `agents` | same |
| An agent's model fees | `edel_agent_fees` | `GET /v2/accounts/{accountId}/agents/{deploymentId}/fees` | `agents` | same |
| An agent account's lifetime trading performance | `edel_agent_performance` | `GET /v2/accounts/{accountId}/agents/{deploymentId}/performance` | `agents` | [mcp/tools](https://docs.edel.finance/developers/mcp/tools) |
| Fund your own agent account with test collateral | `edel_agent_fund` | `POST /v2/accounts/{accountId}/agent-accounts/{agentAccountId}/test-funding` | `funding` | same |
| Prepare funding of your own agent account | `edel_agent_fund_prepare` | `POST /v2/accounts/{accountId}/agent-accounts/{agentAccountId}/fundings` | `funding` | same |
| Confirm a prepared agent funding | `edel_agent_fund_confirm` | `POST /v2/accounts/{accountId}/agent-accounts/{agentAccountId}/fundings/{transferId}/confirm` | `funding` | same |
| Return funds from an agent account to your account | `edel_agent_withdraw` | `POST /v2/accounts/{accountId}/agent-accounts/{agentAccountId}/returns` | `funding` | same |

The model list comes only from `GET /v2/agents/models` of the venue. A removed model is not in
the list. Never hard code a model id.

The backtest route labels its probability "historical estimate, not a guarantee". Say so when
you report it. The money estimate is a cached historical dollar range, not a forecast; it says
when a strategy has too little history for a number. Report that case, do not invent one.

A deployment runs on one to three listed markets: send `marketSelection` with explicit
`marketIds`, or `auto` to let the named model pick and record its reason. The owner watches
deployments live on the `account.agents` realtime channel.

## Business API: Organizations and partners (REST `/v2`)

Partner organizations authenticate with an organization API key (`edel_ok_...`, verified through
`GET /v2/organization-key`) or a partner session to manage their Mother Account, sub-accounts,
instant off-chain mother/sub-account transfers, keys, listing requests and market analytics. Read
each route description in the live `GET <REST origin>/openapi.json` for required headers and
permissions.

- Organization key, keys and profile: `GET /v2/organization-key`, `GET /v2/partner/organizations`,
  `GET /v2/organizations/{organizationId}`, `GET /v2/organizations/{organizationId}/members`,
  `GET /v2/organizations/{organizationId}/fee-tier`, `GET /v2/organizations/{organizationId}/keys`,
  `POST /v2/organizations/{organizationId}/keys`,
  `POST /v2/organizations/{organizationId}/keys/{keyId}/revoke`
- Mother Account Omnibus deposit address, Squid widget, transfers and balances:
  `GET /v2/organizations/{organizationId}/mother-account/deposit-address` (partner session; returns
  `custodyPartyId`, the Mother Account's dedicated 10-digit numeric `memo`, and `supportedAssets`
  for 0-fee, 1-step direct Canton deposits; organization API keys call
  `GET /v2/accounts/{accountId}/deposit-address` directly),
  `POST /v2/organizations/{organizationId}/mother-account/squid-widget-session` (partner session;
  returns `{ apiUrl, expiresAtEpochMs, partyId, custodyMode }` to fund the Mother Account from EVM
  chains),
  `GET /v2/organizations/{organizationId}/mother-account/transfers` (partner session; paginated
  Mother Account transfer and Omnibus deposit history with nullable per-token `balanceBefore`,
  `balanceAfter`, `balanceBeforeAtoms`, `balanceAfterAtoms`),
  `GET /v2/organizations/{organizationId}/mother-balance`,
  `GET /v2/organizations/{organizationId}/deposits`,
  `GET /v2/organizations/{organizationId}/funding`
- Sub-accounts and off-chain internal transfers: `GET /v2/organizations/{organizationId}/sub-accounts`,
  `POST /v2/organizations/{organizationId}/sub-accounts` (optional `name` up to 64 chars,
  case-insensitive unique per Mother Account; duplicate returns `409 sub_account_name_taken`),
  `PATCH /v2/organizations/{organizationId}/sub-accounts/{subAccountId}` (`{ name: string | null }`
  to rename or clear a sub-account display name; duplicate returns `409 sub_account_name_taken`),
  `DELETE /v2/organizations/{organizationId}/sub-accounts/{subAccountId}`,
  `GET /v2/organizations/{organizationId}/transfers`,
  `POST /v2/organizations/{organizationId}/transfers` (moves funds between the Mother Account and
  sub-accounts off-chain and returns nullable `balanceBefore`, `balanceAfter`, `fromBalanceBefore`,
  `fromBalanceAfter`, `toBalanceBefore`, `toBalanceAfter`; external deposits and withdrawals are
  refused directly on sub-accounts)
- Listing requests and analytics: `GET /v2/organizations/{organizationId}/listing-requests`,
  `POST /v2/organizations/{organizationId}/listing-requests`,
  `GET /v2/organizations/{organizationId}/market-analytics`

## Swaps / RFQ (REST `/v2`)

Firm short-lived RFQ quotes over Edel Spot liquidity with CIP-0112 V2 atomic settlement (`20s` firm
quote TTL, `maxSlippageBps` default `100` bps = `1.0%`, `minAmountOutAtoms`, `priceImpactBps`, and
`>= 120s` lock TTL guard). Full flow and SDK/widget examples live in
[SWAPS_AND_SDKS.md](SWAPS_AND_SDKS.md).

| Capability | MCP tool | REST route | Scope | Docs |
| --- | --- | --- | --- | --- |
| List active Edel Spot swap pairs and live book depth | REST / SDK | `GET /v2/swaps/pairs` | none | [swaps](https://docs.edel.finance/developers/swaps) |
| Request a firm short-lived swap quote (`20s` TTL, default `maxSlippageBps` `100` = `1.0%`) | REST / SDK | `POST /v2/swaps/quotes` | see the route | [rest-api/swaps](https://docs.edel.finance/developers/rest-api/swaps) |
| Accept a firm swap quote idempotently (`Idempotency-Key`) | REST / SDK | `POST /v2/swaps/orders` | see the route | [rest-api/swaps](https://docs.edel.finance/developers/rest-api/swaps) |
| Submit signed CIP-0112 V2 user allocation (`>= 120s` lock TTL guard) | REST / SDK | `POST /v2/swaps/orders/{swapId}/submit` | see the route | [rest-api/swaps](https://docs.edel.finance/developers/rest-api/swaps) |
| Get live status of a swap order | REST / SDK | `GET /v2/swaps/orders/{swapId}` | see the route | [rest-api/swaps](https://docs.edel.finance/developers/rest-api/swaps) |
| List swap orders and accrued integrator markup | REST / SDK | `GET /v2/swaps/orders` | see the route | [rest-api/swaps](https://docs.edel.finance/developers/rest-api/swaps) |
| Get accrued and settled integrator swap markup earnings | REST / SDK | `GET /v2/swaps/earnings` | see the route | [rest-api/swaps](https://docs.edel.finance/developers/rest-api/swaps) |

## Official SDKs and Swap Widget

Use the [official SDKs](https://github.com/Edel-Finance/edel-sdks) and check that your installed
version and the target venue both support the operation.

- TypeScript: `@edel-finance/sdk` (`pnpm add @edel-finance/sdk`)
- Python: `edel-finance` (`pip install edel-finance`)
- Rust: `edel-sdk` on `buffa` (`cargo add edel-sdk`)
- Embeddable Swap Widget: `@edel-finance/swap-widget` (React `<EdelSwapWidget />`, Web Component
  `<edel-swap-widget>`, or 3-line standalone iframe)

See [SWAPS_AND_SDKS.md](SWAPS_AND_SDKS.md) for installation, authentication, automatic
`Idempotency-Key` injection, WebSocket subscriptions, and embed snippets.

## Additional `/v2` REST routes

These CCXT `/v2` routes are also served directly over REST (check the live `GET /openapi.json` for
product-scoped `/v2/spot/...` and `/v2/perps/...` paths):

- `GET /v2/funding-rates`, `GET /v2/perps/funding-rates`, `GET /v2/trading-fees`
- `GET /v2/perps/accounts/{accountId}/positions`
- `POST /v2/spot/orders`, `POST /v2/perps/orders`, `POST /v2/spot/orders/cancel`,
  `POST /v2/perps/orders/cancel`, `POST /v2/orders/cancel-all`, `POST /v2/twap-orders`

## Owner only (no tool, no key)

The MCP exclusions table of [for-agents](https://docs.edel.finance/developers/accounts/for-agents) gives the reason for each route. Two rows
cover these:

> The flow needs the owner's passkey, social sign-in or local signing ceremony in a browser,
> which an agent cannot perform.

> The API refuses every API key on this route with 403 passkey_required; widening the key
> allowlist is an owner security decision.

The routes in those rows include login and registration, optional personal Party binding
(`POST /v2/accounts/{accountId}/party` and its `complete` and `consent` routes), agent approval,
API key listing and revocation, adding a passkey (`POST /v2/accounts/{accountId}/passkeys`),
user-to-user off-chain internal transfer challenges and execution
(`POST /v2/accounts/{accountId}/internal-transfers/challenge` and
`POST /v2/accounts/{accountId}/internal-transfers`), the xReserve mint, affiliate earnings and
profile, and favorites. Do not try to reach them with a key.

## Realtime tickets

`POST /v2/realtime/ticket`, `PUT /v2/realtime/ticket` and `DELETE /v2/realtime/ticket` mint,
rotate and revoke the WebSocket ticket. MCP cannot carry a ticket. The
[realtime reference](https://docs.edel.finance/developers/realtime-reference) and the venue's
AsyncAPI document own each channel, its payload and its authentication.

## WebSocket channels

This is an index of the public channel groups, not a contract. The
[realtime reference](https://docs.edel.finance/developers/realtime-reference) lists every channel
with its own page, for example
[account.margin](https://docs.edel.finance/developers/realtime/account-margin). Read the page
before you subscribe.

| Group | What it streams | Authentication |
| --- | --- | --- |
| `market.*` | Public data of one market | none |
| `markets.prices` | Prices of all markets in one stream | none |
| `system.status` | The venue state | none |
| `pre_ipo.campaign` | Demand and status for [one Pre-IPO pool](https://docs.edel.finance/developers/realtime/pre_ipo-campaign) | none |
| `pre_ipo.allocation` | [Account allocations, fees and refunds](https://docs.edel.finance/developers/realtime/pre_ipo-allocation) | realtime ticket |
| `swap.quote` | Live indicative and firm RFQ swap quotes ([docs](https://docs.edel.finance/developers/realtime/swap-quote)) | see channel docs |
| `swap.order` | Live swap order lifecycle and CIP-0112 V2 settlement status ([docs](https://docs.edel.finance/developers/realtime/swap-order)) | realtime ticket |
| `account.*` | The owner's orders, fills, positions, margin, balances, funding and agents | realtime ticket |

The canonical Protobuf contract for all realtime streams is published at
<https://docs.edel.finance/v2/contracts/realtime-streams.proto>.

Two fields that a client must not miss, quoted from the AsyncAPI field descriptions:

- `initialMarginAtoms` on [account.margin](https://docs.edel.finance/developers/realtime/account-margin):
  "Account-wide initial margin in settlement-asset atoms [...] Absent from legacy producers."
- The stored order attributes on
  [account.orders](https://docs.edel.finance/developers/realtime/account-orders): `orderType`,
  `postOnly` and `reduceOnly` are "Present on every order lifecycle frame when stored", and
  `timeInForce` is the "Accepted stored time in force on placement, cancellation, replacement and
  fill-state updates".
