# Boundline

Credit for every share, at every hour.

Stocks are moving onchain, where they trade all day, every day. The credit behind them still keeps New York hours: the prices lenders rely on stop from Friday evening to Sunday evening, while the stocks keep trading. Boundline is the credit layer that closes that gap. It won't lend or liquidate on a frozen price, it protects borrowers at the live one, and any wallet or broker can offer it under their own brand.

Our goal is for every tokenized share, from any issuer, to be safe collateral at any hour of the week.

## What is here

The whole stack is in one repository, [boundline](https://github.com/Boundline/boundline), MIT licensed:

- [Contracts](https://github.com/Boundline/boundline/tree/main/contracts): an onchain market calendar, price oracles that refuse a frozen feed, credit lines on Morpho and Aave V4, and the protection that keeps working while the market is closed.
- [SDK](https://github.com/Boundline/boundline/tree/main/packages/sdk) and [partner API](https://github.com/Boundline/boundline/tree/main/apps/api): what a wallet or broker needs to offer a credit line.
- [Observatory](https://github.com/Boundline/boundline/tree/main/apps/observatory): follows Coinbase's stock price feeds on Base around the clock. [See it live](https://observatory.boundline.xyz).

## Evidence

- [A weekend on the record](https://github.com/Boundline/boundline/blob/main/docs/evidence/reopen-2026-10-11.md): ten Coinbase stock feeds, 48 hours, not one new price. Captured live, then rebuilt from the chain, and the two agree on every field.
- [The replay](https://github.com/Boundline/boundline/blob/main/docs/evidence/assurance/2026-10-07.md): real Aave and Morpho loans taken through weekend drops of 3%, 8% and 15% on a copy of Base, as they stood and again moved close to their limit. Near the limit, the lending markets alone liquidated three times at the reopen. With Boundline, which had already paid part of the loan down at the live price, that never happened.
- [Base mainnet contracts](https://github.com/Boundline/boundline/blob/main/deployments/base-mainnet.json): deployed and verified in October 2026. Lending has not opened there yet, and the contracts are tested but not audited. You can try the [app](https://app.boundline.xyz) on the test network.

## Talk to us

Building a wallet, a broker or a lending market? Write to chanchal@boundline.xyz, or [open an issue](https://github.com/Boundline/boundline/issues).
