# SDK improvements

Changes that would make `@cctp-sdk` more useful to any integrator, found while building a two-way
Stellar ⇄ EVM USDC app on top of it. Each item is phrased for the SDK in general, not for one app or
ecosystem. Until an item lands, apps work around it on their side.

Nothing here has been implemented in the SDK yet.

## Bugs

### 1. Fast-transfer fee is read in the wrong unit
`AttestationClient.getMinimumFee` (`packages/core/src/attestation.ts`) treats Circle's `minimumFee` as
USDC and multiplies by 1,000,000. Circle documents it as **basis points** of the amount (the sandbox
currently returns `1.3`, meaning 0.013%).

Effect: with `fast: true`, any transfer under 1.3 USDC throws `FEE_EXCEEDS_AMOUNT`, and every other
transfer gets a `maxFee` cap of 1.3 USDC instead of about 0.013% of the amount.

Fix: take the amount, return `ceil(amount * bps / 10_000)`. Work in hundredths of a basis point so
fractional quotes stay exact. Add a test with a fractional quote.

### 2. "Standard" transfers use `minFinalityThreshold: 0`
`transfer.ts` uses `1000` for fast and `0` for standard. Circle's values are `1000` (confirmed, fast)
and `2000` (finalized, standard). Use `2000` for standard so the intent is explicit, not dependent on
how Circle treats values below 1000.

### 3. `pnpm test` fails on a clean checkout
The `test` task in `turbo.json` has no `dependsOn`, so `@cctp-sdk/react` runs before
`@cctp-sdk/core` is built and can't resolve it. Add `"dependsOn": ["^build"]`.

## Features

### 4. Non-EVM source chains (Stellar first)
Core assumes the source chain is EVM. Stellar's CCTP V2 TokenMessengerMinter supports
`deposit_for_burn(caller, amount, destination_domain, mint_recipient, burn_token,
destination_caller, max_fee, min_finality_threshold)` and `deposit_for_burn_with_hook` (verified
on testnet, contract `CDNG7HXAPBWICI2E3AUBP3YZWZELJLYSB6F5CC7WLDTLTHVM74SLRTHP`).

Proposal: a source-chain adapter interface in core, with an EVM adapter (today's code) and a Stellar
adapter in `@cctp-sdk/stellar`. The Stellar adapter builds the invocation (args as `ScVal`s, or an
unsigned transaction) and leaves signing to the caller.

To confirm before shipping: whether `amount` on Stellar is in 7-decimal Stellar units or 6-decimal
CCTP units, and which remote domains are linked on testnet and mainnet.

### 5. Stellar as a destination in core
`@cctp-sdk/stellar` handles the Stellar side, but core can't start an EVM → Stellar transfer:
`SupportedChain` has no Stellar entry and `addressToBytes32` assumes a 20-byte EVM address. Needed:
destination domain 27, `mintRecipient` = `destinationCaller` = Circle's CctpForwarder (32-byte
contract id), and forwarder hookData carrying the Stellar recipient strkey (plain delivery) or
`encodeAttributedHookData` (delivery through a receiver contract).

### 6. Standalone relay to an EVM destination
Minting on an EVM chain (`receiveMessage`, or `relayAndExecute` on a hook executor) only exists inside
`Transfer`, which assumes it also did the burn. A standalone
`relayToEvm({ chain, message, attestation, walletClient })` lets relayer services finish transfers
that started anywhere, including on non-EVM chains.

### 7. Unsigned / prepared transactions
Every write currently needs a viem `WalletClient`. Returning prepared transaction requests (EVM) or
unsigned XDR (Stellar) as an option lets apps use any wallet: WalletConnect, hardware wallets,
mobile deep links, smart accounts, and fee sponsorship (for example Stellar fee-bump transactions,
where a sponsor pays the fee for the user's transaction).

### 8. Track a transfer by burn transaction alone
A read-only `getTransferStatus(sourceDomain, burnTxHash)` built on Iris
`/v2/messages/{domain}?transactionHash=` (attestation status, destination domain, amount, fee
executed). Apps and explorers need this without holding a `Transfer` instance or a wallet.

### 9. Fee quote as one call
`quoteFee({ from, to, amount, fast })` returning the fee in base units, plus the amount received in
the destination's units (Stellar USDC has 7 decimals, CCTP messages carry 6). Include the source
chain's own minimum fee where it has one (Stellar exposes `get_min_fee_amount`).

### 10. One persistence interface
Core persists `Transfer` snapshots its own way, while `@cctp-sdk/stellar` has `RelayStore`. A shared
store interface (with a memory default) would let apps and relayers plug in one database for both.

## Housekeeping

11. The repo moved to `rythm-stellar/cctp_sdk`. Update `repository` in `packages/core/package.json`
    and `packages/stellar/package.json`, and the GitHub links in `apps/web/app/page.tsx`.
12. Publish `@cctp-sdk/react`. It's documented but not on npm.
13. Verify the mainnet Stellar addresses (`STELLAR_MAINNET.cctpForwarder` is unverified and
    `messageTransmitter` is missing).
14. Add a LICENSE file. The README says MIT but the repo has none.
