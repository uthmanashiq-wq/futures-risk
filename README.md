# FuturesRisk

Plan a hypothetical Nasdaq-100 futures trade locally. Download index.html and open it in a browser. No installation, account, or data feed is required.

Enter a direction, entry price, stop and target distances in points, and round-trip costs per contract. Set your own risk budget and contract limit. Update equity and the loss floor manually, using the highest applicable threshold.

Sizing rounds down to whole contracts and keeps estimated losses below the current buffer. The ratio uses net reward divided by risk per contract. Stops can slip and firm rules can change during a trade. This tool does not check margin or guarantee a fill.

## Quick check

The default 10-point stop and $100 budget allow five MNQ contracts before costs. Switching to NQ gives zero because one contract risks $200.

CME specifications for [MNQ](https://www.cmegroup.com/markets/equities/nasdaq/micro-e-mini-nasdaq-100/specs) and [NQ](https://www.cmegroup.com/markets/equities/nasdaq/e-mini-nasdaq-100/quotes).

## Contributions

Include your inputs and expected results when reporting calculation issues. Test both directions and the loss floor before submitting changes.

MIT licensed.
